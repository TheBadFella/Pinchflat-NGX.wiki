# Indexing controls and health

<a id="upcoming-fixes-not-released"></a>

## Fixes

Merged in [PR #159](https://github.com/TheBadFella/Pinchflat-NGX/pull/159)
([commit b6bc6f9](https://github.com/TheBadFella/Pinchflat-NGX/commit/b6bc6f9e3d143c6c545c7f61decf5cd7dc1569e5)), included in **2026.11.0**.
The change makes a full index fail when any channel tab has a
real error, even if another tab succeeds. A channel simply lacking a Videos, Shorts or Streams
tab is still supported when at least one tab succeeds. An incomplete run does not advance the
source's last full-index timestamp or schedule its next recurring full scan; Oban retries the
failed job. Media already discovered by the streaming indexer can remain saved or queued for
download. Retrying reuses existing media records.

In releases through `2026.10.20`, a successful tab can mask another tab's failure. A recent
full-index timestamp or `indexing_completed` log entry therefore does not prove that every tab
succeeded. Check warnings containing `Indexing failed for` as well.

The change also removes time-based recovery of live jobs, as described in [Diagnostics](Diagnostics#upcoming-fixes-not-released).
It does not reduce request sleeps, change worker limits or change cookie behavior. Longer request
sleeps can make full indexing take hours. **At Capacity** means all worker slots are occupied;
the attempt counter records executions, not progress through a channel.

## Current indexing controls

**Available in 2026.12.0, [PR #453](https://github.com/TheBadFella/Pinchflat-NGX/pull/453):** Open **Activity > Active Tasks** during a full index. The **Indexing Source** row shows what the worker is doing, such as reading videos or saving entries. When results arrive, it shows how many entries it has read for the current collection or channel tab. A count can include entries the index skips, so it may be higher than the number of new items saved. There is no percentage because the provider may not report a total. The count uses the results of the index you already started and adds no requests to the provider.

Fast Indexing disables the full-scan frequency picker because the backend uses a
30-day full-refresh interval while checking recent uploads every ten minutes.
Disabling Fast Indexing restores an editable full-scan frequency. Saving does not
resume intentionally paused queues. Single-video sources have no recurring indexing.

The System Health view distinguishes full scans from fast checks. Fast-check
success uses retained completed indexing jobs linked to the source; successful
checks with no new videos still count. Full scans use their successful timestamp
and completed full-index jobs. Download or metadata jobs do not prove indexing.

- Healthy: success is within the configured check interval plus grace.
- Overdue: observed success is older than that interval plus half an interval of
  grace, with a minimum grace of ten minutes.
- Failed check: a retryable/discarded indexing attempt is newer than the observed success.
- Unknown: retained success or queue status is unavailable. Pruning old history
  can produce this state; it does not mean migration damaged the library.
- Active or scheduled/pending: indexing is executing or queued; this is not a
  claim of completed success. An overdue success is still overdue when merely queued.
- Paused/held: the relevant indexing queue is intentionally paused or migration
  review is pending. Disabled and manual sources are classified separately.

The summary and review list share one classification. The list shows up to ten
overdue, failed or unknown sources and separates fast-check cadence from full
refresh cadence. Opening or refreshing health does not change sources, queues,
settings or files, and does not contact YouTube. A Force Full Scan is an explicit
existing action, not an automatic response to a warning.

Media-profile presets update native checkbox states and emit normal input/change
events. Disabled custom selectors reject selection even when their menu was open
before the controlling setting changed.

<a id="fast-checks-that-find-videos-but-do-not-add-them-upcoming"></a>

## Fast checks that find videos but do not add them

**Available in 2026.11.3, not included in 2026.11.2:** [PR #217](https://github.com/TheBadFella/Pinchflat-NGX/pull/217) adds an authenticated metadata retry to Fast Indexing. See [fast indexing cookie recovery](Download-settings#fast-indexing-cookie-recovery-upcoming) for settings, verification and the stable-version workaround. A successful fast-check job can still contain individual metadata failures; check whether the video was added and its download completed.

<a id="activity-periodic-and-completed-jobs-upcoming"></a>

## Activity: periodic and recently completed jobs

**Upcoming on `dev` ([PR #494](https://github.com/TheBadFella/Pinchflat-NGX/pull/494), commit [`fb90d3cc`](https://github.com/TheBadFella/Pinchflat-NGX/commit/fb90d3cc), [#476](https://github.com/TheBadFella/Pinchflat-NGX/issues/476)). Not yet in a stable release.**

Open **Activity > Job Queue** to see two additional sections:

- **Periodic Jobs** (global Activity view only): lists enabled `Oban.Plugins.Cron` entries from runtime config with each worker, cron schedule (plus timezone when non-UTC), and computed next run time. `@reboot` schedules display as **On startup**. This section sits below **Recently Failed Jobs** so retryable and failed work remains near the top on phone and desktop screens.
- **Recently Completed Jobs**: lists `oban_jobs` completed in the last 24 hours (up to 20 rows), including periodic jobs without a `tasks` record, with worker name, subject, source, attempts, completion time, duration, and `meta["outcome"]` when a worker sets one.
