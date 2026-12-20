# Collector runs but Prometheus shows stale application metrics

The observability cutover moved the collector’s remote-write destination from a retired endpoint to the active Prometheus Service. The operating procedures separately checked the application exporter and fresh gateway samples.

## Diagnose and correct

1. Identify one metric, its job/service labels, the expected reporting interval and its last sample time. Check whether the graph shows recent samples or historical data. Use an instant query such as `time() - timestamp(example_metric)` with the real metric and labels. An empty result may mean the series has fallen outside the query lookback.

2. Inspect the running collector’s metrics pipeline, including enabled receiver and exporter, resolved remote-write Service and URL path. Confirm Prometheus accepts remote writes on the selected destination. Keep exporter credentials private.

3. Compare receiver activity, export failures and queue behavior over the same time window. If there are no incoming metrics, inspect the application's effective metrics exporter. Trace delivery and a healthy collector pod do not prove that the application exports metrics.

4. Send a benign test request for the pilot service or wait for a normal reporting interval. Query the intended Prometheus instance and inspect labels, timestamp and a metric whose value or sample time should advance.

## Acceptance and rollback

Require fresh samples across successive reporting intervals. Record the observed pilot service separately from the rest of the fleet. Preserve the prior exporter configuration for rollback until all required consumers are checked.
