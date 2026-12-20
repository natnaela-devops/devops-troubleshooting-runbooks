# Kubernetes Registry Secret and Image Pull Troubleshooting

This runbook covers workloads that cannot pull images because the image name, registry project, tag, or `imagePullSecrets` reference is wrong.

## Symptoms

```text
ImagePullBackOff
ErrImagePull
pull access denied
unauthorized: authentication required
manifest unknown
```

## 1. Inspect the pod event

```bash
kubectl -n <namespace> describe pod <pod>
```

Look at the exact image name and the Events section.

## 2. Confirm the deployment image

```bash
kubectl -n <namespace> get deploy <deployment> -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'
```

Check registry host, project/repository, and tag separately.

## 3. Confirm the pull secret exists in the same namespace

```bash
kubectl -n <namespace> get secret
kubectl -n <namespace> get deploy <deployment> -o jsonpath='{.spec.template.spec.imagePullSecrets[*].name}{"\n"}'
```

A Secret in another namespace cannot satisfy the pod's `imagePullSecrets` reference.

## 4. Inspect secret type without exposing credentials

```bash
kubectl -n <namespace> get secret <registry-secret> -o jsonpath='{.type}{"\n"}'
```

Expected for a Docker registry credential:

```text
kubernetes.io/dockerconfigjson
```

## 5. Test the image independently

From a host that is allowed to reach the registry:

```bash
docker pull <registry>/<project>/<image>:<tag>
```

If a locally modified image was retagged, verify the new tag was actually pushed before changing the deployment.

## When pulls time out on only some RKE2 workers

In one rollout a gateway ran on one worker while another reported ImagePullBackOff. The registry answered from a control-plane host and timed out from the affected worker. Offline image distribution allowed the rollout to finish. A running replica can be using a cached image.

1. Identify the assigned worker and the exact registry or mirror named in the failed pull event. Check the affected container's image and pull policy.

   ```bash
   kubectl -n "$NS" get pod "$POD" -o wide
   kubectl -n "$NS" get pod "$POD" -o jsonpath='{range .spec.containers[*]}{.name}{" "}{.image}{" "}{.imagePullPolicy}{"\n"}{end}'
   ```

2. From the affected worker and a known reachable host, run the same unauthenticated probe. Set REGISTRY to the hostname and optional port. Compare DNS results, connection errors and HTTP status.

   ```bash
   getent ahosts "$REGISTRY"
   curl --connect-timeout 5 --max-time 10 -sS -o /dev/null -w '%{http_code}\n' "https://$REGISTRY/v2/"
   ```

   HTTP 200 or 401 establishes that this probe reached a registry endpoint. If both hosts succeed but the runtime still times out, inspect the node's containerd mirror, proxy and service environment. For a denied pull, return to the repository and credential checks above.

3. If worker egress is intentionally restricted, use the approved mirror or distribute a verified image archive for the worker architecture to every eligible worker. With RKE2's default data directory, place the archive under `/var/lib/rancher/rke2/agent/images/` using the import procedure for the installed release. Verify the exact image reference in the node runtime before retrying. A workload using `Always` still needs registry access to resolve the reference.
4. Watch rollout status and inspect the new pod's placement, Ready condition and image ID. Confirm the application health check succeeds on the recovered replica. Keep healthy replicas available during verification.

[RKE2 image import](https://docs.rke2.io/add-ons/import-images)

### Verify an offline rollout when the pull policy is Never

The batch restart records included replacement pods with the expected image IDs and ready Service endpoints. Use these per-workload checks when the deployment depends on a node-local cache.

1. Record the current Deployment revision, image reference, actual running image ID, ready replicas and Service endpoint count. Preserve the previous image in each eligible node's cache for rollback.
2. For each eligible worker, verify the exact repository reference and platform in the container runtime. Compare like digest types: a multi-platform index, platform manifest and image configuration can have different digests for the same release. Check init containers and sidecars as well.
3. Check node selectors, taints, available surge capacity, update strategy and replica count. With `Never`, any eligible node missing the image can strand a replacement in `ErrImageNeverPull`. A successful admission dry run only validates the submitted object.
4. Roll one workload at a time through the managed deployment path. Inspect the new pod UID, node, image ID, Ready condition and matching ready EndpointSlice entry. Complete a read-only application check before proceeding to the next workload.
5. Stop the batch on the first missing image, stalled rollout or failed service check. Preserve ready replicas and use the prior revision only after verifying that its configuration and images remain available.

## 6. Roll out the corrected image/secret

```bash
kubectl -n <namespace> set image deployment/<deployment> <container>=<registry>/<project>/<image>:<tag>
kubectl -n <namespace> rollout status deployment/<deployment>
```

If only the pull secret changed:

```bash
kubectl -n <namespace> rollout restart deployment/<deployment>
```

## Common mistakes

- secret name in the Deployment does not match the real Secret
- correct secret exists, but in the wrong namespace
- registry project/repository name changed
- tag was changed locally but never pushed
- workload still references the old image tag
- registry certificate trust is missing on the node/container runtime

Always read the pod event before recreating secrets blindly.
