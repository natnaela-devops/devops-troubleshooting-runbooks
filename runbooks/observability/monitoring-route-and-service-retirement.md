# Move monitoring UIs to HTTPS and retire old Service exposure

Prometheus, Alertmanager and OpenSearch Dashboards were reached through browser HTTPS routes. The monitoring configuration also reconciled old routes, stale endpoints and Helm-managed NodePort exposure. Each change has its own acceptance check.

## Diagnose and correct

1. Build a per-UI mapping of browser hostname, TLS entrypoint, router, backend scheme, Service port and ready EndpointSlice addresses. Check the Dashboards web Service separately from the OpenSearch API. Preserve required internal scrapes and collector traffic.

2. From the browser network test the intended hostname and inspect the UI identity and a real read operation. Test every hostname individually. Compare with service-local responses to isolate TLS, routing and backend failures.

3. Inventory consumers of the older dedicated port or NodePort. Check scrape configs, remote-write senders and external monitoring before retirement. Compare the live Service type with the owner’s Helm values. A live patch can be undone by a future release.

4. Retire stale routes and endpoints only after matching them to their owner and confirming the replacement path. Preserve explicitly retained services and the previous release values. Check EndpointSlice ownership before changing a slice.

## Acceptance and rollback

Verify the expected UI via HTTPS, ready Service endpoints, current scrape targets, and the intended exposure after Helm reconciliation. Test the retired path from its former consumer network. Roll back the specific route or release value if a required consumer loses access.
