# Move an existing SQLite library to PostgreSQL

Applies to **2026.11.2**. Upgrade the SQLite source to the matching version before preparing its retained snapshot.

SQLite remains supported. Switching images alone does not transfer your library. This optional flow copies data only after you click **Migrate to Postgres** in the configured PostgreSQL build.

## Prepare both databases

1. Update your SQLite installation to the matching NGX release first. The importer requires the current source schema; it refuses older, newer or unrecognized tables/columns. Complete any legacy migration review before planning this separate database move.
2. Stop the SQLite container. Back up config and downloads together while stopped, retaining the SQLite database and any WAL/SHM companions. Keep that container stopped throughout transfer and review.
3. Configure the PostgreSQL image and a reachable PostgreSQL server. Keep the same config and downloads mounts and container paths. Use an empty target application database; existing profiles, sources, media, jobs or metadata are refused. Its freshly seeded default settings will be replaced by your retained SQLite settings.
4. Set `SQLITE_MIGRATION_SOURCE` to the retained SQLite database path in the container, usually `/config/db/pinchflat.db` (some older installations use `/config/pinchflat.db`). Keep it configured through review. Start the PostgreSQL container. The normal application schema migrations still run before the transfer screen opens.

For example, add these settings to your existing PostgreSQL service:

```yaml
environment:
  DATABASE_URL: ecto://pinchflat:your-password@postgres/pinchflat
  SQLITE_MIGRATION_SOURCE: /config/db/pinchflat.db
  POSTGRES_BACKUP_PATH: /config/extras/backups
volumes:
  - ./config:/config
  - ./downloads:/downloads
```

Use your actual connection settings and keep them private. The database adapter is compiled into the PostgreSQL image; setting a variable on the SQLite image does not change its adapter. Diagnostics shows the active database type.

## Transfer and review

**Available in 2026.11.0:** [the settings navigation fix](https://github.com/TheBadFella/Pinchflat-NGX/pull/169) adds **Config > PostgreSQL Migration** and **Settings > Database > Review PostgreSQL migration**, both opening `/postgres_migration`. On `dev`, [PR #247](https://github.com/TheBadFella/Pinchflat-NGX/pull/247) removes the Settings entry; use **Config > PostgreSQL Migration** or the link on **Config > PostgreSQL Backups**. The SQLite build shows setup guidance; it cannot start a transfer. The PostgreSQL build retains the existing prepare, migrate and review gates described below. Opening this page does not start a transfer.

The PostgreSQL instance holds background processing while migration review is pending. Management API writes return 423; normal API authentication still applies. This protects the copied library from downloads, retention and reconciliation before review. See [API access](API-access).

**Available in 2026.11.1 ([PR #194](https://github.com/TheBadFella/Pinchflat-NGX/pull/194)):** When the PostgreSQL transfer is pending, browser navigation goes to `/postgres_migration` before onboarding can change settings or create a source or media profile. Direct creation forms and their submissions are held too. Previously opened interactive pages return to migration review when they reconnect. If both legacy SQLite review and PostgreSQL transfer review are pending, PostgreSQL review opens first. Authentication still runs before the migration gate. On **2026.11.0**, open `/postgres_migration` directly before using onboarding; do not create profiles or sources in the target database.

Opening the migration page does not start a copy. A failed or interrupted transfer stays held so you can inspect its status and retry. After confirmation, restart the PostgreSQL container to clear the boot hold. A completed transfer with its boot hold cleared allows normal navigation even if `SQLITE_MIGRATION_SOURCE` remains configured.

Confirm that the old instance is stopped and coherent backups exist, then click **Migrate to Postgres**. The server:

- Opens the source read-only and checks its schema, integrity and relationships.
- Checks capacity for a new SQLite snapshot, creates a unique backup with `VACUUM INTO`, and retains it with restricted permissions. This includes committed WAL data rather than copying a live database file alone.
- Locks the empty target, copies application tables in dependency order and preserves IDs, UUIDs, metadata, preferences, timestamps, file paths and source pause choices.
- Converts SQLite booleans, JSON/arrays and timestamps to PostgreSQL types. PostgreSQL search triggers rebuild search vectors; explicit IDs are followed by sequence resets.
- Includes current sharing tokens and completed legacy-review records, typed arrays and retired allocation history. Sequence changes roll back with a failed transfer.
- Retains completed job history. Interrupted executing jobs become retryable, lose old node ownership and regain one attempt. No media files are moved or downloaded by the transfer.
- Compares every copied field and row count before committing the library and its review record together.

Refresh the page to see the outcome. Review table counts, downloaded-item count, recorded bytes and missing media paths. Recorded bytes come from the database; they are not a fresh filesystem measurement. Missing paths remain recorded. Verify the downloads mount before resuming anything.

Runtime queue pauses are not stored in the old SQLite database. The review screen therefore asks which queues should stay paused and defaults to keeping all of them paused. Source-level pause choices are copied. Choose the queues you want to keep paused, confirm the library, and **restart the PostgreSQL container** to apply those choices and restore normal startup tasks/plugins. Confirmation does not resume work in the current process.

## Files larger than 2 GiB

**Available in 2026.11.0:** [PR #182](https://github.com/TheBadFella/Pinchflat-NGX/pull/182) fixes [issue #181](https://github.com/TheBadFella/Pinchflat-NGX/issues/181) by widening PostgreSQL's recorded media size to 64 bits. Stable **2026.10.20** can fail a transfer or download completion when a file is larger than 2,147,483,647 bytes.

Update the SQLite installation to the matching release before stopping it and starting the transfer. SQLite already stores 64-bit sizes; its existing media table and file paths are preserved. The PostgreSQL build widens its size column during normal startup migrations, before the transfer starts. This can hold a table lock while PostgreSQL rewrites the column, so allow the upgrade to finish.

If a transfer failed because of a large size, keep the old instance stopped and retry after both builds have been updated. Failed transfers roll back the target rows and retain the source and backup snapshots. Do not delete or redownload the large media files to work around this error. A database rollback that would narrow an existing size outside the 32-bit range is refused.

Transfer exceptions now log the exception type and, for server errors, the PostgreSQL error code. The review report still shows `transfer_failed`; inspect the container log for the cause. Exception messages and copied values are omitted because they can contain credentials.

<a id="upcoming-large-library-transfer-fixes"></a>

## Large-library transfer fixes

**Available in 2026.11.2 ([PR #198](https://github.com/TheBadFella/Pinchflat-NGX/pull/198), [PR #199](https://github.com/TheBadFella/Pinchflat-NGX/pull/199)):** These changes address [Discussion #197](https://github.com/TheBadFella/Pinchflat-NGX/discussions/197). Stable releases through **2026.11.1** do not include them.

Readback validation uses the last copied ID to fetch the next batch. It avoids repeatedly scanning earlier rows as a large table progresses. This does not guarantee a particular transfer time; database and storage performance still matter.

Timestamps are normalized to the target column's precision before copying and validation. For second-precision columns, `2026-10-07 01:02:03.987654` becomes `2026-10-07 01:02:03`. Job timestamps in columns that support microseconds retain their fractions. The SQLite source remains unchanged. Whole-number progress values such as `100` and `100.0` are normalized before validation, so equivalent SQLite and PostgreSQL float values do not produce a false checksum mismatch.

If validation fails, the log and migration report identify the table, source and target row counts, and whether the count or field checksum differed. For field-checksum mismatches, diagnostics can also identify the differing row ID, column and value types without revealing the copied values. Copied values and credentials are omitted. Keep the migration held and include these details when reporting the failure.

The migration screen explains the automatic checks before starting. If an attempt fails, it shows the next action for the reported error and, for a validation mismatch, the table and counts. Correct the cause, confirm the stopped-instance and backup checkboxes again, then choose **Retry migration**. Processing stays held until a successful copy is reviewed and the container is restarted. Integrity failures require a coherent source or backup; the importer does not delete source rows to bypass them.

Before creating a new snapshot, each attempt removes earlier `sqlite-before-postgres-*.db` files in the backup directory, then checks free space. The currently opened source and backups with other names are retained. Keep your separate coherent config/download backup: an earlier migration snapshot is removed even if the new attempt fails. Do not use the migration snapshot directory to retain historical copies with this filename pattern.

The same release widens all three task progress byte counters to 64 bits on PostgreSQL. This fixes progress-update crashes during new downloads above 2 GiB as well as transfers containing large task counters. The earlier media-size fix alone did not cover these task columns. See [large-download recovery](Download-recovery#postgresql-progress-errors-above-2-gib).

## Errors and retry

A failed copy rolls back the target application rows. The original database remains available, along with any snapshot created by the current attempt; earlier matching migration snapshots may already have been pruned as described above. Keep the old container stopped and fix the reported condition before retrying:

| Result                                                                                    | Action                                                                                                                                            |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `source_unavailable` / `source_read_failed`                                               | Check the configured path, mounted config directory, permissions and SQLite WAL access. The importer will not create a new empty source database. |
| `unsupported_source_version` / `unsupported_source_tables` / `unsupported_source_columns` | Use matching current NGX images. Do not delete unexpected tables or columns to force acceptance.                                                  |
| `source_integrity` / `source_foreign_keys` / `source_settings`                            | Check and recover the SQLite installation or its coherent backup before trying again.                                                             |
| `backup_space_unavailable`                                                                | Ensure the backup filesystem has room for the source snapshot plus 10 MB and supports the capacity check.                                         |
| `target_not_empty`                                                                        | Use a separate empty application database. The importer will not merge or overwrite an existing library.                                          |
| `validation_mismatch` / `unsupported_column_type`                                         | Keep the backup and report the unsupported case. Do not resume jobs.                                                                              |
| `migration_busy`                                                                          | Another transfer owns the database lock. Wait and refresh; do not start a second instance to bypass the hold.                                     |
| `interrupted`                                                                             | After the previous process is stopped, restart this container and retry the rolled-back transfer.                                                 |
| `transfer_failed`                                                                         | Check database availability, server storage, permissions and supported types. The exported status omits credentials and SQL parameter values.     |

Backup filesystem capacity is checked locally. Capacity on a remote PostgreSQL server must be monitored by its administrator. The transfer fails transactionally if the server rejects writes; it does not inspect the remote server's disk.

## Rollback limits

Before normal PostgreSQL processing resumes, you can stop the new container and restore the coherent config/download backup to a separate directory, then start the matching SQLite image with that restored pair. Keep the migrated state separately for investigation.

After new work runs in PostgreSQL, the retained SQLite snapshot does not contain those changes. Switching back is not a reverse synchronization; restore a coherent database and filesystem pair that represents the same point in time. Never run both instances against the same downloads mount.

## Transfer watch state and archived files

**Available in 2026.11.0:** [PR #173](https://github.com/TheBadFella/Pinchflat-NGX/pull/173) adds the watch-window behavior below. **2026.10.20** does not include it.

The transfer includes watch records and notification/history events. It does not copy archived media bytes: retain the same media/config mounts and container paths, including `.pinchflat-originals`, and back them up with the database before starting. After transfer and review, inspect representative **Watch details** and saved-original access before allowing replacements. See [Watch downloaded videos](Watch-downloaded-videos#backups-transfer-and-recovery).
