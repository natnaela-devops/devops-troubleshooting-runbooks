# Redis replicas retain a stale primary address after pod restarts

Restarting pods changed their addresses. A replica retained an obsolete upstream address, even though Kubernetes had running pods. The service records describe continuous address reconciliation after the initial recovery work.

## Investigation

1. Identify whether the affected service uses Redis Cluster or primary/replica replication. Map current pod addresses and persistent volumes. Discover roles from Redis instead of assuming a StatefulSet ordinal is primary.

2. On each member use `INFO replication` and `ROLE` through the normal authenticated connection. Compare the replica’s upstream address, link status and replication offsets with the current primary. In cluster mode also inspect `CLUSTER NODES` and `CLUSTER INFO` from more than one member.

3. Trace how peers are discovered after startup. Inspect the persisted membership configuration and reconciliation process. A startup-only address update can miss a later peer restart. Preserve persistent state and identify the authoritative primary before changing replication relationships.

## Verification

Confirm the expected members and links, advancing offsets under normal traffic and full slot coverage for cluster mode. Use an approved rehearsal to watch a single pod change address. Record time to reconnect and verify a known test record. Historical recovery timings apply only to the recorded drill.
