# Migrating from Pinchflat

You can move from upstream **Pinchflat** to **Pinchflat-NGX** without re-creating your sources. Keep the same data on disk; change how you run the container.

Pinchflat-NGX upgrades the database and settings in your **config** folder on first start. It does **not** move or rewrite your files under **downloads**.

> **Optional:** If you want a safety copy of config before you switch images, see [Backing up config before migration](https://github.com/TheBadFella/Pinchflat-NGX/wiki/Backing-up-config-before-migration). You do not need that page to migrate.

## What you keep (do not throw away)

These are the same as today:

| Item | Host (typical) | Inside the container |
|------|----------------|----------------------|
| Library database, settings, logs | `./config` | `/config` |
| Downloaded media | `./downloads` | `/downloads` |
| Port mapping | e.g. `8945:8945` | unchanged |
| Timezone env | e.g. `TZ: …` | unchanged |

Your sources, media profiles, and download history live in `./config` (SQLite at `config/db/pinchflat.db` by default).

## What you change

In `compose.yaml`, swap the **image** to the Pinchflat-NGX SQLite image. Keep the service name and mounts the same; renaming the service is unnecessary.

**Before (upstream Pinchflat example):**

```yaml
services:
  pinchflat:
    image: ghcr.io/kieraneglin/pinchflat:latest
    environment:
      TZ: America/Regina
    volumes:
      - ./config:/config
      - ./downloads:/downloads
    ports:
      - "8945:8945"
```

**After (Pinchflat-NGX):**

```yaml
services:
  pinchflat:
    image: ghcr.io/thebadfella/pinchflat-ngx:latest
    environment:
      TZ: America/Regina
    volumes:
      - ./config:/config
      - ./downloads:/downloads
    ports:
      - "8945:8945"
    restart: unless-stopped
```

The image changes; both volume mounts and the port mapping stay the same. Keep any existing settings not shown in this example.

## What you add

For a straight SQLite migration, you usually **do not** add new environment variables. Keep using the `latest` image (not `latest-postgres`) until you deliberately migrate to PostgreSQL elsewhere.

If you use Basic Auth, OIDC, or other env vars today, copy them unchanged into the NGX service block.

## What you should not change

- **Do not** point `./config` or `./downloads` at empty folders.
- **Do not** delete `pinchflat.db` or re-create sources unless you intend to start fresh.
- **Do not** change container paths `/config` and `/downloads` unless you know every path stored in the database still resolves.

Optional: rename the host folder (e.g. `./pinchflat-config` → `./pinchflat-ngx-config`) only if you update the Compose bind path to match. Container paths stay `/config` and `/downloads`.

## Switch in three steps

1. **Stop** upstream Pinchflat: `docker compose stop`
2. **Edit** `compose.yaml` as above, keeping the same config and downloads mounts.
3. **Start** NGX: `docker compose pull && docker compose up -d`, then open `http://<host>:8945`.

## Switch on Unraid

1. From the **Docker** tab, stop the existing Pinchflat container. Back up the [entire host folder mapped to `/config`](Backing-up-config-before-migration) while the container is stopped. If you are running an older upstream release, update the original image and let its database upgrade finish first. Stop it and take a new backup before switching to Pinchflat-NGX.
2. Edit that container and change **Repository** to `ghcr.io/thebadfella/pinchflat-ngx:latest`. Keep the existing host and container paths for configuration and downloads, along with the port and environment settings.
3. Click **Apply**, start the container if it remains stopped, and open **WebUI**. Wait for Migration Review to finish checking the files. If it reports inaccessible files, verify the host share is mounted and the download mapping still points to the same location before continuing.

To roll back, stop Pinchflat-NGX and restore the complete config backup before switching the Repository back to the upstream image.

## First start: migration welcome screen

When a legacy Pinchflat installation is detected, NGX shows a **migration welcome** screen and holds background operations while you review the library. New installations and installations already migrated to NGX do not need this review again.

![Welcome screen with file verification in progress and background operations held](https://raw.githubusercontent.com/wiki/TheBadFella/Pinchflat-NGX/assets/migration/02-migration-welcome.jpg)

Wait for the file check to finish. **Database Records** shows what your library database contains; **Verified on Disk** shows accessible files and their sizes. This checks readability and size, not media contents or checksums.

![Finished file check showing database totals, verified files and two inaccessible files](https://raw.githubusercontent.com/wiki/TheBadFella/Pinchflat-NGX/assets/migration/03-library-summary.jpg)

These are example captures from a test library. If files are inaccessible, check the host storage and Compose mounts, correct them, then choose **Re-scan Disk**. The review does not delete missing records or change library files.

When the results look right, choose **Looks good, continue** at the bottom of the review. This releases work held for migration; previously paused queues and disabled sources stay that way. Your configured download and retention policies can then resume. Missing channel artwork can be fetched without redownloading your media.

![Example Sources page with channels and existing downloads, without error rows or warning banners](https://raw.githubusercontent.com/wiki/TheBadFella/Pinchflat-NGX/assets/migration/04-sources-ready.png)

<details>
<summary>Welcome screen on mobile</summary>

![Mobile layout of the migration welcome screen](https://raw.githubusercontent.com/wiki/TheBadFella/Pinchflat-NGX/assets/migration/05-welcome-mobile.jpg)

</details>

> Schema upgrades run when the container starts, before this screen. The screen is a library review, not approval before database changes.

## Check that it worked

- Sources list looks complete.
- Open a source you know has downloads; paths still work.
- No unexpected mass re-download (if the welcome screen reported mount problems, fix mounts first).

<a id="channel-sources-marked-as-playlists-upcoming"></a>

## Channel sources marked as playlists

**Available in 2026.11.3, not included in 2026.11.2:** [PR #218](https://github.com/TheBadFella/Pinchflat-NGX/pull/218), reported in [issue #216](https://github.com/TheBadFella/Pinchflat-NGX/issues/216).

Some channels carried over from upstream retain the stored type **Playlist**. When a metadata refresh asks yt-dlp for one playlist entry at a channel URL, yt-dlp can write both the inner Videos playlist and the outer channel as separate JSON documents. The refresh then fails with `Error decoding JSON response` and the source's artwork is not saved.

The development build corrects these records during the startup database migration. It requires both a valid YouTube channel ID (`UC` followed by 22 letters, digits, underscores or hyphens) and a recognized YouTube channel URL: a handle, `/channel/<matching-id>`, `/c/<name>`, or `/user/<name>`. Supported handle tabs and `/channel/` tabs are included. URLs containing a `list` parameter, real playlists, and ambiguous records are left alone. The repair does not contact YouTube during startup.

Back up the config/database before testing. Use copies in a separate development instance with the same container paths. After startup, open an affected source and choose **Actions > Refresh Metadata**. Confirm that its metadata job completes and its images appear. Downloaded source images and NFO files still depend on the media profile settings and a usable series directory. Existing media, source IDs, names, locks, download settings and stored paths are preserved; the migration itself moves no files and starts no downloads. Later scans use the corrected channel type. Rolling the migration back does not restore the incorrect playlist type.

On stable **2026.11.2**, the reporter's workaround is to change the source URL to an equivalent channel URL ending in `/videos`, save it to rerun detection, then restore the original URL. Saving a changed URL also schedules indexing and metadata work. Do not delete and recreate sources or clear downloaded media to repair this problem.

<a id="startup-stops-before-migration-upcoming"></a>

## Startup stops before migration

**Available in 2026.11.3, not included in 2026.11.2:** [PR #317](https://github.com/TheBadFella/Pinchflat-NGX/pull/317), reported in [discussion #265](https://github.com/TheBadFella/Pinchflat-NGX/discussions/265).

Before running any migration, Pinchflat-NGX checks that the database in your config folder is a recognized Pinchflat or Pinchflat-NGX database. If it cannot tell, the container stops without changing the database and records the result in `legacy_migration_state.json` in the config folder.

### Coming from another Pinchflat fork

A database used by another fork usually carries that fork's extra migrations, and Pinchflat-NGX will not start on it. Before switching, follow that fork's own instructions for returning the database to upstream Pinchflat. Then check a copy of the database:

```bash
sqlite3 -readonly db/pinchflat.db 'SELECT count(*), max(version) FROM schema_migrations;'
```

An upstream Pinchflat database prints `77|20250317213740`. Any other count or a larger version means the fork's migrations are still present.

### Startup error messages

| Message | Meaning | What to do |
|---|---|---|
| `Migration provenance could not be established: <reason>` | The database was not recognized, for example because a fork's migrations are still present. | Back up the config folder, fix the database, then restart. The development build checks the database again on every start, so no other step is needed once it is fixed. |
| `Migration provenance is locked: a pending migration review no longer matches the database at this path` | An earlier start found an upstream database and prepared the migration review, then the database file was replaced. | Put back the database that belongs to the review, or restore your config backup. |
| `Cannot read migration provenance from <path>; ...` | The state file at that path is unreadable, corrupt or larger than 1 MB. | Check that the container user can read and write the config folder. If the file is corrupt, back up the config folder, move the file aside and restart. |

When the development build replaces a blocked file written by 2026.11.2 or earlier, it first keeps a copy as `legacy_migration_state.json.blocked-<timestamp>`. Blocked files written by the development build are not copied, because they are recreated on each start.

### Workaround on 2026.11.2

On stable **2026.11.2**, a blocked state file is never checked again, even after the database is fixed. Every start fails with `Cannot read migration provenance; restore the config backup`. To recover:

1. Stop the container and back up the whole config folder.
2. Confirm the database prints `77|20250317213740` with the command above.
3. Rename `legacy_migration_state.json` to `legacy_migration_state.json.old`. Do not delete it.
4. Start the container. Pinchflat-NGX checks the database again and shows the migration welcome screen.
