# Recover failed downloads and replace existing media

Applies to **2026.11.2**. This release adds separate bulk retries for transient and permanent failures. Existing failure guidance, filter-skip handling and preservation of playable media during replacement downloads remain available.

## Find the actual failure

1. Open the source's failed media or **Home > Failed**.
2. Read the plain-language explanation and suggested action. Follow its Settings or Diagnostics link when provided.
3. Expand **Technical details** for the original error if the explanation is insufficient.

<a id="collapsed-failure-upcoming"></a>

**Available in 2026.11.3 ([#321](https://github.com/TheBadFella/Pinchflat-NGX/pull/321)):** in Home and a source's Videos table, the explanation starts collapsed behind a red button that names the reason, for example **This video is unavailable to the app**. Select it to show the suggested action, Settings or Diagnostics links, the retry status and **Technical details**; select it again to hide them.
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

## Retry failed downloads in bulk

**Available in 2026.11.2:** Open **Home > Failed** to retry across all sources, or open a source's **Failed** media tab to limit the action to that source.

- **Retry Transient Failed** queues another attempt for transient failures. It does not force permanently blocked downloads.
- **Force Retry Permanent** asks for confirmation, then queues forced attempts for permanently failed, download-prevented items. Correct cookies, filters, access or storage problems first; forcing a retry cannot make unavailable media accessible.

These bulk actions apply to all matching failures in that scope, including rows hidden by search, filters or pagination. Each control appears only when its failure type is present. Check the feedback and resulting queue state; successful queueing is not proof of a completed download.

If the job exhausted its attempts, inspect **Settings > Diagnostics > Failed Jobs > Discarded** and use **Reset All Discarded Jobs** when appropriate. That action covers discarded jobs across worker types, not only downloads. See [queue controls](Diagnostics#queue-controls).

<a id="queue-outcomes-upcoming"></a>

<a id="queued-already-queued-and-failed-counts-upcoming"></a>

### Queued, already queued and failed counts

**Available in 2026.11.3, merged in [PR #267](https://github.com/TheBadFella/Pinchflat-NGX/pull/267) (commit [`39e6304`](https://github.com/TheBadFella/Pinchflat-NGX/commit/39e630471fb746127eebd86f52644f7bf6887bd8)). Not included in stable 2026.11.2.**

Download actions report what actually happened, for example *3 queued, 1 already queued, 0 failed.* Manual actions such as **Download Pending** replace waiting jobs, so *already queued* there usually means the download is already running. Neither needs a second attempt. After indexing, the log line `pending_download_enqueue` records the same three counts for the automatic download pass, so `enqueued` means new jobs only.

**Download Pending** on a source with **Download Media** turned off now says *Downloads are disabled for this source. No jobs were queued.* instead of reporting nothing. The source page only offers the action when downloads are on, so you mostly see this message through the [API](API-access#check-outcomes-not-only-request-submission). Turn on **Download Media** in the source's settings to download its pending items.

<a id="post-live-processing-upcoming"></a>

<a id="streams-processing-after-broadcast-post_live-upcoming"></a>

### Streams processing after broadcast (`post_live`)

**Available in 2026.11.3 ([PR #306](https://github.com/TheBadFella/Pinchflat-NGX/pull/306), issue #283). Not included in stable 2026.11.2.**

When a YouTube live broadcast concludes, YouTube processes the recording before the standard video stream is available for download (`live_status: "post_live"`).

- **Automatic recheck:** Pinchflat-ngx keeps the media item in its pending state and rechecks every 30 minutes without counting against the job's retry attempts or marking the item as failed.
- **Queue status:** The job queue shows the active waiting status: `Stream ended; YouTube is still processing the recording. Next check at YYYY-MM-DD HH:MM UTC`.
- **72-hour give-up limit:** If YouTube has still not completed processing 72 hours after publication (or job creation if the upload date is unknown), the worker transitions the item to a transient failure with the message `This stream ended but YouTube was still processing the recording after 72 hours. Retry the download later.`
- Once YouTube completes processing, a subsequent scheduled check or manual retry downloads the recording normally.


<a id="recover-a-removed-youtube-video-from-the-internet-archive-upcoming"></a>

## Recover a removed YouTube video from the Internet Archive

Available in 2026.12.0 ([PR #456](https://github.com/TheBadFella/Pinchflat-NGX/pull/456), commit [`459cb219`](https://github.com/TheBadFella/Pinchflat-NGX/commit/459cb219b141e988e240dfe7d6a26907e6ca3efc)).

Pinchflat-ngx can try the Internet Archive when YouTube explicitly reports that an indexed video has been removed. Turn on [`WAYBACK_FALLBACK_ENABLED`](Environment-Variables#optional-download-helpers), restart the container and retry the item's download. The video needs a saved publication date and no previous completed download. This applies to video profiles without a Media Watch window.

The archive request uses the video ID without YouTube cookies, provider plugins or custom yt-dlp configurations. A recovered file uses the indexed title, publication date and library output template. For example, if the indexed publication date is **26 July 2015** and the output template uses the upload year, a video recovered on **10 December 2026** still goes under the 2015 folder. The resulting format depends on the archived copy. Captions and SponsorBlock data are outside this recovery path.

The destination must be free. If YouTube is temporarily unavailable or asks you to sign in, use the usual [download troubleshooting](#fix-the-cause-then-retry). If the archive is rate-limited, wait and retry later. A missing capture leaves the original YouTube removal result.

## PostgreSQL progress errors above 2 GiB

**2026.11.2** widens the task table's downloaded bytes, total bytes and download speed to PostgreSQL `bigint`. Earlier versions through **2026.11.1** can stop a new large download with `Postgrex expected an integer in -2147483648..2147483647`, even when the media-size column is already 64-bit. See [issue #201](https://github.com/TheBadFella/Pinchflat-NGX/issues/201).

Back up, upgrade and allow the automatic startup migration to finish, then retry affected work as needed. A retryable job can run automatically; a discarded job needs an explicit retry. Existing media files do not need deletion to correct the schema. See [upgrading and rollback](Upgrading-and-Rollback#upgrading-to-2026112).

## Replace a downloaded file safely

Forced replacements and automatic quality upgrades stage the new artifact while keeping the existing media file available. The old copy is replaced only after the new artifact is completed and transferred into place. Pausing or stopping a source also cancels its replacement downloads.

**Available in 2026.12.0 ([PR #464](https://github.com/TheBadFella/Pinchflat-NGX/pull/464)).** If the replacement lands at a new path and another acquisition still uses the old path, the old file stays available to that acquisition. This also protects sidecars that another record still references.

**Available in 2026.12.0 ([PR #465](https://github.com/TheBadFella/Pinchflat-NGX/pull/465)).** A new download of a YouTube video already recorded by another source uses a temporary directory, even when optional staging is off. A staged download stops if another library record uses one of its destination paths. To download a separate copy, change **Output path template override** on the source and retry. Both records keep their existing paths when a replacement stops.

With `DOWNLOAD_STAGING_PATH` set, the configured staging directory is used. Without it, replacement downloads use `.pinchflat-replacements` under the media root. Initial downloads retain their normal direct-to-library behavior when staging is unset.

Allow enough space for the old and new copies at the same time. A failed or interrupted replacement preserves the old copy; correct the failure before retrying. Startup cleanup removes eligible inactive staging attempts using the existing one-day threshold and active-item protection. Do not delete staging directories belonging to active jobs.

See [Environment variables](Environment-Variables#optional-download-helpers) for staging configuration and [retention](Retention-and-protection) for quality-upgrade eligibility. Staging does not replace a backup or prevent later automatic cleanup.

<a id="upgrade-resolution-upcoming"></a>

### Upgrade Resolution vs. Redownload Existing

**Available in 2026.12.0, [PR #368](https://github.com/TheBadFella/Pinchflat-NGX/pull/368) for [issue #348](https://github.com/TheBadFella/Pinchflat-NGX/issues/348).**

Each new download records its downloaded resolution and codecs (**Downloaded as**) and the highest resolution and video codecs YouTube offered at download time (**YouTube offered**) on the media item page.

When you raise a media profile's preferred resolution or when YouTube finishes processing higher resolutions after a video was downloaded:

- **Upgrade Resolution** (in a source's **Actions** menu and bulk source actions): Checks only downloaded items below the profile's preferred height, rechecks current yt-dlp formats, and re-downloads an item only when YouTube now offers a higher resolution within the profile's target. For example, on 28 November 2026, if a video downloaded at `1080p` under a `4K (2160p)` profile and YouTube now offers `1440p`, **Upgrade Resolution** queues a quality upgrade for that video while skipping videos already at the best offered resolution. Older downloads without recorded format fields use their stored `.info.json` if present. Codec preference order is not part of the upgrade decision yet.
- **Redownload Existing**: Re-downloads every downloaded item for the source regardless of whether a higher resolution is available.

<a id="upgrade-video-quality-upcoming"></a>

### Upgrade Video Quality

**Available in 2026.12.0, [codec-aware quality upgrades](https://github.com/TheBadFella/Pinchflat-NGX/pull/380).**

**Upgrade Video Quality** replaces **Upgrade Resolution** in the source's **Actions** menu and in bulk source actions. It asks yt-dlp what it would download with the source's options. It queues a replacement when the selected resolution is higher and within the profile's target. At the same resolution, it can queue a replacement when a selected codec ranks higher and neither configured video nor audio codec preference gets worse. Audio-only profiles are skipped.

For example, if your video codec order is VP9, AVC, AV1 and a downloaded AV1 video has AVC available at the same resolution, a quality check can pick AVC even when VP9 is unavailable. **Downloaded as** and **YouTube offered** appear on the source's **Videos** tab and the individual video page.

**Upcoming on `dev` ([PR #493](https://github.com/TheBadFella/Pinchflat-NGX/pull/493), commit [`ce981270`](https://github.com/TheBadFella/Pinchflat-NGX/commit/ce981270e2f0cf803099a00fa10de9d9e16843ec), not yet in a stable release):**

- When you run **Upgrade Video Quality** or **Redownload Existing** on a watched video whose only blocker is a missing, stale (older than 6 hours 10 minutes), or previously failed Media Watch check, Pinchflat runs one fresh check first. If the video is unchanged, the replacement continues. If the check fails or the watch is held, expired, or changed, the existing file stays untouched and the error is recorded on the item instead of silently skipping.
- Older downloads (before 2026.12.0) that lack saved resolution or codec fields in both the database and stored `.info.json` are probed once with `ffprobe` during quality checks. The discovered values are saved to the database so later checks do not need to re-probe the file.
- Files above the profile's target resolution are still kept as-is.

<a id="automatic-quality-check-upcoming"></a>

### Automatic quality check

**Available in 2026.12.0, [PR #415](https://github.com/TheBadFella/Pinchflat-NGX/pull/415), [PR #427](https://github.com/TheBadFella/Pinchflat-NGX/pull/427) and [issue #413](https://github.com/TheBadFella/Pinchflat-NGX/issues/413).**

In a media profile under **Retention and Redownload**, **Check for a better version after (minutes)** lets Pinchflat-ngx check a freshly downloaded video once after a waiting period and replace it only if a better version is now available.

- **Delay range:** Blank or `0` turns the check off. Valid values are `1` to `2880` minutes (up to 48 hours). Values from `30` to `60` minutes cover most videos; long 4K or 8K uploads can take YouTube several hours to finish processing.
- **Schedule:** Every 10 minutes (`*/10 * * * *`), Pinchflat-ngx queues up to 50 due videos, oldest download first.
- **What gets replaced:** Like **Upgrade Video Quality**, the check asks yt-dlp whether a higher resolution within the profile's **Preferred Resolution**, or a preferred codec at the same resolution without making the other codec preference worse, would now be selected. Unlike **Redownload Delay (days)**, it leaves the file alone when no better version exists. Audio-only profiles are skipped.
- **Limits:** Each video is checked once. Only videos downloaded within two days of publication (`uploaded_at`) are included. Videos downloaded before this option existed, already redownloaded items, and download-prevented items are excluded.

For example, if a video is published on 2026-12-06 at 14:00 UTC and downloads at 14:10 UTC at `1080p` under a `2160p` profile with **Check for a better version after (minutes)** set to `40`, it is checked at the first 10-minute run after 14:50 UTC and replaced if `2160p` is then available.

## Report an unresolved failure

Include the application/image version, yt-dlp version, the action you took, queue state and relevant technical error. Remove credentials, cookies, tokens and private paths. See [Diagnostics](Diagnostics#before-reporting-a-problem).

## Watched replacements and recovery

**Available in 2026.11.0:** [PR #173](https://github.com/TheBadFella/Pinchflat-NGX/pull/173) adds the watch-window behavior below. **2026.10.20** does not include it.

A watched replacement verifies and retains the first completed local artifact before replacing the active download. Holds, inconclusive/stale observations and unverified archives stop replacement. Startup and later mutation attempts reconcile durable replacement intents; uncertain files retain a recovery hold. Preserve saved-original manifests, pending staging and recovery files while correcting mounts, free space or permissions. Initial watched downloads can also use staging even when global staging is unset. See [Watch downloaded videos](Watch-downloaded-videos#backups-transfer-and-recovery) for disk use, recovery limits and explicit release.

<a id="interrupted-first-watched-download-upcoming"></a>

### Interrupted first watched download

**Available in 2026.11.3, [PR #214](https://github.com/TheBadFella/Pinchflat-NGX/pull/214), merged as [`6c240f8`](https://github.com/TheBadFella/Pinchflat-NGX/commit/6c240f84c6dbd85ad2d4a2e1c92e97f4349b798f); not included in stable 2026.11.2.** This addresses [issue #213](https://github.com/TheBadFella/Pinchflat-NGX/issues/213). In the stable release, a failed first transfer can leave `first_artifact_needs_recovery` on every retry, including **Force download**, even after storage is repaired.

With the development fix, restore write access and free space on the final media storage, then retry the job or choose **Force download** on the video page. Recovery verifies the saved media and sidecars, keeps matching files already transferred, and copies missing files into their original destinations without another provider download. Successful processing then saves the completed download and starts its watch window.

Keep the `first-artifact-<uuid>` recovery directory and its pending staging files in place. Missing or changed sidecars, edited destination files, symlinks, or a destination filesystem without hard-link support retain the hold. Recovery uses a temporary file and hard link to publish verified bytes without overwriting a file that appears during recovery. Force download does not bypass these checks. Preserve the files and report the error if recovery remains blocked; do not delete the journal to force a new download.

[All feature guides](Pinchflat-ngx-Features)

<a id="config-and-media-on-separate-filesystems-upcoming"></a>

### Config and media on separate filesystems

**Available in 2026.11.3 ([PR #221](https://github.com/TheBadFella/Pinchflat-NGX/pull/221), [PR #263](https://github.com/TheBadFella/Pinchflat-NGX/pull/263) and [PR #266](https://github.com/TheBadFella/Pinchflat-NGX/pull/266)). Stable 2026.11.2 predates these changes.** This addresses [issue #219](https://github.com/TheBadFella/Pinchflat-NGX/issues/219), where watched replacements failed when `/config` and `/downloads` are on different filesystems. Affected items could fail with `{"internal-thumbnail", :exdev}` or `:lost_lease`, stall at "Downloading", or end up with their active media missing. You do not need to move config onto the media volume.

With the development fix, a cross-device move copies the file, verifies and syncs the saved bytes, and only then removes the matching source. Recovery can restore the approved original and a later replacement can complete. The original archive is retained; failed replacement bytes remain in quarantine.

- Large replacements no longer hold the database write lock while files are verified, copied and thumbnails are fetched. Other work can continue during a long cross-device transfer, and the replacement keeps its claim while the transfer runs. The job progress shows **Verifying**, **Transferring** and **Finalizing** while it finishes.
- A watched replacement that already holds its database reservation can finish even if the lease timestamp passes. If the watch checks block the replacement, Pinchflat-ngx records the reason on the item and in the logs, then ends the job without another automatic download attempt. Resolve the reported hold before trying **Force download** again.
- Pinchflat-ngx checks the saved and incoming files before the swap and again just before approving it. If a file changes during that window, the replacement is rolled back and both the original and the edited copy are kept. Avoid editing watched files while a replacement is finalizing; these checks detect changes but cannot stop another program from writing to the files.
- If a watched item's active media file is missing and its saved original in `.pinchflat-originals/<watch-id>/` is intact, retrying the download or choosing **Force download** restores the file from that original without a new download from YouTube. Files that are already present, including your own edits, are left in place.
- A restore is verified before anything is published. If the restored copy is incomplete or damaged, it is not published; it is kept for inspection and the item is held. If there is no intact saved original, the item keeps its error and recovery hold.

Recovery keeps displaced files under `<media_directory>/.pinchflat-replacements/quarantine-<watch-id>-<operation-id>/` and `.pinchflat-previous-*` files. Pinchflat-ngx keeps these permanently, because their age alone does not show that they are safe to delete. On startup, interrupted jobs and pending replacement or restore journals are recovered before routine staging cleanup runs, and cleanup only removes unused temporary download folders. Once an item plays correctly and its replacement is complete, you can inspect and remove its quarantine directory yourself.

Allow free space on the media volume for the quarantine copy. A copy or sync failure, an edited source, a conflicting saved file, or missing hard-link support retains a recovery hold. Keep the database, config, media, `.pinchflat-originals`, pending staging and recovery files together while investigating. Do not clear a journal or delete a quarantine file to force a retry.

If an item stays blocked, open **Activity > Job Queue** and note its error and job state. Note the container mount points, filesystem types and whether `/config` and `/downloads` share a device, and list the files under `.pinchflat-originals/<watch-id>/` and `.pinchflat-replacements/`. Log lines starting with `watched replacement`, `watched restore` or `active media restoration` are the most useful; redact credentials, cookies and tokens before sharing them.

After upgrading a separate test copy with the same container paths, let startup finish its recovery checks, then retry the affected item or choose **Force download**. Confirm that the job completes, the active media plays, the error clears, and saved-original files remain available. Other watch holds still require their stated cause to be resolved; Force download does not bypass them.
