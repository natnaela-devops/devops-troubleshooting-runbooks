# Traefik dashboard credential rotation and per-worker verification

Dashboard credentials were rotated on the existing HTTPS route. The rotation procedure followed the active route to its BasicAuth middleware and Secret and verified authentication on each ingress worker.

## Diagnose and correct

1. Locate the dashboard IngressRoute, its entrypoint and its middleware references. Verify the middleware namespace, referenced Secret and internal dashboard service. Check the actual dashboard path, including its trailing slash.

2. Before rotating, run an anonymous HTTPS request through each worker with the dashboard hostname. For a BasicAuth-protected route the expected result is 401. A 404, TLS error or unexpected redirect needs routing diagnosis first.

3. Use the managed credential-rotation procedure. Preserve a protected rollback copy and do not print password hashes, Secret contents or authorization headers. Use the existing Secret format and let the middleware observe the update.

4. Probe each worker using an approved credential helper or an interactive password prompt. For example `curl --user "$DASH_USER" --resolve "$HOST:443:$WORKER" -sS -o /dev/null -w '%{http_code}\n' "https://$HOST/dashboard/"`. Repeat without credentials and confirm the dashboard API loads in an authenticated browser.

## Acceptance and rollback

Expect anonymous 401 and authenticated 200 on every serving worker. Record only statuses. If the valid credential fails after the update has propagated, use the prior protected Secret and verify access again. [Traefik dashboard documentation](https://doc.traefik.io/traefik/operations/dashboard/)
