# Diagnostics

Open **Settings > Diagnostics** to inspect the running Pinchflat-ngx instance.

<a id="upcoming-fixes-not-released"></a>

## Fixes

Merged in [PR #159](https://github.com/TheBadFella/Pinchflat-NGX/pull/159)
([commit b6bc6f9](https://github.com/TheBadFella/Pinchflat-NGX/commit/b6bc6f9e3d143c6c545c7f61decf5cd7dc1569e5)), included in **2026.11.0**.
The change repairs the **Retryable** and **Discarded** tabs under
**Failed Jobs**. In releases through `2026.10.20`, clicking **Discarded** may leave the Retryable
content visible. On **2026.10.20**, use **Home > Job Queue** to inspect discarded jobs and
open **Error Details**. The tab fix does not reset, retry or delete jobs.

The same change removes the periodic 30-minute job recovery rule. Long-running indexing and
download jobs can exceed that interval without failing; the old rule could requeue them while
they were still running. Interrupted jobs are still recovered before the job runner starts on
application restart. This does not retry previously discarded jobs automatically. Read their
errors before using the existing reset/retry controls.

## Before reporting a problem

1. Confirm that the container is healthy with `docker compose ps`.
2. Review recent output with `docker compose logs --tail 200 pinchflat-ngx`.
3. Open **Settings > Diagnostics** and run the relevant integrity checks.
4. Check the queue diagnostics for running, retryable, or discarded jobs.
5. Record the Pinchflat-ngx image tag and yt-dlp version.

Remove client secrets, cookies, tokens, local paths, and private media details before attaching logs to an issue.

## Queue controls

For item-level failure explanations, actual queue states, Retry Now/Force Retry and replacement safety, start with [download recovery](Download-recovery). For deletion after a cutoff or retention expiry, use [retention and protection](Retention-and-protection).

Read the job's error before changing it: repeated authentication, rate-limit or filesystem errors usually need their root cause fixed first.

**Available in 2026.11.2:** Under **Failed Jobs**, **Reset All Retryable Jobs** makes retryable work available immediately while preserving attempt counts and error history. **Reset All Discarded Jobs** gives jobs that exhausted their attempts another chance. These are separate actions with confirmations and apply to all jobs in the chosen state, across worker types, including jobs beyond the displayed rows. Neither action resets currently executing jobs.

Individual reset/requeue controls remain available. **Requeue** stops the current job and submits a fresh copy behind waiting work; use it carefully for a genuinely hung or blocking job. Deleting a discarded job removes its queue record; it does not repair the underlying failure. Startup recovery handles jobs interrupted by shutdown.

Lower download concurrency in Settings if YouTube rate-limits the server. Rate-limit and similar bot-challenge
responses are treated as transient download failures, not as a permanent download block. If a
`YT_DLP_*_WORKER_CONCURRENCY` environment variable is set, it overrides the interface until removed.

On Home and source media tables, **Retry Now** retries a transient failure. **Force Retry** can attempt a permanent
failure. Failed history can be filtered by All, Transient, or Permanent. In **2026.11.2**, separate **Retry Transient Failed** and **Force Retry Permanent** bulk controls cover all sources on Home or the current source on its failed-media tab. See [bulk retry scope and limits](Download-recovery#retry-failed-downloads-in-bulk).

## PO-token provider

**Settings > Diagnostics** includes a PO-token provider card. With `POT_PROVIDER_URL` unset, the provider is disabled
and yt-dlp arguments stay unchanged. When a URL is set, use **Test Provider** to hit the provider's bounded `/ping`
endpoint. The UI never displays tokens.

## yt-dlp plugin failures

Available in **2026.11.0**. Added by [PR #179](https://github.com/TheBadFella/Pinchflat-NGX/pull/179).

yt-dlp can skip a plugin that fails to import and continue. Commands through the app's yt-dlp runner scan their output and log import failures at error level with a `[yt-dlp plugins]` prefix, naming the module and available Python error.

If an Apprise server is configured in Settings, one notification is sent per distinct reported failure within an hour. Concurrent reports share the cooldown. Failed notification attempts remain retryable on a later report; application restarts reset the cooldown.

Missing Python dependencies are not installed by archive upload. For an incompatible plugin, remove it and retry the affected work. See [yt-dlp plugins](yt-dlp-plugins#limits-and-recovery). These alerts report detected import errors, not every possible plugin malfunction.

## Getting help

For connection tests and scan behavior on Plex, Jellyfin and Emby, see [media-server refresh](Media-server-refresh). For management API 401 responses, see [API access](API-access).

Use the repository's [bug report form](https://github.com/TheBadFella/pinchflat-ngx/issues/new?template=bug_report.md) for
Pinchflat-ngx-specific regressions. Use the [Upstream Pinchflat wiki](https://github.com/kieraneglin/pinchflat/wiki) for behavior
shared unchanged with upstream.
