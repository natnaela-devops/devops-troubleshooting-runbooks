# Rancher users can sign in but cannot see an ingress workload

New users could sign in and later locate the System project, but locating Traefik remained a separate visibility question. A subsequent review found Rancher audit logging disabled. The operating record did not establish a completed audit rollout.

## Diagnose and correct

1. As an operator, locate the ingress controller in the downstream cluster and identify its resource kind and actual namespace. The package or dashboard display name may differ from the DaemonSet name. Record the selected cluster, namespace, project and UI resource filter.

2. Check the namespace’s Rancher project assignment and the user’s project and cluster memberships. With the affected user’s own supported kubeconfig/context, run `kubectl auth can-i list daemonsets.apps -n "$NS"` and `kubectl auth can-i get daemonsets.apps -n "$NS"`. If permission exists, check the UI resource view and filters. If denied, reconcile the intended role at the narrowest required scope.

3. For access-history questions, inspect the installed Rancher release's effective `auditLog` settings and destination. Existing application or ingress access logs are separate evidence sources. Avoid exporting full Helm values into a ticket.

## Acceptance and rollback

Have the same user find the workload and perform the intended read. Document any denied action and its expected scope. Treat audit enablement as a separate rollout with its own storage, retention, management-UI availability and event-delivery checks.
