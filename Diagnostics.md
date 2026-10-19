# Diagnostics

Open **Settings > Diagnostics** to inspect the running Pinchflat-ngx instance.

## Before reporting a problem

1. Confirm that the container is healthy with `docker compose ps`.
2. Review recent output with `docker compose logs --tail 200 pinchflat-ngx`.
3. Open **Settings > Diagnostics** and run the relevant integrity checks.
4. Check the queue diagnostics for running, retryable, or discarded jobs.
5. Record the Pinchflat-ngx image tag and yt-dlp version.

Remove client secrets, cookies, tokens, local paths, and private media details before attaching logs to an issue.

## Queue controls

For item-level failure explanations, actual queue states, Retry Now/Force Retry and replacement safety, start with [download recovery](Download-recovery). For deletion after a cutoff or retention expiry, use [retention and protection](Retention-and-protection).

The queue diagnostics page can reset or cancel individual jobs and clear discarded queues. Read the job's error before
changing it: repeated authentication, rate-limit, or filesystem errors usually need their root cause fixed first.

Lower download concurrency in Settings if YouTube rate-limits the server. Rate-limit and similar bot-challenge
responses are treated as transient download failures, not as a permanent download block. If a
`YT_DLP_*_WORKER_CONCURRENCY` environment variable is set, it overrides the interface until removed.

On Home and source media tables, **Retry Now** retries a transient failure. **Force Retry** can attempt a permanent
failure. Failed history can be filtered by All, Transient, or Permanent.

## PO-token provider

**Settings > Diagnostics** includes a PO-token provider card. With `POT_PROVIDER_URL` unset, the provider is disabled
and yt-dlp arguments stay unchanged. When a URL is set, use **Test Provider** to hit the provider's bounded `/ping`
endpoint. The UI never displays tokens.

## Getting help

For connection tests and scan behavior on Plex, Jellyfin and Emby, see [media-server refresh](Media-server-refresh). For management API 401 responses, see [API access](API-access).

Use the repository's [bug report form](https://github.com/TheBadFella/pinchflat-ngx/issues/new?template=bug_report.md) for
Pinchflat-ngx-specific regressions. Use the [Upstream Pinchflat wiki](https://github.com/kieraneglin/pinchflat/wiki) for behavior
shared unchanged with upstream.
