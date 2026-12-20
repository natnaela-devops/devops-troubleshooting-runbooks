# pgBackRest backup authentication and WAL archiving

Backup authentication failed on the PostgreSQL and TimescaleDB estate. After correcting access, the operator verified WAL archiving and completed full and differential backups.

## Investigation

1. Identify the failing stanza, host, OS identity and command from the first error. Distinguish PostgreSQL login, SSH transport and repository permissions. Inspect configuration references without printing passwords.

2. Run `pgbackrest --stanza="$STANZA" info` as the backup identity. Inspect the database endpoint, port, role and applicable pg_hba rule if the database rejected authentication. Apply a scoped correction through the managed configuration.

3. Run `pgbackrest --stanza="$STANZA" check` in the appropriate primary context. Check `SELECT archived_count, failed_count, last_archived_time, last_failed_time FROM pg_stat_archiver;`. Compare timestamps before and after the check because counters include historical failures.

4. Run the intended backup through the existing job and inspect stanza info for the new backup label, type and stop time. Confirm a differential backup references a valid full backup.

## Verification

Record successful archive and backup evidence independently. A timed restore to an isolated instance plus an application read is a separate recovery drill.
