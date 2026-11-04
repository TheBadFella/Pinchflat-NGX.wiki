# Recover failed downloads and replace existing media

Applies to **2026.11.0**. Failure guidance and preservation of existing playable media during replacement downloads remain available; this release also stops automatic retries for confirmed filter skips.

## Find the actual failure

1. Open the source's failed media or **Home > Failed**.
2. Read the plain-language explanation and suggested action. Follow its Settings or Diagnostics link when provided.
3. Expand **Technical details** for the original error if the explanation is insufficient.
4. Check whether the item is queued, running, scheduled for another attempt, or has no queued job.

An unknown queue state means the app has not received enough job information to identify the state. It does not establish that the job is absent. Refresh or inspect [Diagnostics](Diagnostics) before submitting another retry.

## Fix the cause, then retry

| Situation                                             | What to check before retrying                                                                                                    |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Authentication, age restriction or members-only media | Cookie file, source Cookie Behaviour and availability policies in [download settings](Download-settings).                        |
| Rate limit or bot challenge                           | Wait, reduce Download Workers, and check extractor/PO-token configuration where applicable.                                      |
| Storage, permissions or transfer failure              | Free space and write access on both staging and final media storage; container paths and mounts.                                 |
| Paused/disabled source or prevented item              | The source's monitoring/download choices and the item's prevention reason. A retry does not silently change all policy settings. |
| Removed/private/unavailable video                     | Confirm availability at the provider; retrying cannot restore a deleted video or grant access.                                   |

In **2026.11.0**, a confirmed yt-dlp filter rejection is recorded as a permanent failure instead of being retried automatically. Review the filter and the video's publication date or other matching fields, change the relevant setting, then use **Force Retry** if you want another attempt. An unexplained empty output or missing file is a different failure; this change does not establish that every such error is a filter rejection.

Use **Retry Now** for a transient failure. **Force Retry** can attempt a permanent failure after you review its confirmation. Failed views can filter All, Transient or Permanent failures. A retry replaces work transactionally; an enqueue failure preserves the previous task and is reported rather than counted as success.

Check the resulting queue state and, after completion, the media detail page and file playback. A queued response means work was accepted, not that the file is already downloaded. If a video's publication date falls before its source cutoff, review the dated warning and [protect it](Retention-and-protection#protect-a-video) before downloading when you want to keep it.

For an age-restricted download that transferred its media file but failed while fetching its internal thumbnail, see [thumbnail recovery and the 2026.10.20 workaround](Download-settings#upcoming-authenticated-thumbnail-recovery). The fixes ship in **2026.11.0**. Upgrade, then retry the affected item.

## Replace a downloaded file safely

Forced replacements and automatic quality upgrades stage the new artifact while keeping the existing media file available. The old copy is replaced only after the new artifact is completed and transferred into place. Pausing or stopping a source also cancels its replacement downloads.

With `DOWNLOAD_STAGING_PATH` set, the configured staging directory is used. Without it, replacement downloads use `.pinchflat-replacements` under the media root. Initial downloads retain their normal direct-to-library behavior when staging is unset.

Allow enough space for the old and new copies at the same time. A failed or interrupted replacement preserves the old copy; correct the failure before retrying. Startup cleanup removes eligible inactive staging attempts using the existing one-day threshold and active-item protection. Do not delete staging directories belonging to active jobs.

See [Environment variables](Environment-Variables#optional-download-helpers) for staging configuration and [retention](Retention-and-protection) for quality-upgrade eligibility. Staging does not replace a backup or prevent later automatic cleanup.

## Report an unresolved failure

Include the application/image version, yt-dlp version, the action you took, queue state and relevant technical error. Remove credentials, cookies, tokens and private paths. See [Diagnostics](Diagnostics#before-reporting-a-problem).

## Watched replacements and recovery

**Available in 2026.11.0:** [PR #173](https://github.com/TheBadFella/Pinchflat-NGX/pull/173) adds the watch-window behavior below. **2026.10.20** does not include it.

A watched replacement verifies and retains the first completed local artifact before replacing the active download. Holds, inconclusive/stale observations and unverified archives stop replacement. Startup and later mutation attempts reconcile durable replacement intents; uncertain files retain a recovery hold. Preserve saved-original manifests, pending staging and recovery files while correcting mounts, free space or permissions. Initial watched downloads can also use staging even when global staging is unset. See [Watch downloaded videos](Watch-downloaded-videos#backups-transfer-and-recovery) for disk use, recovery limits and explicit release.

[All feature guides](Pinchflat-ngx-Features)
