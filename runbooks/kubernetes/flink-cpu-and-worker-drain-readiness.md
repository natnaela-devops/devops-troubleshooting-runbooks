# Flink CPU requests and RKE2 worker drain readiness

Tuning Flink CPU requests freed 11.25 schedulable cores while all nine jobs remained running under pilot load. A separate read-only drain assessment identified strict Redis placement and storage disruption budgets.

## Investigation

1. Use `kubectl describe node "$NODE"` for allocatable and requested resources. Use `kubectl top nodes` for observed usage if metrics are available. Calculate headroom separately on each eligible worker and exclude nodes reserved for other workloads.

2. Record Flink job state, task slots, restarts, checkpoint duration and failures, lag and backpressure before tuning. Review historical peaks. Change one workload group at a time and retain the prior resource settings.

3. For a proposed drain, list pods with `kubectl get pods -A --field-selector spec.nodeName="$NODE" -o wide` and budgets with `kubectl get pdb -A`. Check each affected controller’s affinity, taints, topology spread, volume placement and surge requirements against the surviving workers.

4. Stop the maintenance plan when a budget blocks eviction or strict spread prevents rescheduling. Identify which workload or storage owner must resolve the constraint. Free CPU alone cannot clear either condition.

## Verification

After tuning, compare checkpoint behavior, lag, restarts and node headroom with the baseline. Pilot stability was observed. Peak-load capacity, failover and successful drain execution require separate tests.
