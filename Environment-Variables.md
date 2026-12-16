# Environment variables

The released Pinchflat-ngx container reads these settings when it starts. This reference applies to **2026.11.0**. Recreate the application container after changing its environment.

## yt-dlp plugin installs

Available in **2026.11.0**. Added by [PR #179](https://github.com/TheBadFella/Pinchflat-NGX/pull/179).

These variables affect URL installs and updates. Uploads and manually placed packages are unaffected.

| Variable                          | Default | Notes                                                                                                                                                                                                                                                                  |
| --------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `YT_DLP_PLUGIN_URL_ALLOWLIST`     | Unset   | Comma-separated extra exact hostnames, without schemes or paths. Built-in hosts are `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`, `raw.githubusercontent.com` and `codeload.github.com`. Redirect hosts must also be allowed. |
| `YT_DLP_PLUGIN_URL_ALLOW_PRIVATE` | `false` | `true`, `1`, `yes` or `on` allows an explicitly configured host to resolve to a private or LAN address. Other values keep private, loopback and link-local targets blocked.                                                                                            |

Recreate the application container after changing these values. URLs must use HTTP or HTTPS without embedded credentials. Each redirect is checked, with at most five redirects and a 25 MB response limit. See [yt-dlp plugins](yt-dlp-plugins) for installation, configuration and recovery.

## Common settings

| Variable                | Default                      | Notes                                                                                                                                               |
| ----------------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TZ`                    | `UTC`                        | IANA timezone used for interface/log display. `TIMEZONE` takes precedence when set. Does not set the retention cron timezone.                       |
| `LOG_LEVEL`             | `debug`                      | Elixir logger level. Use `info` when debug output is too noisy.                                                                                     |
| `UMASK`                 | `022`                        | File-creation mask applied by the startup script.                                                                                                   |
| `BASIC_AUTH_USERNAME`   | Unset                        | Pair with `BASIC_AUTH_PASSWORD` for management API clients and non-OIDC browser login. OIDC browser sessions do not authorize management API calls. |
| `BASIC_AUTH_PASSWORD`   | Unset                        | Password paired with `BASIC_AUTH_USERNAME`; configure both for API access on OIDC deployments too.                                                  |
| `EXPOSE_FEED_ENDPOINTS` | Disabled                     | Any non-empty value exposes podcast feed endpoints.                                                                                                 |
| `ENABLE_IPV6`           | Disabled                     | Any non-empty value enables the IPv6 listener.                                                                                                      |
| `ENABLE_PROMETHEUS`     | Disabled                     | Any non-empty value enables Prometheus metrics.                                                                                                     |
| `PORT`                  | `8945` in the container      | HTTP port inside the published image. Change the host-side port mapping instead when possible.                                                      |
| `BASE_ROUTE_PATH`       | `/`                          | Base path for route generation. A reverse proxy must strip the prefix.                                                                              |
| `JOURNAL_MODE`          | `wal`                        | SQLite journal mode. Read the network-storage warning below. Ignored by the PostgreSQL image.                                                       |
| `DATABASE_POOL_SIZE`    | `10`                         | Database connection-pool size.                                                                                                                      |
| `SECRET_KEY_BASE`       | Built-in self-hosted default | Set a long random value for an internet-facing deployment and keep it stable.                                                                       |

See [management API access](API-access) for authentication behavior and a read-only request example.

<a id="session-signing-key-upcoming"></a>

## Session signing key

Available in 2026.11.3 ([PR #255](https://github.com/TheBadFella/Pinchflat-NGX/pull/255)). Not included in **2026.11.2**.

In the self-hosted Docker image, `SECRET_KEY_BASE` becomes optional. A non-empty value still takes precedence. When it is unset or empty, the application generates a random key and saves it as `.secret_key_base` under `CONFIG_PATH` (default: `/config/.secret_key_base`). The file is readable and writable only by its owner (`0600`) and is reused on later starts. Other production run contexts still require `SECRET_KEY_BASE`.

Keep the config mount persistent and include this hidden file in config backups. Treat it as a secret. Losing or changing the key invalidates existing browser sessions; it does not delete the library or media. An existing explicit key keeps its current sessions. The upgrade invalidates browser sessions signed with the former built-in key; OIDC users need to sign in again once.

If the application cannot store the generated key, startup stops with the path and a recovery message. Make the config directory writable by the container's application user, or provide a stable random `SECRET_KEY_BASE`. Do not repeatedly generate a new value on each restart. See [upgrade guidance](Upgrading-and-Rollback#session-key-upgrade-upcoming).

## Retention schedule

Available in **2026.10.19**. These variables schedule existing cleanup rules; they do not change which media is protected or eligible for deletion.

| Variable             | Default     | Notes                                                                            |
| -------------------- | ----------- | -------------------------------------------------------------------------------- |
| `RETENTION_CRON`     | `0 1 * * *` | Five-field cron expression; default is daily at 01:00 in the retention timezone. |
| `RETENTION_TIMEZONE` | `Etc/UTC`   | IANA timezone for retention scheduling, independent of `TZ` / `TIMEZONE`.        |

Recreate the container after changing these values. Invalid or empty values prevent startup. For an example and the distinction between publication cutoff, download age and protection, see [retention and protection](Retention-and-protection).

<a id="maintenance-schedules-upcoming"></a>

## Maintenance schedules

These overrides are available in **2026.12.0** ([PR #479](https://github.com/TheBadFella/Pinchflat-NGX/pull/479)). On **2026.11.3**, these jobs use the fixed schedules shown in the default column.

| Variable | Default (UTC) | Job |
| --- | --- | --- |
| `QUALITY_UPGRADE_CRON` | `0 2 * * *` | Automatic quality checks, daily at 02:00. |
| `DISCOVERY_CRON` | `0 3 * * *` | Discovery refresh, daily at 03:00. Enable Discovery in Settings first. |
| `DB_COMPACTION_CRON` | `0 3 1 * *` | SQLite database compaction at 03:00 on the first day of each month. |

Use five-field cron expressions and recreate the application container after editing its environment. These schedules use UTC. `RETENTION_TIMEZONE` applies only to retention. Invalid or empty values for applicable jobs prevent startup.

If you turn the container off at night, set a schedule within its usual uptime. For example, `QUALITY_UPGRADE_CRON: '0 15 * * *'` runs automatic quality checks at 15:00 UTC daily. Oban skips occurrences while the container is stopped.

## Proxy, cookies and iframe controls

Available in **2026.10.19**. Keep WebSocket forwarding configured on the proxy for LiveView.

| Variable                 | Default | Notes                                                                                                                                                                                                                      |
| ------------------------ | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TRUSTED_PROXY_IPS`      | Unset   | Comma-separated exact IPv4/IPv6 peer addresses, not CIDRs or hostnames. Only listed peers can use `X-Forwarded-Proto` to change the request's effective scheme.                                                            |
| `SECURE_SESSION_COOKIE`  | `false` | `true` forces the Secure session-cookie attribute. Use an HTTPS browser-facing deployment. Only `true` / `false` are accepted.                                                                                             |
| `ALLOW_IFRAME_EMBED`     | `true`  | Set `false` to restrict framing to the same origin. Only `true` / `false` are accepted.                                                                                                                                    |
| `IFRAME_ALLOWED_ORIGINS` | Empty   | Comma-separated HTTP(S) origins, including non-default ports where used. No credentials, paths, queries or fragments. When embedding is enabled and this list is populated, framing is limited to self plus these origins. |

When `TRUSTED_PROXY_IPS` is unset, legacy generated URL scheme behavior is retained, but forwarded headers do not establish session-security trust. An explicitly empty value trusts no proxy peers. Use the proxy's address as seen by the application, which may differ from its public address. Invalid addresses/origins prevent startup.

`ALLOW_IFRAME_EMBED=false` takes precedence over the origin allowlist. An empty allowlist with embedding enabled adds no new frame-ancestor restriction. These controls do not authenticate users or grant API access. See [OIDC](OIDC-Single-Sign-On#reverse-proxies) for callback configuration.

## Database adapter

The published images bake the adapter in. Use `ghcr.io/thebadfella/pinchflat-ngx:latest` (SQLite) or
`ghcr.io/thebadfella/pinchflat-ngx:latest-postgres` (PostgreSQL). Do not point the SQLite image at PostgreSQL.

| Variable           | Default                                          | Notes                                                                                              |
| ------------------ | ------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| `DATABASE_ADAPTER` | `sqlite` on `latest`; `postgres` on `*-postgres` | Built into the image.                                                                              |
| `DATABASE_URL`     | Unset                                            | Required on the PostgreSQL image. Ecto URL, for example `ecto://user:pass@postgres/pinchflat-ngx`. |

See [Installation](Installation) for a PostgreSQL 18 Compose example.

## Optional download helpers

| Variable                | Default                  | Notes                                                                                                                                                                                            |
| ----------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `POT_PROVIDER_URL`      | Unset                    | Internal `http(s)` URL of a bgutil-compatible PO-token provider, without credentials or query parameters. Blank or unset disables the provider.                                                  |
| `DOWNLOAD_STAGING_PATH` | Unset                    | Absolute container path used to finish downloads before transfer to `MEDIA_PATH`. When unset, initial downloads write directly; replacements use `.pinchflat-replacements` under the media root. |
| `SPONSORBLOCK_REFRESH_INTERVAL_DAYS` | `0` (upcoming) | Days between automatic checks for eligible local SponsorBlock chapters. Set to `1`–`365` to enable or `0` to disable. See [Schedule chapter refreshes](Source-settings#schedule-chapter-refreshes-upcoming). |
| `WAYBACK_FALLBACK_ENABLED` | `false` (upcoming) | Set to `true` to try the Internet Archive for eligible, previously indexed YouTube videos explicitly reported removed. See [Internet Archive recovery](Download-recovery#recover-a-removed-youtube-video-from-the-internet-archive-upcoming). |
| `POSTGRES_BACKUP_PATH`  | `/config/extras/backups` | Directory for in-app PostgreSQL dumps. Only used by the PostgreSQL image. Keep it on a persistent volume.                                                                                        |

`DOWNLOAD_STAGING_PATH` must differ from the media root. Each download gets its own staging directory. The database is
updated only after the complete artifact set reaches the media library.

Replacement downloads require space for both the existing and new files. See [download recovery and replacement safety](Download-recovery#replace-a-downloaded-file-safely).

## Advanced settings

| Variable            | Default | Notes                                                                                                    |
| ------------------- | ------- | -------------------------------------------------------------------------------------------------------- |
| `DNS_CLUSTER_QUERY` | Unset   | DNS query used for distributed Erlang clustering. A normal single-container deployment does not need it. |

## Container paths

These defaults match the published image and normally should not be changed.

| Variable        | Default                                           |
| --------------- | ------------------------------------------------- |
| `CONFIG_PATH`   | `/config`                                         |
| `MEDIA_PATH`    | `/downloads`                                      |
| `DATABASE_PATH` | `/config/db/pinchflat.db` (SQLite image)          |
| `LOG_PATH`      | `/config/logs/pinchflat.log`                      |
| `METADATA_PATH` | `/config/metadata`                                |
| `EXTRAS_PATH`   | `/config/extras`                                  |
| `TMPFILE_PATH`  | System temporary directory under `pinchflat/data` |
| `TZ_DATA_PATH`  | `/config/extras/elixir_tz_data`                   |

## Container identity

**Available in 2026.11.3, merged in [PR #212](https://github.com/TheBadFella/Pinchflat-NGX/pull/212), commit [36c299d](https://github.com/TheBadFella/Pinchflat-NGX/commit/36c299d8c174adc28436170c9d372c08af0700e2). Not included in stable 2026.11.2.**


| Variable | Default | Behaviour |
| --- | --- | --- |
| `PUID` | unset | Numeric user ID to prepare for and run as. Must be set together with `PGID`. |
| `PGID` | unset | Numeric group ID to prepare for and run as. Must be set together with `PUID`. |
| `FIX_PERMISSIONS` | `0` | Accepts `0` or `1`. With `1`, recursively repair ownership of application state after a root start. |
| `UMASK` | `022` | Applied after the identity is selected. |

`PUID` and `PGID` are the only supported names. `GID`, `GUID` and `TUID` are not
aliases. Both values must be nonzero decimal integers no greater than 2147483647. The
identity does not need an entry in `/etc/passwd`.

The pair behaves as follows:

| Starting identity | `PUID`/`PGID` | Result |
| --- | --- | --- |
| Root | neither set | Existing root startup is unchanged. |
| Root | both set | Prepare permitted directories, then permanently drop to `PUID:PGID` before runtime setup, migrations and the application. |
| Non-root | neither set | Direct Docker `user:` startup is unchanged. |
| Non-root | both set and matching | Direct path. Privileged ownership preparation is unavailable. |
| Non-root | both set and different | Startup fails before writes. Docker `user:`/`--user` conflicts with the requested pair. |
| Any | only one, empty, zero, negative, nonnumeric or above 2147483647 | Startup fails before writes. |

When combined with Docker's `user:`/`--user`, the actual starting UID and GID must match
the pair. Remove `user:` or set it to the same IDs.

`FIX_PERMISSIONS=1` is valid only when the container starts as root with both `PUID` and
`PGID` set. It repairs ownership of `CONFIG_PATH` and the configured `TZ_DATA_PATH`
recursively. It never recurses into `MEDIA_PATH` or any download tree, and it does not
change file contents or permission modes. Dangerous roots, config/media overlaps,
symlinked paths and nested mounts are rejected before the first change. Stop other
writers and back up the data first; repair can fail on read-only, NFS root-squash, SMB or
ACL-controlled mounts.

Without `FIX_PERMISSIONS`, startup creates missing top-level directories and changes only
their ownership. Existing descendants stay as they are, so existing root-owned files may
still need an explicit repair. See [Installation](Installation#file-permissions) for the
full directory list and Compose examples.

## Running as a numeric user

Docker's native `user: 'UID:GID'` (or `docker run --user UID:GID`) runs the container as
that numeric identity. The default is still root (`0:0`). The UID does not need an entry
in `/etc/passwd`.

A `PUID`/`PGID` privilege drop ends at the same effective identity as `user:` would. Both
paths then use the same runtime preparation below.

Startup prepares `/tmp/pinchflat-runtime-<uid>/` for every identity and sets:

| Variable | Behaviour |
| --- | --- |
| `PATH` | Prepends the private `bin/`, which holds a writable copy of `yt-dlp`. |
| `HOME` | Keeps an existing writable directory other than `/`. Otherwise uses the private `home/`. |
| `TMPDIR` | Uses the private `tmp/` when unset or `/tmp`. An explicit value must be a real directory owned by the running UID and writable, or startup fails. |

The private directories are mode `0700` and owned by the running UID. Startup rejects
symlinks, foreign ownership and group/world permissions. It does not repair them and does
not fall back to root. With `PUID`/`PGID`, this tree is created after the privilege drop,
so the selected user owns it.

`TMPFILE_PATH` defaults to `<TMPDIR>/pinchflat/data`. Set it explicitly to keep
application temporary data somewhere else. `MEDIA_PATH`, `CONFIG_PATH`,
`METADATA_PATH`, `EXTRAS_PATH`, `LOG_PATH`, `TZ_DATA_PATH`, `DATABASE_PATH`,
`DOWNLOAD_STAGING_PATH` and `POSTGRES_BACKUP_PATH` remain the supported path overrides;
startup checks the parent directory each one needs.

`UMASK` defaults to `022` and is applied by the startup script after the permission
check. See [Installation](Installation#file-permissions) for host directory preparation
and Compose examples.

### yt-dlp runtime and updates

Images include QuickJS-NG `0.18.0` at `/usr/local/bin/qjs`. The application passes
`--no-js-runtimes --js-runtimes quickjs:/usr/local/bin/qjs` after user and plugin config
locations. Deno is not installed.

The private `bin/yt-dlp` is seeded from the image only when absent. `docker compose
restart` keeps an updated copy; recreating the container reseeds it and the boot update
policy re-applies the configured version. A candidate update is validated against the
QuickJS runtime before it replaces the working executable. A failed update leaves the old
binary in place.

## Worker concurrency

Worker limits can be changed in Settings. Environment variables override those saved values while they remain set.

| Variable                                    | Default        | Queue                                 |
| ------------------------------------------- | -------------- | ------------------------------------- |
| `YT_DLP_WORKER_CONCURRENCY`                 | `5`            | Fallback for all three yt-dlp limits. |
| `YT_DLP_DOWNLOAD_WORKER_CONCURRENCY`        | Fallback value | Media downloads.                      |
| `YT_DLP_INDEX_WORKER_CONCURRENCY`           | Fallback value | Source indexing.                      |
| `YT_DLP_REMOTE_METADATA_WORKER_CONCURRENCY` | Fallback value | Remote metadata work.                 |

Leave these unset to manage concurrency in the interface. Lower download concurrency if YouTube rate-limits the server.

## OIDC

See [OIDC single sign-on](OIDC-Single-Sign-On) for provider setup and all OIDC settings.

## Network-storage warning

SQLite WAL mode is unreliable on many network file systems. Prefer local storage for `/config`. If a network share is
unavoidable, back up the database before considering `JOURNAL_MODE=delete`. Changing journal modes on an existing
database carries a risk of corruption or data loss.
