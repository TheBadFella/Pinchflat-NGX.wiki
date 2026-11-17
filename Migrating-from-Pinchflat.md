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

## Channel sources marked as playlists (upcoming)

**Upcoming on `dev`, not included in 2026.11.2:** [PR #218](https://github.com/TheBadFella/Pinchflat-NGX/pull/218), reported in [issue #216](https://github.com/TheBadFella/Pinchflat-NGX/issues/216).

Some channels carried over from upstream retain the stored type **Playlist**. When a metadata refresh asks yt-dlp for one playlist entry at a channel URL, yt-dlp can write both the inner Videos playlist and the outer channel as separate JSON documents. The refresh then fails with `Error decoding JSON response` and the source's artwork is not saved.

The development build corrects these records during the startup database migration. It requires both a valid YouTube channel ID (`UC` followed by 22 letters, digits, underscores or hyphens) and a recognized YouTube channel URL: a handle, `/channel/<matching-id>`, `/c/<name>`, or `/user/<name>`. Supported handle tabs and `/channel/` tabs are included. URLs containing a `list` parameter, real playlists, and ambiguous records are left alone. The repair does not contact YouTube during startup.

Back up the config/database before testing. Use copies in a separate development instance with the same container paths. After startup, open an affected source and choose **Actions > Refresh Metadata**. Confirm that its metadata job completes and its images appear. Downloaded source images and NFO files still depend on the media profile settings and a usable series directory. Existing media, source IDs, names, locks, download settings and stored paths are preserved; the migration itself moves no files and starts no downloads. Later scans use the corrected channel type. Rolling the migration back does not restore the incorrect playlist type.

On stable **2026.11.2**, the reporter's workaround is to change the source URL to an equivalent channel URL ending in `/videos`, save it to rerun detection, then restore the original URL. Saving a changed URL also schedules indexing and metadata work. Do not delete and recreate sources or clear downloaded media to repair this problem.
