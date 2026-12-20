# Verify an OpenSearch snapshot by restoring a searchable index

A manual restore drill recovered more than 2.5 million searchable documents. Daily snapshots were enabled separately. Use a completed snapshot from the schedule when the question is whether scheduled backups are recoverable.

## Run a scoped restore

Use an isolated recovery cluster when available. Check disk headroom and snapshot compatibility first. In Dev Tools, replace the example repository, snapshot, source index and destination throughout. Pick one ordinary application index and a unique destination outside live aliases, ingestion patterns and retention policies.

```http
GET /_snapshot/example-repo/example-snapshot
HEAD /drill-example-index
```

Confirm snapshot state is SUCCESS, the source index is listed, and the destination returns 404 with an account allowed to inspect it. Stop on an existing destination or an authorization error.

```http
POST /_snapshot/example-repo/example-snapshot/_restore
{
  "indices": "example-index",
  "rename_pattern": "^example-index$",
  "rename_replacement": "drill-example-index",
  "include_aliases": false,
  "include_global_state": false,
  "partial": false
}
```

## Verify recovery and search

```http
GET /drill-example-index/_recovery?human
GET /_cluster/health/drill-example-index?level=shards
GET /drill-example-index/_count
GET /drill-example-index/_search
{
  "size": 1,
  "_source": false,
  "query": { "match_all": {} }
}
```

Wait for all primary shards to become active. Confirm zero failed shards in the count and search responses. Compare the count with a known snapshot-time baseline when available and search for a known pre-snapshot record. A live index may have grown since the backup. If primaries remain unassigned, inspect the allocation explanation for a restored shard and check disk thresholds and allocation constraints. If the count matches but the expected record is missing, verify its original index and ingestion time.

Record the snapshot ID, restored index, count, search result and recovery duration. Remove only the named drill index through the normal cleanup process once verification is recorded.

[OpenSearch restore API](https://docs.opensearch.org/latest/api-reference/snapshots/restore-snapshot/)
