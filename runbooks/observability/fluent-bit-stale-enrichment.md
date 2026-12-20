# Fluent Bit attaches an obsolete environment label to new logs

A retired environment reference survived in a Lua enrichment filter. The cleanup covered both the deployed configuration and its managed source. Previously indexed documents can retain the old value after the fix.

## Trace the field

1. Pick one recently ingested record from a known pod. Compare its event and ingestion times, namespace and labels. Keep the document body private.
2. Follow the input tag through the Kubernetes and Lua filters. Check where the field is created or overwritten. Compare the mounted script, its ConfigMap and the managed source. Inspect downstream Data Prepper mappings if the field is already correct at the collector.
3. Correct the responsible mapping. Apply it through the normal release path and confirm each eligible DaemonSet pod has loaded the new version. A changed ConfigMap alone cannot prove that the running process has reloaded a script.
4. Query records emitted after the rollout from more than one node. Filter by service and time before comparing old and new label values. Verify that severity, timestamp and message fields still parse.

## Verification

Record the first correctly enriched event for each sampled node and check for newly arriving stale labels after the ingestion delay. Keep the earlier configuration for rollback. Retroactive relabeling of retained documents is a separate data migration.
