# PostgreSQL restore stops on an unsupported session setting

A plain SQL dump produced by newer tooling included `SET transaction_timeout`. The older target rejected that setting during a TimescaleDB migration rehearsal.

## Investigation

1. Read the dump header for the source server and pg_dump versions. Run `SHOW server_version;` on the target and check the installed TimescaleDB extension version if applicable.

2. Use an empty disposable database with the required extensions and owners. For a plain SQL dump, run `psql -X -v ON_ERROR_STOP=1 -d "$TEST_DB" -f "$DUMP"` and retain the first error. Archive-format dumps need pg_restore.

3. For this case, review the exact unsupported SET statement in a working copy. Preserve the original dump and diff the copy. Removing a session setting addresses only that incompatibility. If schema, extension or data statements also fail, resolve version compatibility before retrying.

4. Start the retry on a fresh target. A partially restored database can mask the original issue with duplicate-object errors.

## Verification

Check expected schemas, owners, representative row counts, extension state and a read through the application. The reported rules database restore succeeded. Treat later dumps as separate compatibility tests.
