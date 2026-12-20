# A Java service is missing from trace search

During a review of 47 Kubernetes deployments, I found a back-office tracing configuration error and confirmed that application traces reached OpenSearch. Instrumentation coverage was still being verified. Use this procedure for one service at a time.

## Follow one request

1. Select a running pod and application container. Record the deployed image ID and pod start time. A tag shared by several builds is ambiguous.

   ```bash
   kubectl -n "$NS" get pod "$POD" -o jsonpath='{range .status.containerStatuses[*]}{.name}{" "}{.imageID}{"\n"}{end}'
   kubectl -n "$NS" logs "$POD" -c "$APP" --timestamps | grep -Ei 'opentelemetry-javaagent|failed to export spans' | tail -20
   ```

2. For agent-based instrumentation, verify where the agent JAR came from (image or injected volume), the JVM's effective `-javaagent` argument, and the startup evidence. A JAR in the filesystem alone establishes packaging. An empty log search leaves activation unresolved.
3. Send a read-only test request to a traced application route. Record UTC time, expected service name and trace ID if available. Check the effective sampler and any collector sampling rules before interpreting a missing trace.
4. Compare the application's traces exporter, endpoint and protocol with the collector's enabled traces receiver. For OTLP/HTTP, check the full path when a signal-specific endpoint is configured. Inspect startup and exporter errors locally. Avoid copying headers or full environment dumps into an incident ticket.
5. Check collector receiver and exporter counters over the test window. Refused spans point to ingestion pressure or refusal at the receiver. Accepted spans with send failures point downstream. On a shared collector, aggregate counters alone cannot identify this service's request.
6. Search the trace backend by trace ID, then by service name and the test window. If an ID is present under a different service name, correct the resource naming or dashboard filter. If downstream export succeeded but the span is absent, inspect indexing errors and the selected index and time field.

**Verification.** Repeat the request after the change. Record a fresh, searchable server span for the expected route and service, alongside the running image ID. Repeat per deployment before marking coverage complete.

[Java SDK configuration](https://opentelemetry.io/docs/languages/java/configuration/) · [Collector troubleshooting](https://opentelemetry.io/docs/collector/troubleshooting/)
