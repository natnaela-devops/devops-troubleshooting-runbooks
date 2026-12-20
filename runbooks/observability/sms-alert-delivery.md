# Trace an SMS alert from rule to handset

The SMS gateway was reachable from workers and application pods. A controlled test verified delivery to one recipient. Broad production routing was deferred until dependent services were ready.

## Investigation

1. Choose one test recipient and one uniquely labeled test alert. Record timestamps and keep the test route narrow. Use the secrets already mounted by the adapter and redact recipient and message content in evidence.

2. From the adapter’s network context check DNS and TCP connectivity to the configured gateway. Inspect the adapter’s upstream response for rejection or acceptance. A successful socket test or gateway queue acknowledgement alone cannot prove handset delivery.

3. For Alertmanager, inspect the alert labels, selected receiver, silence and inhibition state, group timing and adapter logs. For an OpenSearch monitor, inspect its trigger and action history separately. Identify where the test event last appeared.

## Verification

Match the unique test message and time at the handset. Resolve the test alert, remove the temporary route and confirm ordinary routing resumes. Record which alert source and receiver were actually exercised.
