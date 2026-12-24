# Configure sources

Applies to **2026.12.0** unless a version is specified. Open a source and choose **Edit** to change its profile, metadata, availability and download choices. In 2026.11.2, use Advanced editing mode for additional fields; 2026.11.3 and later show every setting, see [Find settings in long forms](Download-settings#upcoming-settings-navigation).

For choosing new sources, see [Browse and URL intake](Browse-and-URL-intake) and [subscription import](Import-subscriptions). For date and deletion behavior, use [retention and protection](Retention-and-protection).

- Add one YouTube video as a source.
- Index playlists before choosing which items to download.
- Start, pause, stop, and delete sources from their management views.
- Route each source to a selected folder with template-aware paths.
- Create channel, playlist, and individual-video sources through the same source workflow.
- Choose Automatic, Channel, Playlist, or Video when creating a source. Automatic keeps existing URL detection. An explicit type is checked against the URL instead of being silently converted.
- Lock a source name or description so automated metadata refresh cannot overwrite it.
- Set a custom source poster from a local JPEG, PNG, or WebP upload or a public HTTP(S) URL.
- Configure source-specific media profiles, cookie behavior, YouTube player client, and download controls.
- Choose whether a source downloads public/unlisted media and members-only media. Private media is always blocked.
- Keep manually selected playlist items separate from automatically monitored media.

## Source type

On **Sources > New Source**, set **Source Type** before the URL:

- **Automatic** inspects the URL the same way earlier Pinchflat-ngx releases did.
- **Channel**, **Playlist**, and **Video** require a URL that resolves to that type. A mismatch is rejected.
- **Available in 2026.12.0, [PR #377](https://github.com/TheBadFella/Pinchflat-NGX/pull/377):** If you paste a video link that includes a playlist, **Automatic** and **Playlist** follow the playlist. Choose **Video** to save only the video. For 2026.11.3, copy the playlist's own `youtube.com/playlist?list=…` URL.
- Video sources are indexed once and Fast Indexing is disabled automatically. **Available in 2026.11.3 ([PR #329](https://github.com/TheBadFella/Pinchflat-NGX/pull/329), [issue #327](https://github.com/TheBadFella/Pinchflat-NGX/issues/327)):** the **Indexing** section (index frequency, **Use Fast Indexing**, and **Indexing Cutoff Date**) is hidden on **New Source** and **Edit Source** when **Source Type** is **Video** (and for existing individual-video sources). **Also upcoming on `dev` ([PR #338](https://github.com/TheBadFella/Pinchflat-NGX/pull/338)):** **Download Cutoff**, **Minimum/Maximum Duration** and **Title filter** are hidden there too. A single video is downloaded whatever its publication date, length or title, so saving a Video source clears any of these values entered while it was set to Channel or Playlist. Upgrading also clears values already saved on Video sources, and the source page no longer lists them. Saving a source that had one of these values queues the video it was blocking. After the upgrade clears a saved value, use the source's **Download Pending** action to download that video.

The selected type is form state. The stored type is still the inspected collection type (channel, playlist, or video).

For Music and mobile hostname support in **2026.11.0**, see [Music and mobile source URLs](Browse-and-URL-intake#music-and-mobile-source-urls), including the workaround for 2026.10.20.

## Watch Later

**Available in 2026.11.0:** [PR #174](https://github.com/TheBadFella/Pinchflat-NGX/pull/174).

On **Sources > New Source**, choose **Automatic** or **Playlist** and enter `https://www.youtube.com/playlist?list=WL`. Upload fresh cookies from the YouTube account that owns the playlist and set **Cookie Behaviour** to **All Operations**. **When Needed** does not send cookies during the initial URL inspection.

An empty playlist can be added when YouTube returns its details. If inspection fails, the URL field explains what to check. If refreshing cookies does not help, add a video to Watch Later and retry; YouTube may refuse to return details for an empty playlist.

A new empty source has no video filename yet, so artwork and NFO placement that needs that path waits for a video. An existing source keeps its known series directory while empty.

## Metadata locks

On **Edit Source**, name and description refresh from fetched metadata unless you lock the field. A locked field can still be edited and saved on that form; the lock only blocks automated refreshes. Unlocking does not immediately restore the last fetched value.

<a id="upcoming-automatic-metadata-locks"></a>

**Available in 2026.11.3, merged in [PR #251](https://github.com/TheBadFella/Pinchflat-NGX/pull/251) (commit [`e3d6b2f`](https://github.com/TheBadFella/Pinchflat-NGX/commit/e3d6b2f09639e212a15141089ed099ef2bd7f225)). Not included in stable 2026.11.2.** The **Lock Source Name** and **Lock Description** toggles are replaced by automatic locking. Typing in either field locks it, so later metadata refreshes keep your version. A line under each field says *Follows the channel* or *Kept as you set it*. Select **Follow the channel again** to clear the lock; the field keeps its current text until the next metadata refresh replaces it. The `custom_name_locked` and `description_locked` API fields are unchanged.

<a id="upcoming-show-title-in-tvshow-nfo"></a>

<a id="show-title-in-tvshownfo-upcoming"></a>

### Show title in tvshow.nfo

**Available in 2026.11.3, merged in [PR #282](https://github.com/TheBadFella/Pinchflat-NGX/pull/282) (commit [`b8b934d`](https://github.com/TheBadFella/Pinchflat-NGX/commit/b8b934d10f316887468afa132513cafb50dd8bfc)) for [issue #280](https://github.com/TheBadFella/Pinchflat-NGX/issues/280). Not included in stable 2026.11.2.**

With a media profile that writes NFO files, the source's `tvshow.nfo` now uses the source's name as the show `<title>`. Before, it used YouTube's own title, which for a channel's Videos tab looks like `Channel Name - Videos`. This was reported upstream as [kieraneglin/pinchflat#636](https://github.com/kieraneglin/pinchflat/issues/636).

- With **Lock Source Name** on, the title is your custom name exactly as typed.
- With it off, the title follows the channel or playlist name from the latest metadata refresh, the same name the source itself gets.
- Reconciliation uses the source's name when it recreates a missing `tvshow.nfo`.
- Episode NFO files and folders are unchanged.

**After upgrading,** existing `tvshow.nfo` files get the new title the next time the source's metadata is refreshed. Plex, Jellyfin or Emby may then rename those shows, and depending on their matching settings may match them again. Lock the source name first if you want a specific title in your library.

**Available in 2026.12.0, [PR #448](https://github.com/TheBadFella/Pinchflat-NGX/pull/448) (issue #411):** Source artwork and `tvshow.nfo` use the collection's channel name and ID when the first entry omits those fields. If a source-level render still has an unresolved `NA` field, a downloaded video's saved metadata supplies the series directory when available. A source with no usable result keeps its existing valid directory instead of creating an `[NA]` folder.

For an existing `[NA]` folder, run **Reconcile Files** and review the NFO/artwork moves before applying them. This does not require redownloading videos. Reconciliation treats one same-channel source as the writer for each shared artifact type, preferring a channel source whose profile enables it, then the oldest eligible source. Other same-channel sources show **Shared with source #N** instead of false collisions. Switching a profile's NFO/artwork off, including switching it to audio-only, preserves files still used by an eligible same-channel source. Different channels targeting the same file still produce collisions. Existing separate copies on non-owning sources are retained. If the corrected folder already has artwork or an NFO, see [When a channel renames itself](#when-a-channel-renames-itself) for the upcoming destination option.

## Custom posters

On **Edit Source**, under **Custom Source Poster**. **Available in 2026.12.0 ([PR #392](https://github.com/TheBadFella/Pinchflat-NGX/pull/392), commit [`a418229`](https://github.com/TheBadFella/Pinchflat-NGX/commit/a418229e0c4ca92c8b2e87a3f9b191f693c2bb61)):** this is its own **Poster** section after **Name and description**, with an entry in the section list, instead of a card below the form. Uploading, setting or removing a poster still saves right away and is separate from **Save source**.

- Upload a JPEG, PNG, or WebP file (decoded image, up to 10 MB), or
- Provide a public HTTP(S) URL. Redirects and private addresses are blocked.

The custom image is used in the source header and poster grid until you remove it. Fetched artwork returns after removal.

## Availability policies

On **Edit Source**, under **Downloading Options**:

- **Download Public and Unlisted Media** applies to media yt-dlp reports as public or unlisted.
- **Download Members-only Media** applies to subscriber-only, premium-only, and media that requires authentication. Cookies are usually required; Pinchflat-ngx does not turn cookies on automatically.
- Private media is never downloaded.

Missing or unknown availability stays eligible so incomplete metadata does not stop indexing. Existing sources keep both policy toggles enabled unless you change them. **Available in 2026.11.3 ([PR #251](https://github.com/TheBadFella/Pinchflat-NGX/pull/251)):** new sources start with **Download Members-only Media** off; existing sources keep their setting. Blocked items show as prevented by policy, not as ordinary download failures.

<a id="sponsorblock-overrides-upcoming"></a>

## SponsorBlock overrides

**Available in 2026.11.3, [PR #305](https://github.com/TheBadFella/Pinchflat-NGX/pull/305). Not included in stable 2026.11.2.**

By default, every source inherits its SponsorBlock categories from its assigned media profile. You can now override or disable SponsorBlock for an individual source without duplicating media profiles.

On **Sources > Edit > SponsorBlock > Mark and remove segments**:

- **Inherit from the media profile** (default): Uses the categories configured on the source's assigned media profile. The form shows a preview of what the selected profile will use before saving.
- **Off for this source**: Disables segment removal or marking for this source entirely, even if the media profile has categories configured.
- **Choose categories for this source**: Replaces the media profile's categories with a custom selection specifically for this source.

### Important details

- **Scope:** Applies to future downloads, quality upgrades, and manual redownloads. Existing downloaded files are never re-cut.
- **Mark vs. Remove overlap:** A category cannot appear in both remove and mark for the same source. Overlaps are validated against the effective configuration (including categories inherited from the profile).
- **Details panel:** On the source details view (**?tab=source**), the **Filters** group displays the effective status (e.g. `Inherit (Sponsor)`, `Off`, or `Custom (Sponsor, Self Promotion)`).
- **API:** Source API responses include `sponsorblock_remove_categories` and `sponsorblock_mark_categories` (`null` for inherit, `[]` for off, or a list of category strings for custom overrides).

<a id="refresh-the-downloaded-videos-sponsorblock-chapters-upcoming"></a>

### Refresh the downloaded video's SponsorBlock chapters

**Available in 2026.12.0, [PR #458](https://github.com/TheBadFella/Pinchflat-NGX/pull/458).**

If people have submitted or corrected SponsorBlock segments since you downloaded a YouTube video, open the video in Pinchflat and choose **Actions > Refresh SponsorBlock chapters**. The refresh fetches current segments for the source's enabled **Mark** categories. It keeps the video, audio, subtitles and native chapters, and updates the chapter markers in the existing file. Check the activity for the result. If the segments are already up to date, the file stays untouched.

The action is available for downloaded MP4 and MKV files when the source has at least one **Mark** category and no **Remove** categories. Pinchflat skips protected downloads and videos protected by Media Watch. For an older file that already contains SponsorBlock chapters, Pinchflat needs either the saved native chapter list or a matching yt-dlp metadata sidecar. If it cannot verify the native chapters, it leaves the file untouched.

**Upcoming on `dev` ([PR #492](https://github.com/TheBadFella/Pinchflat-NGX/pull/492), [issue #487](https://github.com/TheBadFella/Pinchflat-NGX/issues/487)).** WebM files are supported too, for both manual and scheduled refreshes. Tested with VP9 or AV1 video and Opus audio. The refresh copies the streams without re-encoding and verifies them before replacing the file, as it does for MP4 and MKV.

**Available in 2026.12.0 ([PR #465](https://github.com/TheBadFella/Pinchflat-NGX/pull/465)).** The refresh skips a file shared with another library record. Both records would play the changed chapters.

**Available in 2026.12.0, [PR #480](https://github.com/TheBadFella/Pinchflat-NGX/pull/480).** The chapter refresh preserves embedded MP4 cover images. It verifies the copied streams before replacing the library file.

<a id="schedule-chapter-refreshes-upcoming"></a>

#### Schedule chapter refreshes

**Available in 2026.12.0, [PR #459](https://github.com/TheBadFella/Pinchflat-NGX/pull/459).**

Scheduled refresh is off by default. To check eligible downloads every seven days, set `SPONSORBLOCK_REFRESH_INTERVAL_DAYS=7` on the container and restart it. Set it to `0` and restart to turn off scheduling. The manual action stays available.

The scheduler considers enabled YouTube sources with **Mark** categories and no **Remove** categories. It checks up to 10 due downloads every 15 minutes, starting with files it has never checked. A large archive may take time to work through. A recent manual attempt also counts toward the interval. Protected downloads and Media Watch-protected files are skipped. As with a manual refresh, unchanged chapters leave the file untouched.

<a id="rolling-download-cutoff-upcoming"></a>

## Rolling download cutoff

**Available in 2026.11.3, [PR #307](https://github.com/TheBadFella/Pinchflat-NGX/pull/307). Not included in stable 2026.11.2.**

Sources can restrict media downloads using either a fixed calendar cutoff date or a rolling window of recent days. A rolling cutoff moves forward automatically as time passes, keeping downloads bounded to a dynamic window without requiring manual date updates.

On **Sources > Edit > Cutoff and Retention > Download cutoff**:

- **No cutoff**: Disables publication-date restrictions. All indexed media remains eligible for download.
- **Fixed date**: Downloads only media published on or after a specific calendar date (`YYYY-MM-DD`).
- **Rolling window (last N days)**: Downloads only media published within the last N days (counted relative to the current date in UTC).

### Important details

- **Mutual exclusion:** A source can have either a fixed cutoff date (`download_cutoff_date`) or a rolling cutoff window in days (`download_cutoff_days`), never both. Choosing one clears the other.
- **Live date preview:** When entering a rolling window, the form dynamically calculates and displays the effective cutoff date for today (e.g. `Effective cutoff: 2026-10-25 for 30 days on 2026-11-24`).
- **Dynamic cleanup warning:** If unprotected downloaded videos published before the effective date already exist in the library, the form warns before saving exactly how many files will be deleted at the next scheduled retention cleanup.
- **Scheduled cleanup:** Like fixed cutoffs, rolling cutoffs act on existing downloads. When scheduled retention cleanup runs, unprotected files published before the moving cutoff are deleted. Per-video protection (**Prevent Automatic Deletion**) and active watch protection completely exempt files from cutoff cleanup.
- **Details view:** On the source overview (`?tab=source`), the download cutoff field displays `Rolling N days (currently YYYY-MM-DD)` so the current effective threshold is immediately visible.
- **API:** Source API responses expose `download_cutoff_days` as an integer (or `null`) alongside `download_cutoff_date`.

<a id="keep-newest-n-videos-upcoming"></a>

## Keep newest N videos

**Available in 2026.11.3, [PR #308](https://github.com/TheBadFella/Pinchflat-NGX/pull/308). Not included in stable 2026.11.2.**

Sources can specify a maximum number of newest videos to keep (`keep_newest_count`). When configured, Pinchflat-ngx keeps only the newest N downloaded or pending-eligible videos for that source, ordered by publication date (`uploaded_at DESC NULLS LAST, id DESC`).

On **Sources > Edit > Cutoff and Retention > Retention and watch window > Keep newest (videos)**:

- **Blank (default)**: Disabled. All indexed and downloaded videos are kept subject to standard retention and cutoff policies.
- **A whole number of 1 or more**: Restricts the source to keeping only its newest N videos. Older unprotected downloaded files outside this count are deleted at the next scheduled retention cleanup.

### Confirmation flow when lowering or adding a limit

When lowering N or setting N on a source with existing downloads that would be deleted:
- Pinchflat-ngx calculates the exact count of older downloaded videos that will be removed at the next cleanup.
- A confirmation review screen is presented showing the proposed limit and the number of older downloads to be deleted.
- Confirming applies the limit; canceling returns to the edit form with no changes saved.
- API requests (`application/json`) skip the confirmation screen and apply the change directly.

### Important details

- **Counted items:** Downloaded items and pending-eligible items count towards the N slots. Items with "Prevent Automatic Deletion" enabled are completely exempt; they never occupy a slot and are never removed by cleanup.
- **Watch window protection:** Videos with active watch monitoring occupy a slot in the newest N count, but are never deleted while protected.
- **Raising the limit:** Removing a file beyond N does not block the video from downloading again. If you raise N later, older videos inside the new limit become eligible to download automatically.
- **Active downloads:** Videos that are downloading or queued to download are not deleted.
- **Details view:** On the source overview (`?tab=source`), the Storage section displays `Keep newest: Newest N` when configured.
- **API:** Source API responses expose `keep_newest_count` as an integer (or `null`).

<a id="only-download-the-playlist-owners-uploads-upcoming"></a>

## Only download the playlist owner's uploads

**Available in 2026.11.3, [PR #314](https://github.com/TheBadFella/Pinchflat-NGX/pull/314). Not included in stable 2026.11.2.**

A playlist can include videos its owner added from other channels. To download only the owner's own uploads, turn on **Sources > Edit > Downloading Options > Only download videos uploaded by the playlist owner**. The toggle only appears for playlist sources.

With it on, Pinchflat-ngx compares each video's uploader with the channel that owns the playlist:

- **Owner's uploads** download as usual.
- **Other channels' uploads** are still indexed and listed, but are not downloaded. They appear on the source's **Excluded** tab, like any video the source's rules skip.
- **Unknown channel:** if either the playlist owner or the video's uploader is unknown, the video stays eligible for download. Turning the option on never silently drops a video it cannot classify.

### Important details

- **Mixes and playlists without an owner:** YouTube reports no owner for these, so the option has no effect on them.
- **Videos indexed before this change** have no recorded uploader until their next full index or download, so they stay eligible until then. Existing sources learn their owner channel on their next metadata refresh.
- **Files already downloaded are kept.** The option only affects future downloads.
- **Keep newest N:** other channels' videos are left out before the keep-newest count is applied, so they never take a slot from the owner's videos.
- **Details view:** for playlists, the source overview (`?tab=source`) shows **Owner channel** (or `Unknown`) and **Only owner uploads**.
- **API:** source responses include the read-only `owner_channel_id` and the `only_owner_uploads` setting. See [API access](API-access#find-which-channels-your-playlist-sources-cover-upcoming).

<a id="playlist-subfolders-and-playlist-files-upcoming"></a>

## Playlist subfolders and playlist files

**Available in 2026.12.0, [PR #365](https://github.com/TheBadFella/Pinchflat-NGX/pull/365) for [issue #337](https://github.com/TheBadFella/Pinchflat-NGX/issues/337).**

Channel sources have two independent, off-by-default toggles under **Sources > Edit > Downloading Options**:

- **Sort new downloads into playlist subfolders:** Before each slow index, Pinchflat-ngx reads up to 100 playlists from the channel's `/playlists` tab and records which videos belong to which playlists. New downloads go into a subfolder named after the first matching playlist in the channel's playlist order, placed directly above the filename. Videos not in any playlist keep their usual path. Existing downloads are not moved, though running [Reconciliation](Reconciliation) will move older files into playlist subfolders because it uses the same path builder.
- **Write playlist files:** Writes one `<playlist title>.m3u` file per playlist in the deepest folder that contains all of the source's downloads, listing downloaded existing files in playlist order with relative paths and `#EXTINF`. A video in several playlists appears in each `.m3u` file. Two playlists with the same title get ` (<playlist id>)` appended to their filename.

**Available in 2026.12.0, [PR #445](https://github.com/TheBadFella/Pinchflat-NGX/pull/445) (issue #410):** Playlist sources also have **Write playlist files**, which creates one `.m3u` named after the playlist. It lists only that source's downloaded files, ordered by playlist position, then publication date and item ID for ties. Files downloaded only by a different source are not included. [PR #452](https://github.com/TheBadFella/Pinchflat-NGX/pull/452) puts the file next to the downloads when they all share a folder. When they span folders, the file goes in their deepest shared folder below the media root. If the media root is the only shared folder, no playlist file is written. A sync removes the previous generated copy after writing to the new folder. The playlist title is not used as the video's channel name. Existing downloads are included when you enable the option. Deleting downloaded media updates the file immediately and removes it when its final entry is deleted. **Delete Source** keeps files; **Delete Source + Files** removes this source's marked playlists too. Hand-made playlists remain untouched. Playlist subfolders remain channel-only.

### Important details

- **Marker line:** Each generated `.m3u` file includes `#PINCHFLAT-NGX-SOURCE:<id>`. Pinchflat-ngx only replaces or removes `.m3u` files carrying that source's marker, leaving hand-made playlists and other sources' files untouched.
  **Available in 2026.12.0, [PR #424](https://github.com/TheBadFella/Pinchflat-NGX/pull/424):** A leftover `.m3u` file from a source that has since been deleted is now replaced. Hand-made `.m3u` files and files from sources that still exist are never touched.
- **Update timing and cleanup:** Playlist files are updated after each channel index (which also removes stale files or all of the source's `.m3u` files when the toggle is off) and after each completed download. Deletions, relinks, and reconciliation moves are picked up on the next index or download, not immediately.
  **Available in 2026.12.0, [PR #424](https://github.com/TheBadFella/Pinchflat-NGX/pull/424):**
  - Saving changes to **Write playlist files**, **Channel playlists**, **Source folder**, or output template settings syncs `.m3u` files immediately after the source is saved, without blocking the save on file I/O errors.
  - Playlist files follow **Channel playlists**: with **Skip selected playlists** the selected playlists get no `.m3u` file, and with **Download only selected playlists** ([PR #426](https://github.com/TheBadFella/Pinchflat-NGX/pull/426)) only they do. Files that no longer apply are removed on save or sync.
  - Deleting a source with **Delete Source + Files** removes its marked `.m3u` files; deleting with **Delete Source** keeps them.
  - Syncing a source when no downloaded files remain still removes that source's marked `.m3u` files from the last known download folder, or from the source-level output folder when no stored media paths remain.
- **Limits and failure handling:** Channels with more than 100 playlists only index the first 100. If any playlist fetch fails during indexing, previous playlist memberships are kept and indexing continues.
**Available in 2026.12.0, [tester follow-ups](https://github.com/TheBadFella/Pinchflat-NGX/pull/397):** If the fixed output folder from a channel source template contains all of its downloads, Pinchflat-ngx uses it for the playlist files, even when only one video has been downloaded. A per-video folder in the template will not make the playlist start out inside that video folder. If the downloads are elsewhere, Pinchflat-ngx uses their deepest common folder.
**Available in 2026.12.0, [PR #424](https://github.com/TheBadFella/Pinchflat-NGX/pull/424):** Source-level template variables such as `{{ channel }}`, `{{ channel_id }}`, and `{{ source_custom_name }}`, along with **Source folder**, are resolved before choosing the playlist directory. For example, setting **Source folder** with `/{{ channel }}/{{ upload_yyyy_mm_dd }} - {{ title }}.{{ ext }}` writes `<playlist title>.m3u` inside `SourceFolder/Channel/` (with relative entries into any playlist subfolders), while per-video folders such as `{{ upload_year }}` stay below the playlist files.

- **Media servers and players:** Standard `.m3u` files work in players such as VLC, mpv, and Kodi. In testing with Jellyfin (`jellyfin/jellyfin:latest`) using TV Shows and Movies libraries, Jellyfin did not surface `.m3u` files as Playlists. Plex was not tested.

<a id="when-youtube-removes-a-source-upcoming"></a>

<a id="exclude-channel-playlists-upcoming"></a>

### Channel playlists

**Available in 2026.12.0, [source filters and exclusion reasons](https://github.com/TheBadFella/Pinchflat-NGX/pull/381); mode switch in [PR #426](https://github.com/TheBadFella/Pinchflat-NGX/pull/426) ([issue #420](https://github.com/TheBadFella/Pinchflat-NGX/issues/420)).**

On a channel source, open **Downloading Options > Channel playlists**, choose a filter mode, click **Load channel playlists**, select up to 100 playlists, and save:

- **Skip selected playlists** (default): videos in any selected playlist stay indexed without downloading automatically. Fast indexing can still download a new video before its creator adds it to a playlist.
- **Download only selected playlists**: only videos belonging to at least one selected playlist download automatically. Videos not in any playlist are skipped. Playlist membership is read on a full index, so a new video found by Fast Indexing waits for the next full index before it can download. From [PR #436](https://github.com/TheBadFella/Pinchflat-NGX/pull/436) (upcoming), leaving every playlist unticked downloads everything and saves the mode as **Skip selected playlists**.

For example, to download only two series from a channel that also uploads shorts and streams, choose **Download only selected playlists**, load the channel's playlists, check those two series playlists, and save.

Changing the mode or selected playlists never deletes files already downloaded. Saving a changed mode or selection on an enabled source queues a full index, and automatic downloads wait until playlist membership has finished syncing. If a later playlist lookup fails after a selection has already been indexed, Pinchflat-ngx keeps the last successful membership list. Check the source's indexing task and retry a full index if a new selection or mode change is still waiting.

<a id="description-filter-upcoming"></a>

### Filter video descriptions

**Available in 2026.12.0, [source filters and exclusion reasons](https://github.com/TheBadFella/Pinchflat-NGX/pull/381).**

Under **Advanced Options**, enter a **Description Filter Regex** to match text in video descriptions. If you also configure a title filter, a match in either field qualifies. For example, `(?i)#cycling` matches that hashtag in the description even if the title never mentions cycling. Other source and profile rules still apply.

**Available in 2026.12.0, [tester follow-ups](https://github.com/TheBadFella/Pinchflat-NGX/pull/397):** Description filters read the whole description. A dot can match a line break with the default regex settings.

<a id="title-and-description-filter-upcoming"></a>

**Available in 2026.12.0, [PR #400](https://github.com/TheBadFella/Pinchflat-NGX/pull/400), contributed by [@Asinin3](https://github.com/Asinin3), merged into `dev` as [`04decf2`](https://github.com/TheBadFella/Pinchflat-NGX/commit/04decf2afaefc762ff33a6707621ad9a230d77ef).** The title and description filters are now one group, **Advanced > Title & Description Filter**. Choose **Title** or **Description** to build or edit that filter; both have the word-list builder and their own clear button.

The button between the two tabs decides how the filters combine when both are set. It shows **OR** by default, which keeps the old behaviour: a video that matches either filter downloads. Select it to switch to **AND**, which downloads a video only when it matches both. A filter left empty lets everything through in either mode. Existing sources start on **OR**, so saved filters behave as before until you change it.

A video with no description is now tested as an empty description. A description regex that can match empty text, such as `^$` or `.*`, therefore matches those videos; one that needs specific text still does not.

<a id="title-filter-description-hashtags"></a>

**Upcoming on `dev` ([PR #497](https://github.com/TheBadFella/Pinchflat-NGX/pull/497), commit [`d692a607`](https://github.com/TheBadFella/Pinchflat-NGX/commit/d692a607a5ce8aa918aa53be9083ee158c66cb98), not yet in a stable release), based on earlier work by [@Asinin3](https://github.com/Asinin3):** Turn on **Also check description hashtags** below the **Title Filter Regex** to let the title filter match hashtags in the description. The filter then reads the title and the description's hashtags together as one text, so a word you require can appear in either, and a word you exclude blocks the video wherever it appears. Links such as `example.com/page#section` and the rest of the description are ignored. A video without a description is checked against its title alone.

For example, with a builder filter that requires `vlog` and excludes `#shorts`, a video titled "Other" with `#vlog` in its description downloads, while "Daily vlog" with `#Shorts` in its description does not. **Test this filter** uses the setting, and changing it on an enabled source queues downloads that the new setting allows. It is off by default, so existing sources behave as before.

A hand-written title regex that ends with `$` right after the title, such as `^How to Bike$`, stops matching videos whose descriptions have hashtags while this option is on, because the hashtags follow the title. Filters made with the builder are not affected.

<a id="when-a-channel-renames-itself"></a>

## When a channel renames itself

Folder names that come from `{{ channel }}` are taken from each video's metadata when it downloads. If a channel changes its name on YouTube, Pinchflat-ngx does not move anything by itself:

- Videos downloaded after the rename go to a folder with the new name.
- Videos downloaded before it stay in the old folder.

For example, with `/{{ channel }}/{{ upload_yyyy_mm_dd }} - {{ title }}.{{ ext }}`, a channel renames itself from `Some_Channel` to `Some Channel` on 1 December 2026. A video downloaded on 30 November stays in `Some_Channel/`; one downloaded on 2 December goes to `Some Channel/`, even if it was published before the rename. The folder uses the channel name fetched for the download, not the publication date.

**Available in 2026.12.0, [PR #447](https://github.com/TheBadFella/Pinchflat-NGX/pull/447) (issue #419):** To bring them back together, run **Refresh Metadata** on the channel source, then **Reconcile Files** in **Local only** mode. The scan uses the last refreshed channel name for saved videos whose channel ID matches the source, so it can preview moving older files into the new folder without a network request during the scan. Review the moves, including sidecars when applicable, then apply them. Publication dates and the saved video metadata are kept. A second scan should propose no further rename moves.

**Upcoming on `dev` ([PR #512](https://github.com/TheBadFella/Pinchflat-NGX/pull/512), commit [`e2285de9`](https://github.com/TheBadFella/Pinchflat-NGX/commit/e2285de95fff06ca8912c3f8122feebd2abcc52b)).** If both the old and new folders already contain artwork or an NFO after a channel rename or ID correction, open **File Reconciliation** and choose the affected source and **Local only**. Select **Use artwork and NFO files already at the destination**, then select **Scan and Build Plan**. Review the **Use destination** rows before selecting **Apply This Plan**.

Applying the plan relinks the source to the files in the new folder. For example, `Channel [NA]/tvshow.nfo` can relink to the existing `Channel [CHANNEL_ID]/tvshow.nfo`. Identical old copies can be removed after the new paths are saved, and folders that become empty are pruned. Differing copies, archived source files and files still referenced by other records are kept. A destination already recorded for another source or media item still appears as a collision. Scan again to check for any remaining conflicts.

Mixed-playlist entries and videos from a different uploader retain their own channel names. If the source metadata cache is missing or unreadable, the scan keeps each video's saved name; refresh the source metadata and scan again.

To keep one folder no matter what the channel calls itself, type the source's name yourself on the source form, so the line under it says *Kept as you set it*, and use `{{ source_custom_name }}` in the output template instead of `{{ channel }}`.

**Available in 2026.12.0, [PR #425](https://github.com/TheBadFella/Pinchflat-NGX/pull/425) ([issue #419](https://github.com/TheBadFella/Pinchflat-NGX/issues/419)):** Applying the reconciliation could hang, and while it did, deleting a source never finished until the container restarted. Both are fixed; see [Bulk source management](Bulk-source-management#delete-sources).

## Archived channels

**Available in 2026.12.0 ([PR #463](https://github.com/TheBadFella/Pinchflat-NGX/pull/463)).**

[Add an archived channel](Import-existing-downloads#import-a-channel-that-youtube-no-longer-serves) to keep a local library for a YouTube channel you cannot reach. An archived channel can import and serve existing files. Reconcile Files uses local information and can move files after you review the plan. Automatic indexing, monitoring, downloading, and retention cleanup are disabled while the channel is archived.

To archive an existing YouTube channel, open its **Actions** menu and choose **Archive Channel**. If work is running for the channel, let it finish and try again. Its files and library records are kept.

If the channel returns, open the archive and choose **Activate on YouTube**. Pinchflat-ngx checks that YouTube resolves the same channel ID before enabling indexing. Automatic downloads stay off until you enable them.

## When YouTube removes a source

**Available in 2026.12.0, [PR #372](https://github.com/TheBadFella/Pinchflat-NGX/pull/372) for [issue #362](https://github.com/TheBadFella/Pinchflat-NGX/issues/362).**

When yt-dlp reports that a channel, playlist, or video has been removed (for example, a non-existent channel or playlist, a terminated or closed account, or a video removed by the uploader or for a policy violation), Pinchflat-ngx stops automatic indexing for that source instead of retrying indefinitely:

- **Source disabled:** The source is turned off, pending indexing tasks are removed, and existing downloaded files and media records are kept.
- **Status and notice:** The source shows a **Removed on YouTube** status pill and a notice with when it was detected, YouTube's message, and **Check Again**, **Edit URL**, and **Delete Source** actions.
- **Temporary errors unchanged:** Rate limits, private videos, geo-blocks, and sign-in prompts keep the normal retry behavior.
- **Recovery:** Use **Check Again** (or turn the source back on in **Edit Source**) to re-enable it and run a forced index; if YouTube still reports it removed, it is marked removed again. Use **Edit URL** if the channel moved, or **Delete Source** to remove it.

If an individual video already has an empty or failed index after YouTube removed it, run **Force Index** from the source actions after upgrading to a build that includes [PR #378](https://github.com/TheBadFella/Pinchflat-NGX/pull/378). The source is turned off when YouTube confirms that the video was removed.

## YouTube player client

**YouTube Player Client** on the source form overrides yt-dlp's player-client selection for that source. **Default** sends no override.

Some clients cannot be combined with cookies. The form warns when **Web Creator** needs **All Operations** cookies, and when Android, iOS, or TV Simply require cookies disabled. Save is rejected if that combination is invalid.

## Source library views

**Available in 2026.11.0:** [the source Videos view](https://github.com/TheBadFella/Pinchflat-NGX/pull/171) adds **Videos** as the second tab on a source page while keeping **Source** as the default tab. It lists that source's downloaded videos using the existing media records, without creating duplicate files or records. Choose **List** or **Grid** within Videos. Other tabs keep their existing list layout. Switching views does not trigger downloads or move files; old `tab=downloaded` links open Videos.

On **Sources**, use **Table** or **Poster grid**. Filters, sort, and pagination stay shared. The grid choice is for the current page session; a full reload returns to the table.

**Available in 2026.11.0 ([PR #175](https://github.com/TheBadFella/Pinchflat-NGX/pull/175), commit `d8eb133`):** the Sources list separates **Channels & playlists** from **Individual videos**, with the same table and poster layouts in each tab. Existing single-video sources appear in Individual videos automatically. See [find individually added videos](Browse-and-URL-intake#find-individually-added-videos) for Paste URL downloads and videos that remain under an existing channel or playlist.

Open a source to see counts for Downloaded, Pending, Failed, Prevented, and Skipped. Media lists on that page are grouped by upload year. The newest year starts expanded.

<a id="library-navigation-upcoming"></a>

### Library navigation

**Available in 2026.11.3, merged in [PR #211](https://github.com/TheBadFella/Pinchflat-NGX/pull/211), commit [`7367896`](https://github.com/TheBadFella/Pinchflat-NGX/commit/73678960d5fd89e3e3a803345c3f142c0ef40fdc). Not included in stable 2026.11.2.**

The released-version instructions above remain applicable to 2026.11.2. In the development version:

- Opening `/sources/<id>` selects **Videos**. The **Source** tab moves after **Podcast**; use `?tab=source` to open it directly. Saving an edited source returns to that tab. Existing `?tab=downloaded` links still open Videos.
- **Sources** defaults to **Poster grid**. Choose **Table** or **Poster grid** to set `?view=table` or `?view=grid` in the current URL. Reloading or bookmarking that URL preserves the choice. **Also in 2026.11.3, [PR #301](https://github.com/TheBadFella/Pinchflat-NGX/pull/301) (commit [`19a0c59`](https://github.com/TheBadFella/Pinchflat-NGX/commit/19a0c59177c6829144eda3cf8634bd4be5630adf)), contributed by [@Asinin3](https://github.com/Asinin3):** the browser also remembers the last layout you chose, so leaving Sources and coming back (from the sidebar, Home or a source page) reopens Table or Poster grid as you left it. A `?view=` value in the URL still wins. The choice is stored per browser in a `pinchflat_sources_view` cookie, so other browsers and devices keep their own. Without a URL value or a remembered choice, or with an invalid value, the grid opens.
- [Video thumbnails](Download-settings#library-thumbnails-upcoming) appear in history and source media lists when a local thumbnail has been saved. Missing artwork uses a placeholder.
- Table rows, phone cards and posters have a Delete icon and a **More actions** (`⋮`) menu with a **Downloads** row for Start, Pause and Stop, plus applicable source jobs. **Edit** and that menu stay pinned at the right edge of a wide table, and move into the menu when the table is narrow. **Also in 2026.11.3, [PR #320](https://github.com/TheBadFella/Pinchflat-NGX/pull/320)**, contributed by [@Asinin3](https://github.com/Asinin3): search, Select All and bulk Delete on Sources. See [individual source actions](Bulk-source-management#individual-source-actions-upcoming) and [the Sources toolbar](Bulk-source-management#sources-toolbar-upcoming).
- The Sources status switch shows whether a source is disabled, downloading, set to download automatically or set to skip automatic downloads. Clicking the switch enables or disables the source. Use **More actions** to change automatic downloads separately. On **Channels & Playlists**, the index frequency and download cutoff can be edited directly in the list. See [source actions](Bulk-source-management#individual-source-actions-upcoming) and [the Sources and search follow-up](https://github.com/TheBadFella/Pinchflat-NGX/pull/350).
- Playlist links display **Open playlist on YouTube**, with the original URL retained as the destination and tooltip.

Changing tabs or layouts does not queue work, change source settings, or move/delete media files.

<a id="source-form-layout-upcoming"></a>

### Source form layout

**Available in 2026.11.3, not included in stable 2026.11.2.** The shared section list, search and closed groups are described in [Find settings in long forms](Download-settings#upcoming-settings-navigation). On **New Source** and **Edit Source** the sections are General, Name and description, Indexing, Downloading, Cutoff and retention, and Advanced.

- **Media Profile** and **Source folder** are in General. **Available in 2026.11.3 ([PR #331](https://github.com/TheBadFella/Pinchflat-NGX/pull/331), [issue #324](https://github.com/TheBadFella/Pinchflat-NGX/issues/324)):** **New Source** preselects your [default media profile](Download-settings#default-media-profile-upcoming) and excludes profiles pending deletion. Click **Source folder** to list folders other sources already use, type to narrow the list, or type a new folder. With the keyboard, press the Down arrow to reach the list and Enter to choose.
- **Download Cutoff Date** and **Indexing Cutoff Date** use a calendar field that opens when you select the field. You can still type `YYYY-MM-DD`. The download cutoff stays visible, keeps its presets, and its clear button removes the cutoff. Retention and the watch window stay in the closed group beside it.
- **What is fast indexing?** sits under the Fast Indexing toggle, and **How source folders work?** sits under Source folder.
- **Available in 2026.12.0, [PR #394](https://github.com/TheBadFella/Pinchflat-NGX/pull/394), commit [`a2fb381`](https://github.com/TheBadFella/Pinchflat-NGX/commit/a2fb381f94b3eb2d71eaf7036f616e99041e7cda), not in stable 2026.11.3:** under **Advanced**, **Output path template overrides**, click **Output path template override** or **Shorts output path template override** (or the list icon inside the field) to pick a template that is already in use. The list shows each template set on another source's overrides or on a media profile, with the sources and profiles using it, most used first. Type to filter by template or name. Picking one fills the field; edit it if needed, then select **Save source**. Sources and profiles marked for deletion are not listed.
- **Shared cookies.txt** is one row under **Cookie Behaviour**, with **Upload cookies.txt**, **Paste contents** and **Inspect**. Cookie health checks remain in **Settings > Cookies**. From **2026.12.1**, Pinchflat-ngx [validates uploads and pasted contents](Download-settings#preserve-uploaded-youtube-cookies) before replacing the shared file.

#### Test a title filter

Open **Advanced**, then **Title filter**, then **Test this filter**. From [2026.12.0](#title-and-description-filter-upcoming) the group is **Title & Description Filter**; the test uses both filters and the **AND**/**OR** setting, and you can also enter a **Sample video** with a **Title** and **Description** to see whether that video would download. Enter sample titles, one per line (up to 50), and choose **Test filter**. Each title is marked **Matches** or **Filtered out**. On a saved source, the 50 most recently published indexed titles are checked as well.

The test runs in your database, which is what decides downloads, so SQLite and PostgreSQL installations each see their own regex behaviour. A regex the database cannot use shows the database's message instead of results. A test does not save the regex, change the source, or queue any job; choose **Save Source** to apply the filter.

<a id="upcoming-title-filter-builder"></a>

<a id="build-a-title-filter-from-word-lists-upcoming"></a>

#### Build a title filter from word lists

**Available in 2026.11.3 ([PR #276](https://github.com/TheBadFella/Pinchflat-NGX/pull/276), contributed by [@Asinin3](https://github.com/Asinin3)), not included in stable 2026.11.2.** In 2026.11.2 you type the regex yourself in **Title filter**.

Open **Advanced**, then **Title filter**. Instead of writing a regex, add words to three lists:

- **Title contains ANY of:** at least one of these has to appear in the title.
- **Title contains ALL of:** every one of these has to appear.
- **Title contains NONE of:** if the title has any of these, the video is skipped.

Press Enter or type a comma to add a word. Put a phrase containing a comma in double quotes, use `*` as a wildcard, and press Backspace in an empty box to remove the last word. The **Title Filter Regex** field below shows the regex as you go, and that regex is what the source saves.

Each list has two switches:

- **Whole words only** (on by default): only complete words match, so `art` does not match `party`. This works for any alphabet, so `обзор` does not match `обзоры`.
- **Match capital letters** (off by default): when off, `Review` and `review` count the same, including for letters outside A-Z.

For example, with ANY `tutorial, review` and NONE `trailer`, the title *Rust Tutorial for beginners* is downloaded, *Movie review - official TRAILER* is skipped, and *Tutorials galore* is skipped because whole words are on.

If a NONE word would block every title that one of your ANY or ALL words can match, the group shows **This filter contradicts itself** and lists the clash. **Save Source** is stopped until you change one of the words. A regex you wrote by hand, or one from 2026.11.2, is left unchanged; the word lists stay empty until you add a word, which replaces it. Use **Test this filter** to check the result before saving.

<a id="upcoming-stored-title-filters"></a>

<a id="stored-title-filters-upcoming"></a>

##### Stored title filters

**Stored Filters**, at the top of the group, keeps filters you use on several sources. They are shared by every source and every browser that uses your Pinchflat-ngx instance.

- After you build a filter, choose **Store as new…**, give it a name and choose **Store filter**. Each name can only be used once.
- Choose **Load** next to a stored filter to fill in this form with it, then **Save Source** to apply it. From [2026.12.0](#title-and-description-filter-upcoming), **Load** asks whether to load it into the **Title** or **Description** filter; **Cancel** or Escape closes the choice. If you then change the lists, choose **Update** to save the change to that stored filter, **Store as new…** to keep both, or **Discard changes**.
- **Delete** asks for a second click before it removes a stored filter.

A source keeps its own copy of the regex, so updating or deleting a stored filter does not change sources that already use it. Load the filter again on each source you want to change. Stored filters are copied when you move from SQLite to PostgreSQL.

#### Live updates

The Sources list and the media lists on a source page refresh less often during downloads. Counts on the Sources list can be up to 3 seconds behind, and a source page's lists up to 1 second behind. Download progress bars still update as before. Reload the page if you need the current numbers immediately.

<a id="full-index-frequency-upcoming"></a>

### Set the full index interval

**Available in 2026.12.0, [discovery and indexing changes](https://github.com/TheBadFella/Pinchflat-NGX/pull/382).**

On a channel or playlist, **Indexing > Full Index Frequency** sets how often Pinchflat-ngx indexes the collection. With **Use Fast Indexing** on, checks for new uploads continue every ten minutes. The full index uses the selected interval instead of a fixed 30 days. Existing sources retain their saved interval until you change it. Choose **Only once when first created** to run the full index once while keeping Fast Indexing on.

In **Sources > Channels & Playlists**, use the row's frequency chip for one source. To change several, select them and open **Index Frequency**. The same menu can enable or disable Fast Indexing for the selection when Fast Indexing is available.

**Available in 2026.12.0, [tester follow-ups](https://github.com/TheBadFella/Pinchflat-NGX/pull/397):** When Fast Indexing is available, the row menu also has **Turn on Fast Indexing** or **Turn off Fast Indexing**. The saved full index interval stays the same.

**Available in 2026.12.0, [source list indexing schedules](https://github.com/TheBadFella/Pinchflat-NGX/pull/399):** The source list shows both intervals when Fast Indexing is on, for example **10 Min · Daily**. On the table, sort by **Full Index Frequency** to compare the full schedules.

**Available in 2026.12.0, [full interval sorting](https://github.com/TheBadFella/Pinchflat-NGX/pull/401):** Sources with Fast Indexing appear first among sources with the same full index interval, in both sort directions.

## Change several sources

Use [bulk source management](Bulk-source-management) for page-scoped Pause/Resume, profile assignment and reviewed cutoff updates. These actions do not rewrite existing media files.

## Retention inheritance

In **2026.11.0**, a blank **Retention Period (days)** inherits the media profile's **Default retention period (days)**. Source `0` disables age-based expiry; a positive source value overrides the profile. The form previews the effective value and source summaries identify its origin. Editing a profile default or changing a source's profile can affect cleanup of already downloaded files. Publication-date cutoff cleanup remains independent. See [retention and protection](Retention-and-protection#inherit-or-override-retention).

## Watch window override

**Available in 2026.11.0:** [PR #173](https://github.com/TheBadFella/Pinchflat-NGX/pull/173) adds the watch-window behavior below. **2026.10.20** does not include it.

Set **Watch window (days)** on a media profile to enable monitoring for new completed downloads. On a source, blank inherits the profile, `0` disables monitoring, and `1` to `365` overrides the profile. Existing downloads are not enrolled retroactively, and existing window dates do not change when you edit this setting. See [Watch downloaded videos](Watch-downloaded-videos) for checks, notifications and ending protection.

[All feature guides](Pinchflat-ngx-Features)

## Shorts output template override

Available in **2026.10.20** via [#153](https://github.com/TheBadFella/Pinchflat-NGX/pull/153).

In the source's Advanced settings, set **Shorts output path template override (optional)** to choose a dedicated path for that source's YouTube Shorts. Leave it blank to inherit the Media Profile's Shorts template. If neither Shorts field is set, Shorts use the primary source override or profile template. See [download settings](Download-settings#separate-output-paths-for-youtube-shorts) for an example, path precedence and existing-file behavior. Saving does not move files, but later re-downloads and quality upgrades can relocate them and remove their old copies after successful replacement.

## Video names and output paths

Available in **2026.10.20** via [#155](https://github.com/TheBadFella/Pinchflat-NGX/pull/155).

Single-video intake initially creates a generated name. Indexing replaces an unchanged, unlocked generated name with the video title before queueing the first download, even with source artwork disabled. This uses metadata already fetched during indexing. Re-indexing can also resolve an existing unchanged placeholder.

Locks and edits committed during a fetch are preserved. Ordinary unlocked standalone-video names can still follow later metadata refreshes; lock a custom name to keep it fixed. Missing metadata leaves the generated name in place.

Source names used in paths are literal filename components: directory separators, reserved characters and controls become underscores, and template expressions inside names are not evaluated. Put folder nesting and expressions in the output path template. Templates escaping the media root are rejected.

Saving settings does not move existing downloads. Future downloads use the resolved name and selected output template; a later re-download or quality upgrade can relocate a file after a successful replacement. See [download recovery](Download-recovery#replace-a-downloaded-file-safely).

**Available in 2026.12.0, [PR #461](https://github.com/TheBadFella/Pinchflat-NGX/pull/461).** When a YouTube video's source records agree on the uploader ID, downloads and file reconciliation use that ID for `{{ channel_id }}`. The playlist owner's ID is never used as stored evidence of who uploaded the video. If the stored IDs disagree or are missing, the template uses its usual metadata fallback. Review the reconciliation plan before applying changes to an existing directory.

<a id="translated-titles-upcoming"></a>

## Translated titles

**Available in 2026.11.3, merged in [PR #270](https://github.com/TheBadFella/Pinchflat-NGX/pull/270) (commit [`ffb8a7e`](https://github.com/TheBadFella/Pinchflat-NGX/commit/ffb8a7e95994d79b3b3dad8da16c913a1dddf3f1)) for [issue #229](https://github.com/TheBadFella/Pinchflat-NGX/issues/229), updated in [PR #330](https://github.com/TheBadFella/Pinchflat-NGX/pull/330) for [issue #323](https://github.com/TheBadFella/Pinchflat-NGX/issues/323). Not included in stable 2026.11.2.**

Some channels give their videos translated titles on YouTube. To save one language's titles, open the source's **Edit** form, then **Advanced**, **Title language**, and choose a language from the searchable selector (or leave it at **Default (channel language)**). You can search by language name or YouTube code. On the source API, `title_language` still accepts any offered YouTube code in any letter case and saves it in the spelling yt-dlp needs (`zh-cn` becomes `zh-CN`); unsupported codes such as `pt-br` (use `pt`) or `he` (use `iw`) are rejected.

On the next index, Pinchflat-ngx lists each of the source's tabs once in that language and stores the channel's translation next to the original title. Videos without a translation keep only the original title.

- **File names:** use `{{ translated_title }}` in the media profile's output path template, for example `/{{ source_custom_name }}/{{ translated_title }} [{{ id }}].{{ ext }}`. It falls back to the original title when there is no translation.
- **Title filter:** the regex matches either title, so an English filter works on a channel whose original titles are in Korean.
- **Media page and API:** the media page shows **Translated title** under the original. API media responses include `translated_title`, and source responses include `title_language`.

A translation is saved once and kept, so a channel testing different titles later doesn't rename your files. Videos indexed before you set the language keep their original title, and existing downloads aren't renamed. Clearing the language stops new translations but keeps saved ones. Each index run makes one extra listing request per tab; fast indexing checks only the 30 newest videos.

<a id="legacy-channels-stored-as-playlists-upcoming"></a>

## Legacy channels stored as playlists

**Available in 2026.11.3, not included in 2026.11.2:** [PR #218](https://github.com/TheBadFella/Pinchflat-NGX/pull/218) corrects clearly identified YouTube channel sources that still have the stored type **Playlist** after an upstream upgrade. See [channel sources marked as playlists](Migrating-from-Pinchflat#channel-sources-marked-as-playlists-upcoming) for the repair criteria, **Refresh Metadata** steps, preserved settings and stable-version workaround.
