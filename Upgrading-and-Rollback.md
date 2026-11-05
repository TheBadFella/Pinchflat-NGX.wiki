# Upgrading and rollback

Back up the config directory before changing image versions. It contains the database and application state needed for a
restore.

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

## Upgrading to 2026.11.1

This patch fixes channel indexing with combined cutoffs and the SQLite-to-PostgreSQL onboarding route, plus source and Browse controls. It adds no database schema migrations beyond 2026.11.0. See the [release notes](https://github.com/TheBadFella/Pinchflat-NGX/releases/tag/2026.11.1), [cutoff guide](Retention-and-protection#upcoming-channel-indexing-stops-with-combined-cutoffs) and [migration guide](SQLite-to-PostgreSQL-migration).

Use `2026.11.1` for SQLite or `2026.11.1-postgres` for PostgreSQL; the corresponding moving tags are `latest` and `latest-postgres`. If upgrading from a release before 2026.11.0, the migration and backup guidance below still applies.

## Upgrading to 2026.11.0

Back up coherent database, configuration and media state before upgrading, including `.pinchflat-originals` when present. This release adds schema migrations; returning to 2026.10.20 requires restoring that pre-upgrade state, not swapping the image against the upgraded database. Allow startup migrations to finish; PostgreSQL may hold a media-table lock while widening recorded file sizes.

Watch windows remain disabled by default and do not enroll existing downloads. Saved originals and staged replacements require extra disk space. Review [profile retention inheritance](Retention-and-protection#inherit-or-override-retention) before changing defaults or moving a source to another profile. Upload fresh cookies if an older run already removed them; isolation cannot restore a lost session.

Version numbers now use **year.month.patch**, starting with **2026.11.0**. The final component counts patches rather than the publication day. SQLite uses `2026.11.0` / `latest`; PostgreSQL uses `2026.11.0-postgres` / `latest-postgres`. See [release notes](https://github.com/TheBadFella/Pinchflat-NGX/releases/tag/2026.11.0).

## Stable and development images

Stable SQLite images use `latest` or a version tag such as `2026.11.1`; PostgreSQL uses `latest-postgres` or `2026.11.1-postgres`. Existing `ghcr.io/thebadfella/pinchyt` aliases remain supported.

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
