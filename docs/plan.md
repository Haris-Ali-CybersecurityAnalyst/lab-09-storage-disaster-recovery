# Work plan

| Phase | Work | Done when |
|---|---|---|
| 1. Storage | Three LVM volumes for data, WAL and backup staging | A volume grows online with no data loss |
| 2. Database | PostgreSQL with test data and a stored checksum for each table | Checksums can be reproduced |
| 3. Backup | Encrypted base backups and continuous WAL archiving to a second server | `pg_verifybackup` passes, and the primary cannot delete old backups |
| 4. Restore | Automated restore to an empty server, to a chosen time | Row counts and checksums match |
| 5. Failure tests | The five tests in the README | Each has a log with times |
| 6. Report | RPO and RTO compared with the targets | Missed targets are explained, not hidden |

## Decisions to make first

- **`pg_basebackup` or pgBackRest.** The first shows the mechanism. The second is closer to production.
- **Where the encryption key is kept.** It must survive the loss of the primary server, or the backups are useless.

## Out of scope

Replication and automatic failover. They protect against a lost server but copy a dropped table at once, so they do not replace backups.
