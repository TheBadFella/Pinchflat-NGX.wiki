# Upgrading and rollback

Back up the config directory before changing image versions. It contains the database and application state needed for a
restore.

<a id="session-key-upgrade-upcoming"></a>

## Session key upgrade

Available in 2026.11.3 ([PR #255](https://github.com/TheBadFella/Pinchflat-NGX/pull/255)). Not included in **2026.11.2**.

Self-hosted containers without an explicit `SECRET_KEY_BASE` generate and persist their own session key on first start after this upgrade. Existing browser sessions are invalidated; OIDC users need to sign in again once. The library, downloaded media and scheduled jobs are unchanged by this fix. Installations with an explicit key continue using it.

Keep the `/config` mount persistent, writable by the application user, and backed up with hidden files included. The generated key must survive container recreation. If startup reports that it cannot store the key, correct the config-directory permissions or configure a stable random key as described in the [environment-variable reference](Environment-Variables#session-signing-key-upcoming). This fix adds no database schema migration; other changes included in an upgrade can still require one.

## Upgrade

From the directory containing `compose.yaml`:

```sh
docker compose pull
docker compose up -d
docker compose ps
```

If the deployment uses a pinned tag, update it in `compose.yaml` before pulling. Open Pinchflat-ngx and review **Settings >
Diagnostics** after the container becomes healthy.

Do not interrupt the container while startup migrations are running.

When upgrading to **2026.10.19**, review [API authentication](API-access) if you use an API client, especially with OIDC. General management API requests require configured Basic Auth credentials on authenticated deployments. Also review [retention and protection](Retention-and-protection): clearer guidance does not change the existing cutoff-cleanup rule.

Read the [feature guides](Pinchflat-ngx-Features) for the released controls rather than using a PR description as a permanent manual.

## Upgrading to 2026.12.0

Back up the pre-upgrade database, configuration, downloads and any saved originals together. PostgreSQL installations need a database backup in addition to the application config. Let the startup migrations finish and check **Settings > Diagnostics** after the container becomes healthy.

Existing media profiles inherit the global codec order until you enable their override. If you used a development build that stored automatic quality check delays in hours, the upgrade converts them to minutes. A saved two-hour delay becomes 120 minutes.

If you go back to the old image, restore that version's database and matching config and media from the backup. The old image does not undo the schema changes.

Use `2026.12.0` for SQLite or `2026.12.0-postgres` for PostgreSQL. See the [release notes](https://github.com/TheBadFella/Pinchflat-NGX/releases/tag/2026.12.0).

## Upgrading to 2026.11.3

This release refreshes Sources, library views and global search, adds section navigation and setting search to long forms, and expands per-source download controls. See the [release notes](https://github.com/TheBadFella/Pinchflat-NGX/releases/tag/2026.11.3) for the full list.

Back up coherent database, config and media state first. Startup runs 12 database migrations, including three one-way data repairs:

- Clearly identified YouTube channels still stored as playlists become channels. Names, settings and media paths are kept. See [channel sources marked as playlists](Migrating-from-Pinchflat#channel-sources-marked-as-playlists-upcoming).
- Single-video sources lose index and download cutoffs, title filters and duration limits, which never applied to them.
- Channel Discovery suggestions that were accepted but never saved as a source return to the suggestion list. See [Channel Discovery](Channel-Discovery).

Changing the image tag back does not reverse these data changes. Keep the pre-upgrade backup for a full restore.

Self-hosted containers without an explicit `SECRET_KEY_BASE` generate and keep their own session key, so existing browser sessions sign in again once. See [session key upgrade](#session-key-upgrade-upcoming). Root startup remains the default; optional non-root startup is described in [file permissions](Installation#file-permissions). New sources start with **Download Members-only Media** off; existing sources keep their setting.

Use `2026.11.3` for SQLite or `2026.11.3-postgres` for PostgreSQL; moving tags are `latest` and `latest-postgres`.

## Upgrading to 2026.11.2

This release adds [bulk failed-download retries](Download-recovery#retry-failed-downloads-in-bulk), [discarded-job reset controls](Diagnostics#queue-controls), and [large-library transfer fixes](SQLite-to-PostgreSQL-migration#large-library-transfer-fixes). It also fixes new PostgreSQL downloads failing above 2 GiB, including [issue #201](https://github.com/TheBadFella/Pinchflat-NGX/issues/201).

Back up coherent database, config and media state first. PostgreSQL startup automatically widens the task progress downloaded-byte, total-byte and speed columns to 64 bits. Allow it to finish; changing these columns may hold a table lock. SQLite keeps its existing 64-bit task counters without rebuilding the table. Retry affected downloads after the migration; discarded jobs need an explicit retry. Changing image tags does not reverse the schema change or restore a pre-upgrade database.

For SQLite-to-PostgreSQL transfers, upgrade the SQLite source to the matching version first. New transfer attempts prune earlier `sqlite-before-postgres-*.db` snapshots before checking free space. Keep a separate coherent config/media backup; do not rely on that snapshot directory for history.

Use `2026.11.2` for SQLite or `2026.11.2-postgres` for PostgreSQL; moving tags are `latest` and `latest-postgres`. See the [release notes](https://github.com/TheBadFella/Pinchflat-NGX/releases/tag/2026.11.2).

## Upgrading to 2026.11.1

This patch fixes channel indexing with combined cutoffs and the SQLite-to-PostgreSQL onboarding route, plus source and Browse controls. It adds no database schema migrations beyond 2026.11.0. See the [release notes](https://github.com/TheBadFella/Pinchflat-NGX/releases/tag/2026.11.1), [cutoff guide](Retention-and-protection#upcoming-channel-indexing-stops-with-combined-cutoffs) and [migration guide](SQLite-to-PostgreSQL-migration).

Use `2026.11.1` for SQLite or `2026.11.1-postgres` for PostgreSQL; the corresponding moving tags are `latest` and `latest-postgres`. If upgrading from a release before 2026.11.0, the migration and backup guidance below still applies.

## Upgrading to 2026.11.0

Back up coherent database, configuration and media state before upgrading, including `.pinchflat-originals` when present. This release adds schema migrations; returning to 2026.10.20 requires restoring that pre-upgrade state, not swapping the image against the upgraded database. Allow startup migrations to finish; PostgreSQL may hold a media-table lock while widening recorded file sizes.

Watch windows remain disabled by default and do not enroll existing downloads. Saved originals and staged replacements require extra disk space. Review [profile retention inheritance](Retention-and-protection#inherit-or-override-retention) before changing defaults or moving a source to another profile. Upload fresh cookies if an older run already removed them; isolation cannot restore a lost session.

Version numbers now use **year.month.patch**, starting with **2026.11.0**. The final component counts patches rather than the publication day. SQLite uses `2026.11.0` / `latest`; PostgreSQL uses `2026.11.0-postgres` / `latest-postgres`. See [release notes](https://github.com/TheBadFella/Pinchflat-NGX/releases/tag/2026.11.0).

## Stable and development images

Stable SQLite images use `latest` or a version tag such as `2026.11.2`; PostgreSQL uses `latest-postgres` or `2026.11.2-postgres`. Existing `ghcr.io/thebadfella/pinchyt` aliases remain supported.

Development images publish through a separate workflow without moving stable tags. Development builds show a **Dev** indicator with commit information; Diagnostics also shows the build SHA. A development image is not a published stable release. Use the exact tag supplied for a test, preserve a coherent backup, and check its build identity before reporting results.

These pages describe published releases. A guide's version notice does not promise that every intermediate development build contains the same behavior.

PostgreSQL deployments must keep the server major version aligned with the image. Current Pinchflat-ngx PostgreSQL images
expect PostgreSQL 18. Rolling back the app image does not downgrade the PostgreSQL data directory.

## Roll back

Changing the image tag does not reverse database migrations. If an upgrade migrated the database, restore both the
previous image and the config backup created immediately before the upgrade.

1. Stop Pinchflat-ngx with `docker compose down`.
2. Restore the previous config directory as described in [Backups and restore](Backups-and-Restore).
3. Set the previous image tag in `compose.yaml`.
4. Run `docker compose up -d`, then check container health and logs.

Downloaded media normally does not need to be rolled back, but its paths must remain consistent with the restored
database.

## Moving from upstream Pinchflat

For an existing upstream installation, follow [Migrating from Pinchflat](Migrating-from-Pinchflat). An optional [config backup and rollback guide](Backing-up-config-before-migration) is available separately.

2026.11.3 also includes [fast-indexing cookie recovery](Download-settings#fast-indexing-cookie-recovery-upcoming), [legacy channel-type repair](Migrating-from-Pinchflat#channel-sources-marked-as-playlists-upcoming), [ordered codec preferences](Download-settings#upcoming-ordered-codec-preferences), and [settings navigation](Download-settings#upcoming-settings-navigation). These changes are not in **2026.11.2**. The channel repair runs as a startup data migration; changing the image tag back does not restore the previous type. Keep the pre-upgrade backup for a full restore.
