# Manage sources in bulk

Available in **2026.10.19**. Use the Sources selection toolbar to pause/resume downloads, assign a media profile, or preview a download-cutoff change for several sources.

2026.11.3 reworks the Sources toolbar with search, Select All, bulk delete and more bulk actions. See [the Sources toolbar](#sources-toolbar-upcoming). Some later sections also describe how **2026.11.2** behaves.

<a id="sources-toolbar-upcoming"></a>

## Sources toolbar

**Available in 2026.11.3, merged in [PR #320](https://github.com/TheBadFella/Pinchflat-NGX/pull/320), commit [`97b6c29`](https://github.com/TheBadFella/Pinchflat-NGX/commit/97b6c295e2b88b257c25715aa4abaf0e16b9ce61), which lands [@Asinin3](https://github.com/Asinin3)'s Sources page overhaul from [PR #313](https://github.com/TheBadFella/Pinchflat-NGX/pull/313). Not included in stable 2026.11.2.**

### Search and select

- Type in **Search channels & playlists** (or **Search individual videos** on that tab) to filter by source name and YouTube channel or playlist name. The summary shows, for example, "Showing 4 of 120 channels & playlists for “music”". Searching clears the current selection. Use the `×` in the field to clear the search.
- Select sources individually or use the selection button to select all matching sources. With a selection, the button reads **Selected: N** or **Selected: All** and clears the selection when clicked.
- Bulk actions work on up to **500 sources** at a time. With more than 500 sources in the tab or search results, Select All selects only the current page and the banner asks you to search to narrow the list.
- A page selection clears when you change page or sort order. A Select All selection stays while you page through the results.

The toolbar disables bulk actions until you select something. See [the Sources and search follow-up](https://github.com/TheBadFella/Pinchflat-NGX/pull/350) for the updated controls.

### Click-twice confirmation

**Pause**, **Resume**, **Stop**, each **Media Profile** option and each **More actions** job ask for a second click instead of a dialog. The first click changes the button to, for example, **Pause 12?** or **Use 4K for 12?**. Click it again to run the action. A second click within 400 ms of the first, such as an accidental double-click, does not count. Changing the selection cancels a pending confirmation.

- **Pause** stops future downloads and cancels active download jobs for the selected sources. **Resume** turns downloads back on without changing monitoring. **Stop** also disables indexing. Existing files are kept.
- **Media Profile** changes which profile future downloads use. Existing files are not renamed, moved or transcoded.
- **Available in 2026.12.0, [PR #437](https://github.com/TheBadFella/Pinchflat-NGX/pull/437) ([issue #429](https://github.com/TheBadFella/Pinchflat-NGX/issues/429)):** **Cookie Behaviour** sets **Disabled**, **When Needed** or **All Operations** on every selected source, with the same click-twice confirmation (for example **Use When Needed for 12?**). Each source is saved with its normal checks, so a source whose YouTube player client needs or rejects cookies is skipped, and the notice says how many were skipped and why. It does not change Other Websites sources that use per-site cookies.

### More actions

The `⋮` **More actions** menu queues the same jobs as a source's page for every selected source: **Download Pending**, **Redownload Existing**, **Force Index**, **Refresh Metadata** and **Sync Files on Disk**, plus controls to enable or disable automatic downloads. Use **Index Frequency** to change the indexing schedule for the selection. Download Pending and Redownload Existing skip sources with Download Media off, and the result message says how many were skipped. **Reconcile Files** works on one selected source at a time.

**Available in 2026.12.0:** The [Index Frequency menu](Source-settings#full-index-frequency-upcoming) can change the full index interval while Fast Indexing is on. [Upgrade Video Quality](Download-recovery#upgrade-video-quality-upcoming) checks for a closer match to the profile's resolution and codec settings before replacing downloaded videos.

**Available in 2026.12.0, [PR #425](https://github.com/TheBadFella/Pinchflat-NGX/pull/425):** Applying a File Reconciliation plan pauses background jobs and waits for running ones to finish. If they are still running after 30 minutes, it stops before moving any files, resumes the queues and leaves the plan ready, with a note naming the jobs it waited for. Apply again when they are done. If the scan or apply itself fails, the plan shows the error and the queues resume; you no longer need to restart the container.

### Download cutoff

1. Choose **Download Cutoff**, then select **Fixed date**, **Rolling window (last N days)** or **No cutoff**. Pick a date or enter the number of days for a rolling window.
2. Choose **Apply Cutoff**.

The cutoff applies straight away when no downloaded media would be affected. If downloaded media published before the new date would become eligible for cutoff cleanup, the [cutoff confirmation page](#preview-a-download-cutoff-change) shows the counts first, and you choose **Confirm cutoff change** or **Cancel**. If the eligible download count changes before you save, review the updated count and confirm again. For a cutoff of October 17, 2026, videos published before October 17 can become eligible for cleanup; videos published on October 17 stay within it. Applying a cutoff changes dates only; scheduled cleanup acts later. See [retention and protection](Retention-and-protection).

### Delete sources

**Delete** opens a dialog that names the source, or lists up to five selected sources and how many more. Choose **Delete Sources** to keep the downloaded files, **Delete Sources + Files** to delete them as well, or **Cancel** to leave everything as it is. Indexing and downloads stop for deleted sources, and deletion can't be undone. A selection that includes a source protected by watch history is refused as a whole, and nothing is deleted. The row trash icon opens the same dialog for one source.

**Available in 2026.12.0, [PR #425](https://github.com/TheBadFella/Pinchflat-NGX/pull/425):** Once deletion starts for a source, opening or editing its page redirects to **Sources** with an info notice instead of allowing another delete action (API requests return 404). If deletion fails three times, the source returns to the list so you can delete it again.

**Available in 2026.12.0, [PR #461](https://github.com/TheBadFella/Pinchflat-NGX/pull/461).** **Delete Sources + Files** keeps a media or artwork path while another record still references that exact path. For example, deleting an individual-video source keeps an MP4 if a channel source points to the same path. Files with no remaining reference are eligible for deletion when you delete their last source.

**Available in 2026.12.0 ([PR #462](https://github.com/TheBadFella/Pinchflat-NGX/pull/462)).** **Delete Files**, **Delete and Ignore**, and automatic retention clear the selected item's file references. A media or sidecar path stays on disk while another record references that exact path. For example, when retention expires an individual download and a playlist still points to the same MP4, it remains playable from the playlist. A later cleanup can delete the file when the last reference is removed.

<a id="individual-source-actions-upcoming"></a>

## Individual source actions

**Available in 2026.11.3, merged in [PR #211](https://github.com/TheBadFella/Pinchflat-NGX/pull/211) and [PR #236](https://github.com/TheBadFella/Pinchflat-NGX/pull/236), and reworked in [PR #320](https://github.com/TheBadFella/Pinchflat-NGX/pull/320). Not included in stable 2026.11.2.**

Each source in **Sources** has a **More actions** menu (`⋮`). Use it to toggle automatic downloads, manage current downloads, run applicable source jobs or delete the source. Start, Pause and Stop are grouped under **Downloads**. Safe actions run on the first click. Copy the RSS link from the source page.

Starting enables monitoring and downloads. Pausing cancels active and queued downloads and pauses further downloads. Stopping also disables monitoring. Download controls you can't use in the current state are disabled. Deletion uses the dialog described above and respects deletion protection.

On **Channels & Playlists**, change **Index Frequency** or **Download cutoff** directly from a row or poster. If a cutoff makes downloaded items eligible for removal, the cutoff menu displays a count and asks you to confirm. A count that changes before the save requires a fresh confirmation. See [retention and protection](Retention-and-protection) for what scheduled cleanup removes. These controls are included in [the Sources and search follow-up](https://github.com/TheBadFella/Pinchflat-NGX/pull/350).

## Select the intended sources

1. Open **Sources** and choose the required sort and page.
2. Check individual sources. Once a selection exists, the selection controls and action toolbar appear.
3. Use **Select page** to include all sources on the current page, or clear the selection to start again.
4. Check the selected count before submitting any action.

Selection works in the table, phone cards and poster grid. **It covers the current page, not every source in the library.** Paging or sorting clears it. Changing layout retains the selection for the visible page.

## Pause or resume downloads

In the selection panel's **Downloads** row, select **Pause** or **Resume**. Screen readers announce them as **Pause selected downloads** and **Resume selected downloads**. Review and accept the confirmation.

- Pause disables future media downloads and cancels active download jobs, including replacement downloads and quality upgrades. Existing media files are retained.
- Resume enables downloads for the selected sources. Existing monitoring choices remain unchanged; a disabled source is not silently re-enabled for monitoring.
- Other sources' jobs and files are untouched by the selection action.

Pausing downloads does not turn off [scheduled cutoff/retention cleanup](Retention-and-protection). Use per-video protection when you need to keep an item regardless of those rules.

## Assign a media profile

1. Choose the target **Media profile** in the selected-source toolbar.
2. Choose **Assign profile** and confirm.
3. Open a selected source to verify its profile.

Existing files remain in place. Future downloads use the selected profile. This action does not rename, move or transcode existing media, and it preserves source monitoring/pause choices.

## Preview a download-cutoff change

1. Enter the **Download cutoff** with the calendar, a preset or an ISO date such as `2026-10-17`. Leave it blank to remove the cutoff.
2. Choose **Preview cutoff**.
3. Review the exact sources, their current dates, the proposed date, downloaded items published before it, and counts eligible for removal or protected from culling.
4. Choose **Confirm cutoff change**, or **Cancel** to leave the dates unchanged.

In the 2026.11.3 toolbar, this review page appears only when downloaded media would become eligible for cleanup. See [Download cutoff](#download-cutoff).

For a proposed cutoff of October 17, 2026, videos published before October 17 can become eligible for cutoff cleanup. Videos published on October 17 remain within the cutoff. See [retention and protection](Retention-and-protection) before confirming a change that affects downloads you want to keep.

Confirmation updates dates only: it does not immediately delete files, start downloads, change indexing cutoffs or alter monitoring/pause choices. Normal indexing and cleanup subsequently use the new dates. Moving the cutoff earlier or clearing it can allow older indexed media to download.

## Stale selections and failed confirmation

The cutoff preview expires after **15 minutes** and is tied to the selected sources and proposed date. If sources were changed or deleted, or a cutoff conflicts with an indexing cutoff, return to Sources and create a fresh preview. Preview counts are a snapshot, not a guarantee of what will exist when cleanup next runs.

Bulk actions reject invalid/stale selections. Source updates in each action are transactional: do not work around a rejected operation by assuming only part of the selection changed. Refresh and review the reported error first.

[All feature guides](Pinchflat-ngx-Features)
