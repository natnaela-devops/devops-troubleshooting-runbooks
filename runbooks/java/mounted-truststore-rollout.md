# Java integration still fails TLS after a truststore update

Updating a shared Java truststore required reconciling namespace-local copies and confirming which truststore the running JVM used. Successful token requests provided the application-level check.

## Investigation

1. Capture the failing exception, requested hostname and certificate chain from the workload’s network path. Distinguish a missing issuer, expired certificate and hostname mismatch before changing trust.

2. Inspect the Deployment’s volume source, mounted path and JVM truststore option. Check each consuming namespace independently. A Secret name can refer to different contents in each namespace.

3. Compare the mounted truststore checksum across intended consumers and inspect trusted issuer entries locally. Keep passwords out of command history and incident notes. Check whether the mount uses subPath and whether the JVM reloads trust material.

4. Deploy the corrected Secret and runtime options through the existing rollout process, one consumer group at a time. Retain the previous material for rollback.

## Verification

Use each affected client to make its normal token request and check the response status without recording tokens. A matching checksum establishes file consistency. Successful requests establish that the client used a working trust path.
