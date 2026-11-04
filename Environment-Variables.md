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

## Retention schedule

Available in **2026.10.19**. These variables schedule existing cleanup rules; they do not change which media is protected or eligible for deletion.

| Variable             | Default     | Notes                                                                            |
| -------------------- | ----------- | -------------------------------------------------------------------------------- |
| `RETENTION_CRON`     | `0 1 * * *` | Five-field cron expression; default is daily at 01:00 in the retention timezone. |
| `RETENTION_TIMEZONE` | `Etc/UTC`   | IANA timezone for retention scheduling, independent of `TZ` / `TIMEZONE`.        |

Recreate the container after changing these values. Invalid or empty values prevent startup. Other scheduled jobs retain their own schedules. For an example and the distinction between publication cutoff, download age and protection, see [retention and protection](Retention-and-protection).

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
