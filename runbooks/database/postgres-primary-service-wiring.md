# Verify which PostgreSQL primary a Kubernetes Service reaches

Two independent PostgreSQL instances could have primaries on different hosts. After changes to replication management, host-level health alone could not identify the writable endpoint for a particular application database.

## Diagnose and correct

1. For the intended Service capture namespace, port, target port and EndpointSlice addresses. Map those endpoints to the correct PostgreSQL instance. Check the system identifier through approved administrative tooling when multiple clusters share hosts.

2. From a read-only application connection run `SELECT current_database(), inet_server_addr(), inet_server_port(), pg_is_in_recovery();`. Repeat from a fresh connection and compare with direct role checks on the relevant servers.

3. On the expected primary inspect `pg_stat_replication`. On the standby inspect `pg_stat_wal_receiver` and replay progress during ordinary writes. Review lag in context of actual write activity. Do not promote a standby to diagnose a routing mismatch.

4. Trace who owns the application endpoint and who owns promotion. A manually maintained primary endpoint can become stale even with healthy streaming replication. Check other co-located PostgreSQL instances before proposing any service or daemon retirement.

## Acceptance and rollback

Confirm fresh application connections consistently reach the intended database and role, standby streaming continues, and a representative application read succeeds. A successful routing check does not establish automatic failover.
