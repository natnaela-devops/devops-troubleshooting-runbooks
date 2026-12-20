# Keycloak migration passes import but login still needs verification

The upgrade rehearsal covered 130 users. A smaller dry run found zero conflicts, and selected gateway users completed login and a transaction. The back-office migration later passed pilot login. These were separate migrations with different acceptance criteria.

## Investigation

1. Record the source version, database provider, realm and export mode. A dev-file installation and a PostgreSQL-backed installation require different extraction procedures. Protect the export as credential-bearing data.

2. Restore into an isolated target and verify the intended realm exists before running a user-only import. If PostgreSQL rejects the connection, check the connecting host, database, role and matching access rule before investigating realm data.

3. Compare per-realm counts and selected account IDs, enabled state, required actions, role mappings and federated identity links. Record collisions separately. Use aggregate results in handover notes.

4. Use a designated test account for a fresh browser login. Check the discovery document’s issuer against the gateway configuration, then call a protected read-only route. Check redirect URI, cookies and application logs if browser login succeeds but the gateway rejects the session.

## Verification

Record which realm, client and account cohort passed. Keep the previous identity service and a database recovery point available during cutover. Full gateway migration and the separate back-office database migration remained open in the reporting period.
