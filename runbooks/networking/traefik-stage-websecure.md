# Stage Traefik websecure routes with source restrictions

The HTTPS consolidation procedure staged browser, gateway and object-icon routes alongside dedicated entrypoints. Its validation included requests from the active DMZ and from an internal source outside the allowlist.

## Diagnose and correct

1. Inventory standard Ingress and Traefik IngressRoute objects across namespaces. Inspect host and path rules, explicit and implicit entrypoints, priorities, middleware order, service and port. Check the running DaemonSet’s entrypoint arguments and listener ports. A Kubernetes Service port need not equal the Traefik entrypoint port.

2. Verify the original route and each eligible worker from the intended proxy. For the staged route, preserve the backend protocol, path transforms, middleware order, TLS Secret namespace and hostname coverage. Check for overlapping HTTPS rules that could take another route’s traffic.

3. From the permitted proxy, send a request to each worker using the application hostname for SNI and Host. Check a known page, a read-only API path with its expected authentication response, and a known icon’s content type. An HTML fallback can return 200 for all three.

4. Repeat from a source outside the allowlist. Confirm the denial belongs to the intended router, and inspect the actual peer address seen by Traefik if the result differs. Use the documented proxy trust boundary when interpreting forwarded headers.

## Acceptance and rollback

Record worker, hostname, path, vantage point and outcome. A verified staged route and a live DMZ upstream cutover are separate milestones. On a failed stage, remove only newly created objects owned by that change and retest the dedicated routes.
