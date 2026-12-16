# Retention, cutoffs and deletion protection

Applies to **2026.11.0**. The clearer warnings and configurable retention schedule first shipped in **2026.10.19**; profile inheritance is included in **2026.11.0**. Per-video deletion protection already existed.

Use this guide when a downloaded video disappears earlier than expected, or when you want to keep a particular video regardless of automatic cleanup.

## Understand the two cleanup rules

Open a source and choose **Edit** to review **Download Cutoff Date** and **Retention Period (days)**. In 2026.11.2, switch to Advanced editing mode if a setting is hidden; 2026.11.3 and later show every setting, with retention in the closed **Retention and watch window** group whose header shows the effective retention. See [Find settings in long forms](Download-settings#upcoming-settings-navigation).

| Rule                 | Compared fields                                                | When automatic cleanup can remove files                                                                             |
| -------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Download cutoff      | Video publication date and source Download Cutoff (date or rolling days) | The publication date is earlier than the configured fixed date or dynamic rolling cutoff (`today - N days`). Videos published on the cutoff day are included. |
| Age-based retention  | Video download time, effective retention days and current time | The download time plus the configured number of days has passed. Deletion happens when scheduled cleanup next runs. |
| Keep newest count    | Video publication date, ID, and source `keep_newest_count`     | The video is ranked beyond the newest N downloaded or pending-eligible videos for that source (ordered by `uploaded_at DESC NULLS LAST, id DESC`). Unprotected files beyond N are deleted during scheduled retention cleanup. |
| Per-video protection | Prevent Automatic Deletion                                     | When enabled, automatic cleanup rules skip that video. Manual deletion is still allowed.                            |

**Available in 2026.12.0 ([PR #366](https://github.com/TheBadFella/Pinchflat-NGX/pull/366)):** Each source and media-file deletion is recorded in the **Deletions** tab on Home Media History with its cause (user deletion, retention period ended, download cutoff, keep-newest count, or media profile deleted). See [Home](Home#deletions-history-upcoming).

The download cutoff affects both automatic download eligibility and cleanup of existing downloads. A manual download does not automatically protect a video from later cleanup. In **2026.11.0**, blank source retention inherits **Default retention period (days)** from its media profile. A positive source value overrides the profile; source `0` explicitly disables age-based expiry. If neither source nor profile supplies a positive value, there is no age-based expiry. Cutoff cleanup still applies. Changing a profile default or reassigning a source can make existing downloads eligible for deletion at the next cleanup run. Pausing downloads does not disable these cleanup rules.

**Rolling download cutoffs (2026.11.3, [PR #307](https://github.com/TheBadFella/Pinchflat-NGX/pull/307)):** Sources can specify a rolling cutoff in days instead of a static date. Because a rolling window advances daily, downloaded videos whose publication dates age out of the moving window become eligible for deletion during scheduled retention cleanup, exactly like files older than a fixed cutoff date. Unprotected files are deleted; videos protected with **Prevent Automatic Deletion** or active watch protection are preserved.

**Keep newest N videos (2026.11.3, [PR #308](https://github.com/TheBadFella/Pinchflat-NGX/pull/308)):** Sources can specify a maximum number of newest videos to keep (`keep_newest_count`). During scheduled cleanup, Pinchflat-ngx ranks downloaded and pending-eligible videos by publication date and deletes unprotected downloads outside the newest N. See [Keep newest N videos per source](#keep-newest-n-videos-per-source-upcoming) below.

**Indexing Cutoff Date** is a different field: it limits which publication dates are indexed. When both cutoffs are set, the indexing cutoff must be on or before the download cutoff. Moving the download cutoff earlier cannot recover videos that were never indexed; review indexing settings as well.

**Available in 2026.12.0, [PR #423](https://github.com/TheBadFella/Pinchflat-NGX/pull/423):** On YouTube channels, Fast Indexing (both RSS and YouTube API lookups) also skips videos whose publication date is before **Indexing Cutoff Date**, rather than indexing pre-cutoff uploads when **Download Cutoff Date** is unset. Entries missing a publication date in the feed or API response are still checked and skipped if yt-dlp reports an upload date before the cutoff. Playlists and sources without an indexing cutoff keep their existing behavior. Videos Fast Indexing already added before this change could still download; [PR #440](https://github.com/TheBadFella/Pinchflat-NGX/pull/440) stops that too.

**Available in 2026.12.0, [PR #440](https://github.com/TheBadFella/Pinchflat-NGX/pull/440):** On YouTube channels, **Indexing Cutoff Date** also stops automatic downloads of videos published before it, including videos already in the list from an older build or added before you set the date. Before this change, such a video downloaded again after you deleted its file without choosing to prevent re-download. Example: with **Indexing Cutoff Date** set to **7 December 2026**, a video published on **4 December 2026** is not downloaded automatically and shows under **Excluded** with the reason **Indexing cutoff**; a video published on 7 December downloads normally. Unlike **Download Cutoff Date**, the indexing cutoff never deletes files you already have. Use **Force Download** on an excluded video to download it anyway. Playlists ignore **Indexing Cutoff Date**.

<a id="upcoming-channel-indexing-stops-with-combined-cutoffs"></a>

### Channel indexing stops with combined cutoffs

The fix in [PR #193](https://github.com/TheBadFella/Pinchflat-NGX/pull/193), addressing [issue #192](https://github.com/TheBadFella/Pinchflat-NGX/issues/192), is included in **2026.11.1**. It is **not included in 2026.11.0**. In that release, setting a download cutoff or an effective retention scan date can cause the date filter to skip older uploads before the indexing cutoff can stop the crawl. The result is an unnecessarily long scan.

With the fix, a YouTube channel tab with an **Indexing Cutoff Date** stops at the first upload rejected by either its indexing cutoff or its download/retention scan date. For example, with an indexing cutoff of **October 1, 2026** and a download cutoff of **November 1, 2026**, the scan stops at the first video whose publication date falls before **November 1**. Videos published on November 1 remain eligible. Entries without an upload date do not trigger this stop.

<a id="upcoming-channel-indexing-stops-at-download-cutoff"></a>

**Available in 2026.11.3 (merged in [PR #272](https://github.com/TheBadFella/Pinchflat-NGX/pull/272)):** the stop no longer needs an **Indexing Cutoff Date**. A YouTube channel tab with only a **Download Cutoff Date** or a retention period also stops at the first video whose publication date falls before that scan date. For example, with a download cutoff of **November 1, 2026** and no indexing cutoff, the scan stops at the first video published before November 1 instead of reading the rest of the channel. In 2026.11.2 and earlier, such a source checks every video on the channel and skips the older ones, which can keep a large channel indexing for hours with no new items ([issue #264](https://github.com/TheBadFella/Pinchflat-NGX/issues/264)). The same videos are indexed either way.

The retention scan date compares **publication dates** with today's date minus the effective source/profile retention days and a three-day buffer. This scan optimization is separate from automatic age-based deletion, which compares **download time** with retention days. Source `0` disables the retention scan bound as well as age-based expiry.

The fix applies to first, scheduled and forced slow indexes of YouTube channel tabs. Playlists and non-YouTube sources keep their existing behavior because their listings may not be ordered by publication date. It does not delete files or change saved cutoff values. Once a version containing the fix is installed, the next slow index uses it; forcing an index also uses it.

## Inherit or override retention

Set **Default retention period (days)** on the media profile, then review the source's effective-value preview. Blank inherits the profile, `0` disables age-based expiry, and a positive number overrides the profile. For example, a video downloaded on **November 1, 2026** with inherited **30 days** reaches its age-based expiry on **December 1, 2026**. A source override of **7 days** instead reaches expiry on **November 8, 2026**. Source `0` disables those age-based dates, while publication-date cutoff cleanup and deletion protection remain separate.

## Worked example

Suppose a video was published on **October 15, 2026**, downloaded manually on **October 18, 2026**, and its source has:

- Download Cutoff Date: **October 17, 2026**.
- Retention Period: **10 days**.

The publication date of October 15 falls before the configured cutoff of October 17. Cutoff cleanup can therefore remove the files at the next scheduled run, even though the download time plus ten days has not passed. A video published on October 17 would not meet this cutoff-deletion condition, but could later expire through age-based retention.

## Protect a video

1. Open the video's detail page.
2. For an unprotected video published before its source cutoff, choose **Protect this video**. Otherwise, use **Actions > Edit**.
3. Enable **Prevent Automatic Deletion** and save.
4. Return to the detail page and confirm that protection is shown.

Protection applies to both cutoff and retention cleanup. It does not restore deleted files, create a backup, or prevent manual deletion. If files were already removed, save protection first, then download the video again. Download/retry confirmations also show cutoff guidance where it applies.

## Configure the cleanup schedule

Add the schedule to your existing application service in Compose:

```yaml
environment:
  RETENTION_CRON: '0 */4 * * *'
  RETENTION_TIMEZONE: Europe/Berlin
```

This example runs cleanup every four hours in Berlin time. Recreate the application container after changing its environment. The defaults are daily at **01:00 UTC**. `TZ` / `TIMEZONE` do not change this schedule. Invalid or empty retention schedule values prevent startup; inspect container logs if startup fails.

See [Environment variables](Environment-Variables#retention-schedule) for the reference. On **2026.11.3**, quality upgrades, Discovery and SQLite compaction have fixed schedules. The [upcoming maintenance schedule overrides](Environment-Variables#maintenance-schedules-upcoming) let you set those jobs to run while your container is up.

Automatic quality upgrades skip media already eligible for retention cleanup, including media that expires while its upgrade waits in the queue. Protected media remains eligible for upgrades; forced downloads retain their override.

A permitted successful replacement updates the recorded download time, which is used for subsequent age-based retention. It does not change the publication date used by cutoff cleanup.

## Change many source cutoffs

Use [bulk source management](Bulk-source-management#preview-a-download-cutoff-change) to preview affected downloads before confirming. Confirmation changes the source dates; scheduled cleanup acts later. Clearing a cutoff does not restore files already deleted.

For unexpected deletion, record the publication date, download time, source cutoff, retention days, protection state and cleanup log. Those values distinguish the two rules. See [download recovery](Download-recovery) and [backups and restore](Backups-and-Restore).

<a id="keep-newest-n-videos-per-source-upcoming"></a>

## Keep newest N videos per source

**Available in 2026.11.3, [PR #308](https://github.com/TheBadFella/Pinchflat-NGX/pull/308). Not included in stable 2026.11.2.**

When `keep_newest_count` is set on a source, Pinchflat-ngx maintains a window of the newest N downloaded or pending-eligible videos for that source, ordered by publication date (`uploaded_at DESC NULLS LAST, id DESC`). During scheduled cleanup, any downloaded video that falls beyond rank N is deleted unless protected.

### Detailed ranking and protection rules

1. **Counted items:** Both completed downloads and pending-eligible items occupy slots within N. Items with **Prevent Automatic Deletion** enabled never consume a slot.
2. **Watch-protected items:** Videos undergoing active watch monitoring occupy a slot within the newest N items, but are never deleted while watch protection remains active.
3. **Active downloads:** A video with a queued, scheduled, retrying or running download job is not deleted.
4. **Raising the limit:** Unlike age-based expiry, removing a file beyond N does not block the video from downloading again. If you raise N later, older videos inside the new limit become eligible to download automatically.

### Dated example

Consider a channel source with `keep_newest_count: 3` and five episodes:
- **Episode 5** (Published Nov 24): Downloaded. Rank 1 of 3: **kept**.
- **Episode 4** (Published Nov 20): Downloaded, active watch window. Rank 2 of 3: **kept**.
- **Episode 3** (Published Nov 15): Pending download. Rank 3 of 3: **stays eligible to download**.
- **Episode 2** (Published Nov 10): Downloaded, unprotected. Rank 4, outside the limit: **deleted at the next cleanup**.
- **Episode 1** (Published Nov 01): Downloaded, **Prevent Automatic Deletion** enabled. Not counted: **kept**.

In this scenario, exactly 3 non-exempt items are tracked within the limit (Episodes 5, 4, and 3). Episode 2 is deleted during scheduled cleanup because it exceeds the limit and has no protection. Episode 1 remains intact on disk regardless of N.

## Watch protection and saved originals

**Available in 2026.11.0:** [PR #173](https://github.com/TheBadFella/Pinchflat-NGX/pull/173) adds the watch-window behavior below. **2026.10.20** does not include it.

An open watch window or an incident hold protects active media from automatic cutoff and age-based cleanup. Expiry stops checks without deleting a saved original or clearing an incident hold. Without a hold, the current file can follow normal cleanup rules after expiry. Manual **Prevent Automatic Deletion** remains independent. Deleting a watched media/source/profile record requires explicitly ending watch protection first; that confirmation permanently deletes any saved original and its archived sidecars, while retaining the current file. Download anything you want to keep before confirming. See [Watch downloaded videos](Watch-downloaded-videos).

[All feature guides](Pinchflat-ngx-Features)
