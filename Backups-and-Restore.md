# Backups and restore

The `/config` mount contains application state, including managed plugin archives and per-plugin options under `extras/yt-dlp-plugins` and `extras/yt-dlp-plugin-configs` in **2026.11.0**. On the SQLite image that includes the database, logs, cookies, and
metadata. Back it up as one unit. The `/downloads` mount contains media and can use a separate schedule according to its
size and value.

On the PostgreSQL image, `/config` still holds logs, cookies, metadata, and in-app dumps, but the live database lives in
the PostgreSQL volume. Back up both.

## Create a consistent SQLite backup

For a simple filesystem backup, stop the container before copying `config`:

```sh
docker compose stop pinchflat-ngx
cp -a ./config ./config-backup-YYYY-MM-DD
docker compose start pinchflat-ngx
```

Adjust the service name and paths to match your Compose file. Backup software may use an atomic filesystem or volume
snapshot instead, but the snapshot must include the SQLite database and its WAL files from the same point in time.

Do not treat a copy of only `pinchflat.db` taken from a running WAL-mode database as a complete backup.

## PostgreSQL in-app dumps

<a id="upcoming-on-master"></a>

### Backups in 2026.11.0

After [the backup navigation fix](https://github.com/TheBadFella/Pinchflat-NGX/pull/169), open **Config > Backups** (`/backups`) to create a PostgreSQL dump or download a completed one. The former `/settings/backups/...` download links remain compatible. **Settings > PostgreSQL Backups** bookmarks lead to the standalone page. On SQLite, this page explains why PostgreSQL dumps are unavailable; use the consistent filesystem backup above instead. Backup contents, retention and restore requirements are unchanged.

On **2026.10.20**, use the former Settings location. The steps below describe **2026.11.0**.

The PostgreSQL image can create custom-format `pg_dump` backups from **Config > Backups**. The SQLite image
shows that section as unavailable.

1. Open **Config > Backups**.
2. Set **Backups to Keep** (1–100, default 7) and save if you change it.
3. Click **Create and Download Backup**.

Credentials come from the running app's `DATABASE_URL`. Pinchflat-ngx passes them to `pg_dump` through PostgreSQL's `PG*`
environment variables, never as command-line arguments or rendered UI text.

Completed dumps are stored under `/config/extras/backups` unless `POSTGRES_BACKUP_PATH` points somewhere else. Keep that
path on a persistent volume. Failed or cancelled dumps are written as temporary `.partial` files and removed; stale
partial files are cleaned up before a later backup. After a successful dump, older completed files beyond the retention
count are deleted.

Filenames use a UTC timestamp through microsecond precision:
`pinchflat-ngx-postgres-YYYYMMDD-HHMMSS-ffffff-<id>.dump`.

These dumps are PostgreSQL database state only. They do not include downloaded media, `/config` secrets other than the
dump files themselves, or the PostgreSQL server volume. Pinchflat-ngx does not restore a dump automatically and does not
convert SQLite to PostgreSQL.

## Restore a PostgreSQL dump

1. Stop Pinchflat-ngx.
2. Provision a compatible PostgreSQL 18 database that is not in use by a running Pinchflat-ngx instance.
3. Restore with matching `PG*` connection environment (or a protected `.pgpass` file):

```sh
pg_restore --clean --if-exists --no-owner --no-privileges \
  --dbname="$PGDATABASE" /config/extras/backups/pinchflat-ngx-postgres-YYYYMMDD-HHMMSS-ffffff-<id>.dump
```

Review the target before using `--clean`. Start Pinchflat-ngx afterward so its normal migration check can run. Restore
downloaded media separately from your media backup.

## Restore a SQLite config backup

1. Stop the container with `docker compose down`.
2. Move the current config directory aside instead of overwriting it.
3. Restore the complete backup to the path mounted at `/config`.
4. Confirm its ownership and permissions.
5. Start the same Pinchflat-ngx image version that created the backup.
6. Run `docker compose up -d` and inspect container health and logs.

Verify several sources, media paths, Settings, and **Settings > Diagnostics** before deleting the old config directory.

## Test restores

Periodically restore into an isolated container with a different host port and copied or read-only media storage. Never
point a restore test at the active config directory.

## Preview duplicate YouTube records

**Available in 2026.12.0:** The preview is available ([PR #460](https://github.com/TheBadFella/Pinchflat-NGX/pull/460)). To inventory duplicate YouTube records before a shared-library migration, use a development image built from commit `dc0eb326` or a later commit that includes it. Restore a consistent backup into an isolated Pinchflat-ngx instance using the same database adapter as the backup. Run the command against that copy. Apply the development build's normal database migrations first, then stop the test application while you collect the report. For PostgreSQL, leave the isolated database service running.

```sh
docker compose run --rm --no-deps -T -e LOG_LEVEL=warning pinchflat-ngx /app/bin/pinchflat eval '
  Application.load(:pinchflat)
  {:ok, page, _} = Ecto.Migrator.with_repo(Pinchflat.Repo, fn _ ->
    Pinchflat.Library.MigrationPreview.report()
  end, log: false)
  IO.puts(Jason.encode!(page, pretty: true))
'
```

Replace `pinchflat-ngx` with the service name in your Compose file. The report lists up to 100 video IDs per page. If `next_after_video_id` contains an ID, pass it as the first argument to `report` (for example, `report("QDaiASMR001")`) and repeat until the cursor is `null`.

Each group shows where the video was acquired, its recorded file paths, and the playlist positions and watch records that refer to it. Review unresolved or conflicting channel IDs and differences in format or retention before deciding how to consolidate the records. A recorded path only shows what the database references. The preview leaves database records and media files untouched. Keep the report private because it contains local paths and source names.

**Available in 2026.12.0, [PR #461](https://github.com/TheBadFella/Pinchflat-NGX/pull/461).** Normal startup adds a shared library ID for each existing YouTube video and links its source records. The migration preserves stream links, paths, jobs, and files. Existing copies stay in place for review. The read-only report above still shows where those copies are recorded.

<a id="duplicate-videos-preview-upcoming"></a>

**Upcoming on `dev` ([PR #500](https://github.com/TheBadFella/Pinchflat-NGX/pull/500), commit [`ec492845`](https://github.com/TheBadFella/Pinchflat-NGX/commit/ec492845), [#481](https://github.com/TheBadFella/Pinchflat-NGX/issues/481)). Not yet in a stable release:** You can also browse this read-only preview in the web UI under **File Reconciliation > Duplicate Videos** (`/reconciliation/duplicates`). It paginates 50 YouTube video IDs per page via `?after=<video_id>`, links each source name and item (`View item`), flags distinct paths and quality/retention differences, shows recorded format, active Media Watch protection (excluding released watches), and playlist counts. No files or database records are modified.


## Include watched originals in backups

**Available in 2026.11.0:** [PR #173](https://github.com/TheBadFella/Pinchflat-NGX/pull/173) adds the watch-window behavior below. **2026.10.20** does not include it.

Watch records and events are database state; their archived media and associated files are under `<media_directory>/.pinchflat-originals/`. Back up the database, media volume including this directory, and config/extras together at a consistent recovery point. A PostgreSQL dump or SQLite database copy alone does not contain the archived bytes. Preserve archive paths, mounts and recovery files when restoring. See [Watch downloaded videos](Watch-downloaded-videos#backups-transfer-and-recovery).
