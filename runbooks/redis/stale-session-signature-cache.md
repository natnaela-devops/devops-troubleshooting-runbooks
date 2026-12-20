# A fresh login works while an existing session fails

Redis was healthy and persistent, but a signature-dependent workflow behaved differently for an existing session. Fresh login repopulated the expected cache and the test workflow succeeded.

## Investigation

1. Compare the two sessions using a designated test account. Record the workflow stage and timestamps. Inspect the application’s effective cache settings, including units and precedence when both hour and minute settings exist.

2. Identify the exact cache key through the application's serializer. Java-serialized keys can have binary prefixes. Avoid dumping key values or searching the full production keyspace. Use a cluster-aware connection for keyed commands.

3. Read `TYPE` and `TTL` on the known test keys immediately before login and again after login. TTL −2 means the key is absent, −1 means it exists without expiry, and a nonnegative value gives remaining seconds. Different cache families can have different policies.

## Verification

Correlate cache creation and expiry with the application response. Preserve the original session for comparison. The successful fresh login established recovery for that path only. The earlier session failure still needed independent evidence.
