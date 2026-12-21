# Configure download helpers and policies

Applies to **2026.11.0**. Use this page to locate existing download settings; use [download recovery](Download-recovery) to troubleshoot a failed job.

## Choose the setting in the right place

1. In **Settings**, use **Cookies** for the shared cookie file, **Extractor** for API/concurrency controls, and **yt-dlp** for extractor update/configuration options.
2. Open the source's **Edit** form for its Cookie Behaviour, player client, availability rules and profile. In 2026.11.2, switch to Advanced editing mode if needed; 2026.11.3 and later show every setting, see [Find settings in long forms](Download-settings#upcoming-settings-navigation).
3. Save changes, then check the next indexing or download job. Provider requirements still apply; changing a setting does not grant access to restricted media.

<a id="upcoming-settings-navigation"></a>

<a id="find-settings-in-long-forms-upcoming"></a>

## Find settings in long forms

**Available in 2026.11.3, merged in [PR #231](https://github.com/TheBadFella/Pinchflat-NGX/pull/231), [PR #233](https://github.com/TheBadFella/Pinchflat-NGX/pull/233), [PR #234](https://github.com/TheBadFella/Pinchflat-NGX/pull/234) (commit [`981d347`](https://github.com/TheBadFella/Pinchflat-NGX/commit/981d347e18be1b9fd3d3c0a479f518610697bfde)), [PR #235](https://github.com/TheBadFella/Pinchflat-NGX/pull/235) (commit [`eed11b5`](https://github.com/TheBadFella/Pinchflat-NGX/commit/eed11b5c5754edaaf3210591914d3bb98c46e2e9)), [PR #237](https://github.com/TheBadFella/Pinchflat-NGX/pull/237) (commit [`cc637c7`](https://github.com/TheBadFella/Pinchflat-NGX/commit/cc637c75b142fc957077d67d883cd4d1ef20b336)), [PR #240](https://github.com/TheBadFella/Pinchflat-NGX/pull/240) (commit [`e53f8e5`](https://github.com/TheBadFella/Pinchflat-NGX/commit/e53f8e59bf301f1e965e7df33d28e4c82c4180f2)) and [PR #247](https://github.com/TheBadFella/Pinchflat-NGX/pull/247) (commit [`3f1dd15`](https://github.com/TheBadFella/Pinchflat-NGX/commit/3f1dd15dfb8dbdbc49dbfe41dcb9f6823df812a5)). Not included in stable 2026.11.2.**

The source form, the media profile form and **Settings** share the same navigation:

- A section list sits beside the form on wide screens and as a row of section buttons above it on phones. The section you are reading uses the same selected tint as the main menu. Each section is its own card, and the list shows section names only.
- **Find a setting** filters the page to matching settings. Every word you type must match. A section's name, such as "storage" or "extractor", shows all of its settings. A match inside a closed group opens that group.
- **Save** stays at the bottom of the source and media profile forms while you scroll. The main Settings page has a [floating save card from 2026.11.3](#upcoming-settings-save-controls). **Available in 2026.12.0, [PR #392](https://github.com/TheBadFella/Pinchflat-NGX/pull/392), commit [`a418229`](https://github.com/TheBadFella/Pinchflat-NGX/commit/a418229e0c4ca92c8b2e87a3f9b191f693c2bb61), not in stable 2026.11.3:** on wide screens, **Save source**, **Save media profile** and **Save changes** sit under the section list instead, with a count of unsaved changes such as "1 unsaved change". The count compares each field with how it was when you started editing, so undoing an edit lowers it again. On phones and tablets the bottom bar (or the Settings card) stays and shows the same count.
- **Available in 2026.12.0, [PR #392](https://github.com/TheBadFella/Pinchflat-NGX/pull/392), commit [`a418229`](https://github.com/TheBadFella/Pinchflat-NGX/commit/a418229e0c4ca92c8b2e87a3f9b191f693c2bb61):** confirmations such as "Source updated successfully." appear as a small toast in the lower-right corner instead of a banner at the top of the page. It fades after 5 seconds (errors after 10), pauses while you point at it, and has a close button.
- On/off settings show the label and help text beside the switch; selecting the label also flips the switch.
- A field id after `#` in the address opens the page on that field, for example `/settings#settings-form_plex_url` or `/sources/12/edit#source_retention_period_days`. The field is focused and a bar appears beside it for about two seconds.

The **Standard/Advanced editing mode is removed**. Every setting is on the page; less common ones are in closed groups whose header shows the current value, and a group opens by itself when one of its fields has an error:

| Page | Closed groups |
| --- | --- |
| Source | **YouTube player client** (primary client, then the fallback chain), **Retention and watch window**, and under **Advanced Options**: **Title filter** (the regex, or None; [2026.11.3 and later](Source-settings#upcoming-title-filter-builder) show Enabled or None; [upcoming](Source-settings#title-and-description-filter-upcoming) the group is **Title & Description Filter** and shows Enabled when either filter is set), **Title language** (the code, or Default (channel language); see [translated titles](Source-settings#translated-titles-upcoming)), **Output path template overrides** (Customized for this source, or Using the media profile templates), **Custom yt-dlp options** (Local options active, or No local options) |
| Media profile | **Custom yt-dlp options** under **Advanced Options** |
| Media item | **Custom yt-dlp options** |
| Settings | **Plex Media Server**, **Jellyfin** and **Emby** under **Media Server Integrations** (shows **Off** or **Refresh on**) |

Settings sections are Notifications, Extractor, Channel discovery, yt-dlp, Codecs, Storage, Media servers, yt-dlp plugins, Cookies, and API and access. Source sections and the title-filter test are in [source form layout](Source-settings#source-form-layout-upcoming).

Minimum/maximum duration, audio track language, media container and the codec preferences are ordinary fields that are always shown. In Settings, **Include video titles** and cookie health monitoring are switches, and **Time Format** is a 24-hour/12-hour list. Saved values are unchanged by this update.

<a id="upcoming-settings-save-controls"></a>

<a id="save-changes-on-the-settings-page-upcoming"></a>

## Save changes on the Settings page

**Available in 2026.11.3, [PR #345](https://github.com/TheBadFella/Pinchflat-NGX/pull/345).** In stable 2026.11.2, use **Save Settings** at the bottom of the page.

Change a setting to show the **Unsaved changes** card in the lower-right corner, then select **Save changes**. **Available in 2026.12.0 ([PR #392](https://github.com/TheBadFella/Pinchflat-NGX/pull/392), commit [`a418229`](https://github.com/TheBadFella/Pinchflat-NGX/commit/a418229e0c4ca92c8b2e87a3f9b191f693c2bb61)):** on wide screens **Save changes** is always under the section list, with the unsaved count below it, and the card appears only on phones and tablets. If you restore the saved values before submitting, the card disappears. A successful save shows a brief **Settings saved** toast. If a field has an error, correct it and select **Save changes** again.

## Custom yt-dlp options for a profile, source or video

Checked against the released **2026.11.2** source on November 8, 2026. Scoped config files are existing functionality; they do not require a new application release.

The extra yt-dlp options editor in Settings changes `base-config.txt`, which applies to every download. To limit an option to one media profile, source or video, create a separate text file in your config directory's `extras/yt-dlp-configs/` folder. Scoped files are created manually.

| Apply options to | Filename |
| --- | --- |
| Every download | `base-config.txt` |
| Sources assigned to one media profile | `media-profile-<profile-id>-config.txt` |
| One source | `source-<source-id>-config.txt` |
| One video | `media-item-<media-item-id>-config.txt` |

Use the saved record's numeric ID, not its name or YouTube ID. Open the profile, source or video in the app and read the ID from its URL. For example, `/media_profiles/1` or `/media_profiles/1/edit` identifies media profile `1`.

### Example: download only videos published on or before August 19, 2020

1. Open the media profile and check its numeric ID. This example uses `1`.
2. In the host folder mounted as `/config`, create `extras/yt-dlp-configs/media-profile-1-config.txt`. With the standard Docker mount, its container path is `/config/extras/yt-dlp-configs/media-profile-1-config.txt`. If you set `EXTRAS_PATH`, use that directory's `yt-dlp-configs/` folder instead; see [Environment variables](Environment-Variables).
3. Put this option in the file and save it:

   ```text
   --datebefore 20200819
   ```

4. Ensure the intended sources use that media profile. The file is read when download options are built; no restart is needed. Put additional options on separate lines.

For those sources, yt-dlp excludes downloads whose publication date is after August 19, 2020. The date refers to publication, not when Pinchflat-ngx downloads the video. Other media profiles do not load this profile's file. Keep the option out of `base-config.txt` if you want it limited to this profile.

### Scope, precedence and recovery

- These files apply to **downloads only**, not indexing. Videos outside the date limit can still appear in the library. Saving a config file does not delete or move existing downloads.
- Non-empty files are combined. For conflicting options, priority is **media item > source > media profile > base config**. More specific files can therefore override a profile option.
- **Path prediction parity (2026.11.3, [PR #306](https://github.com/TheBadFella/Pinchflat-NGX/pull/306)):** Path predictions that render offline using stored metadata (`--load-info-json`), including single-video indexing predictions, Shorts path predictions, and reconciliation file renames, now load the same scoped config files in the same priority order as downloads. Filename-affecting options (such as `--restrict-filenames`, `--windows-filenames`, or `--trim-filenames`) in scoped config files produce matching predicted and downloaded file paths.
- Source download cutoffs, indexing cutoffs and retention remain separate rules. A source download cutoff excludes publications before its configured date; combining it with `--datebefore` can leave no eligible dates. Review [Retention and protection](Retention-and-protection) when combining filters.
- To remove a scoped option, edit the file, empty it or delete it. This affects later download attempts. In 2026.11.2, a download rejected by a yt-dlp filter is recorded as a permanent failure rather than repeatedly retried. After correcting the filter, use **Force Retry** for an affected item; see [Download recovery](Download-recovery).
- Custom yt-dlp options can conflict with the arguments Pinchflat-ngx uses to track downloads. Keep changes focused and remove the custom option first when troubleshooting unexpected behavior.

For the inherited file format and precedence rules, see the [upstream custom yt-dlp options guide](https://github.com/kieraneglin/pinchflat/wiki/%5BAdvanced%5D-Custom-yt%E2%80%90dlp-options#scoped-configs).

<a id="upcoming-scoped-yt-dlp-options-ui"></a>

<a id="in-app-scoped-options-editor-upcoming-in-next-release"></a>

### In-app scoped options editor

Merged to `dev` in [PR #209](https://github.com/TheBadFella/Pinchflat-NGX/pull/209) for the next release.

In addition to manual file editing on disk, custom yt-dlp options can be managed directly in the Pinchflat-ngx interface:
- **Media Profiles**: Open **Media Profiles > Edit > Advanced** to configure profile-scoped options.
- **Sources**: Open **Sources > Edit > Advanced** to configure source-scoped options.
- **Media Items**: Open any video edit page to set item-scoped options, or provide options directly in the Browse intake dialogs (**Paste URL** and **Video details** modal).
- **Inheritance indicators**: The editor displays active status badges for inherited parent scopes (Base, Profile, and Source) without modifying parent files.
- **Limits and concurrency protection**: Input is bounded to 64,000 bytes per file. Saves use atomic replacement with concurrent-edit collision detection (`:stale_conflict`), preserving submitted drafts in the view so edits are not lost. Options submitted during intake are buffered durably in `media_item_option_handoffs` across application restarts until the media item record is persisted.

<a id="library-thumbnails-upcoming"></a>

## Library thumbnails

**Available in 2026.11.3, merged in [PR #211](https://github.com/TheBadFella/Pinchflat-NGX/pull/211), commit [`7367896`](https://github.com/TheBadFella/Pinchflat-NGX/commit/73678960d5fd89e3e3a803345c3f142c0ef40fdc). Not included in stable 2026.11.2.**

Home history and source media lists show local video artwork in 16:9 frames in their card and table layouts. To save artwork for future downloads, enable **Download Thumbnail** on the media profile. Existing items display their saved thumbnail when one is available; changing the profile setting does not backfill missing images just by opening the library.

**Available in 2026.12.0, [PR #358](https://github.com/TheBadFella/Pinchflat-NGX/pull/358) for [issue #356](https://github.com/TheBadFella/Pinchflat-NGX/issues/356):** downloaded videos also show artwork when **Download Thumbnail** is off, for example with only **Embed Thumbnail** on. Every completed download keeps an internal copy of its thumbnail with the video's metadata under `/config`, and the library uses that copy when no thumbnail file is saved beside the video. Existing downloads show it without being downloaded again when that copy was saved; if the thumbnail fetch failed at download time, the placeholder remains. Nothing is read from or written to the video file or its folder. Videos that have not been downloaded still show the placeholder. On 2026.11.3, enable **Download Thumbnail** to see library artwork.

An item with no saved thumbnail, or a thumbnail file that cannot be loaded, shows a film-icon placeholder. Browsing does not fetch replacement artwork from YouTube. Sorting or paging should keep each image and its fallback associated with the correct video. These display changes do not start downloads or modify media files.

<a id="default-media-profile-upcoming"></a>

## Default media profile

**Available in 2026.11.3, [PR #331](https://github.com/TheBadFella/Pinchflat-NGX/pull/331) for [issue #324](https://github.com/TheBadFella/Pinchflat-NGX/issues/324). Not included in stable 2026.11.2.**

Set one media profile as your default so new sources and intake flows preselect it automatically:

- **When creating a profile:** check **Make this my default media profile** on **Media Profiles > New Media Profile**.
- **For an existing profile:** on the **Media Profiles** list or a profile's actions menu, choose **Set as Default**. On the list, the current default shows a **Default** badge and a disabled **Current default** button in place of **Set as Default**.

Once set, the default profile is preselected in **Sources > New Source**, **Browse** (including **Paste URL**), **Sources > Import Sources**, **Channel Discovery** (which opens New Source), and quick-add links when no explicit profile is specified in the URL. You can still pick another profile before saving. Profiles pending deletion are excluded from **New Source** selection; if no default is set or the default is pending deletion, Pinchflat-ngx falls back to the first available profile.

**Fixed on `dev` in [PR #338](https://github.com/TheBadFella/Pinchflat-NGX/pull/338), for [issue #324](https://github.com/TheBadFella/Pinchflat-NGX/issues/324):** the first `dev` build with this feature left **Import Sources** blank and kept **Set as Default** on every profile, without the **Default** badge. `dev` builds from commit `c1c8768` onward fix both.

## Available controls

- Upload, paste, and inspect the shared `cookies.txt` file in Settings.
- Test a YouTube API key before using it for indexing.
- Distinguish unavailable, removed, ignored, filtered, and policy-blocked media.
- Review failed downloads and retry one item or a group.
- Keep a durable prevention or error reason: manual, policy, or error, plus whether a failure is transient or permanent.
- Use **Retry Now** for transient failures. **Force Retry** can attempt a permanent failure. On Home > Failed, filter by All, Transient, or Permanent failures.
- Treat YouTube rate limits and similar bot-challenge responses as transient, not as a permanent download block.
- Select stable, nightly, frozen-nightly, fallback, or pinned yt-dlp update policies.
- Maintain global extra yt-dlp options through Settings, or use [scoped config files](#custom-yt-dlp-options-for-a-profile-source-or-video) for one profile, source or video.
- Configure source-specific cookie behavior where authentication requirements differ. **Settings > Default Cookie Behavior for New Sources** applies to New Source, Browse and, from 2026.12.0 ([PR #437](https://github.com/TheBadFella/Pinchflat-NGX/pull/437)), Import Sources and API-created sources that don't set one. The same PR adds a [Cookie Behaviour bulk action](Bulk-source-management#click-twice-confirmation).
- Use media profiles for format, naming, subtitles, SponsorBlock, and related download choices. **Available in 2026.11.3 ([PR #305](https://github.com/TheBadFella/Pinchflat-NGX/pull/305), issue #286):** individual sources can override or disable the media profile's SponsorBlock categories without duplicating profiles. See [SponsorBlock overrides in Source settings](Source-settings#sponsorblock-overrides-upcoming). **Also in 2026.11.3 ([PR #331](https://github.com/TheBadFella/Pinchflat-NGX/pull/331), issue #324):** set a [default media profile](#default-media-profile-upcoming) so **New Source**, **Browse**, and subscription imports preselect it automatically.
- Preserve structured error text and queue state for diagnostics and retry workflows.
- Optionally complete downloads on local disk, then transfer finished files to the media library. See `DOWNLOAD_STAGING_PATH` in [Environment Variables](Environment-Variables).
- Optionally send yt-dlp through a bgutil-compatible PO-token provider. See `POT_PROVIDER_URL` in [Environment Variables](Environment-Variables) and [Diagnostics](Diagnostics).

<a id="keep-audio-and-video-in-sync-after-a-sponsorblock-cut-upcoming"></a>

## Keep audio and video in sync after a SponsorBlock cut

**Available in 2026.12.0** ([PR #482](https://github.com/TheBadFella/Pinchflat-NGX/pull/482)).

If a downloaded MP4 falls out of sync where a SponsorBlock segment was removed, open **Media Profiles > Edit > SponsorBlock Options** and turn on **Accurate SponsorBlock cuts** ([#467](https://github.com/TheBadFella/Pinchflat-NGX/issues/467)). Keep **Media Container** blank for MP4 or set it to `mp4`, and choose the categories to remove. Sources can still override the profile's removal categories. [SponsorBlock source settings](Source-settings#sponsorblock-overrides-upcoming)

When yt-dlp removes a segment, FFmpeg drops frames outside the kept sections and re-encodes the MP4 to H.264 and AAC. This can take considerably longer at 4K. Profiles start with the setting off. For an affected download, save the profile, open the video and choose **Actions > Force Download**. Wait for the download to finish, then play across the cut. If you prefer to keep the original encoding and still be able to skip a segment, choose **Mark These Segments as Chapters** for that category instead.

<a id="upcoming-preserve-uploaded-youtube-cookies"></a>

## Preserve uploaded YouTube cookies

The cookie isolation fix in [PR #180](https://github.com/TheBadFella/Pinchflat-NGX/pull/180), reported in [issue #178](https://github.com/TheBadFella/Pinchflat-NGX/issues/178), ships in **2026.11.0**. It is not included in **2026.10.20**.

Cookie-using indexing, metadata and download commands use a private temporary copy of the uploaded `cookies.txt` file. Changes yt-dlp makes to that copy are discarded when the command finishes, including failed commands. Concurrent jobs use separate copies. The authenticated cookie-health check also uses its temporary copy.

If an earlier run removed login cookies from the shared file, upload fresh cookies in **Settings > Cookies** after upgrading, then retry the failed item. The fix preserves the uploaded file; it cannot restore cookies already lost or prevent YouTube from rejecting or expiring an account session. Keep the source's Cookie Behaviour enabled as needed. **When Needed** uses cookies for indexing and authentication-error recovery; **All Operations** also uses them for metadata and the initial download attempt.

Starting in **2026.12.1**, Pinchflat-ngx checks the shared cookie file when you upload or paste it. If the import fails, the previous file stays in place. Export a fresh Netscape `cookies.txt` file from your browser and try again.

Cookie snapshots are deleted after use. These guarantees cover the shared file managed in Settings; a cookie path supplied through custom yt-dlp configuration remains under your control. Never attach cookie files or their values to an issue.

<a id="upcoming-authenticated-thumbnail-recovery"></a>

## Authenticated thumbnail recovery

The thumbnail retry fix in [PR #184](https://github.com/TheBadFella/Pinchflat-NGX/pull/184) addresses [issue #183](https://github.com/TheBadFella/Pinchflat-NGX/issues/183). It ships in **2026.11.0** and is not included in **2026.10.20**. That release can download age-restricted media with cookies, then fail to record completion because the separate internal thumbnail request runs without cookies. The changeset error handling already on `master` through [PR #173](https://github.com/TheBadFella/Pinchflat-NGX/pull/173) avoids the unhandled crash; thumbnail authentication recovery completes the remaining fix. Both parts will be in the next release.

With **Cookie Behaviour > When Needed**, the internal thumbnail request still starts without cookies. An authentication error allows one retry with cookies when the selected player client supports them. **Disabled** never enables cookies, and **All Operations** uses them on the initial thumbnail request. An unsuccessful authenticated retry still leaves the download incomplete; valid cookies and access to the video are required. This internal thumbnail is fetched even when the media profile's downloadable artwork is disabled.

After upgrading, retry the affected item and check that its download completes and the media is playable. Do not delete files already transferred into the library just to retry. On **2026.10.20**, **All Operations** can avoid the unauthenticated thumbnail request when the selected client supports cookies; switching this setting sends cookies on other supported operations too. See [download recovery](Download-recovery#fix-the-cause-then-retry).

## Staging and worker configuration

Environment variables override saved worker limits while set. Leave them unset when you want to control workers through Settings. See [Environment variables](Environment-Variables#worker-concurrency).

With staging unset, initial downloads write directly to the media library. Replacements of existing files are staged separately to keep the old file playable; see [replacement safety](Download-recovery#replace-a-downloaded-file-safely).

## Watch newly downloaded videos

**Available in 2026.11.0:** [PR #173](https://github.com/TheBadFella/Pinchflat-NGX/pull/173) adds the watch-window behavior below. **2026.10.20** does not include it.

**Media Profiles > Edit > Watch window (days)** accepts `0` (disabled, the default) or `1` to `365`. Sources can inherit or override it. Watches start at the first completed local download, independently of publication date, retention and SponsorBlock. Suspected changes can block replacement, and the first completed original is preserved before an eligible replacement. See [Watch downloaded videos](Watch-downloaded-videos).

## Related guides

- [Source settings](Source-settings) for locks, posters, player clients and availability.
- [Retention and protection](Retention-and-protection) for independent cutoff and age-based cleanup.
- [Notifications](Notifications) for Apprise and optional video titles.
- [All feature guides](Pinchflat-ngx-Features).

## Separate output paths for YouTube Shorts

Available in **2026.10.20** via [#153](https://github.com/TheBadFella/Pinchflat-NGX/pull/153).

On a Media Profile, set **Shorts output path template (optional)** to place Shorts separately, for example `/{{ source_custom_name }}/Shorts/{{ title }} [{{ id }}].{{ ext }}`. Non-blank templates must end with `.{{ ext }}` (the existing yt-dlp `%(ext)s` syntax is also accepted).

For a Short, Pinchflat-ngx uses the source's **Shorts output path template override (optional)** first, then the Media Profile's Shorts template. If both are blank, it uses the source's primary output template override or the profile's primary template. Items not marked as Shorts keep their primary template. The source folder still prefixes the selected path.

Changing a template affects future downloads and path predictions. Saving it does not move existing downloads; use reconciliation to preview the proposed moves before applying them. A later forced re-download or automatic quality upgrade also uses the new template. After a successful replacement, the existing cleanup removes the old file, so existing downloads can change directories without a reconciliation run.

Channel posters and NFO files continue using the primary series root.

Channel indexing uses the selected tab to identify Shorts, regular videos and streams. Mixed playlists and fast indexing retain the existing URL and duration/aspect-ratio detection; short vertical regular videos can still be misclassified and follow the Shorts path. Downloads retain the indexed content type used to select their output path; later indexing can revise the classification. Channel-tab classification also drives the existing Shorts include/exclude rules, even when the new template fields are blank.

Channel tabs keep compact metadata and need no extra path-rendering process. Mixed playlists and fast indexing render each Short's predicted path once from fetched metadata, using the profile's quality/audio options and without another YouTube request. The streaming reader leaves that prediction empty until final processing.

Mixed sources with different Shorts templates still collect full metadata so arbitrary yt-dlp template fields work; channel tabs keep the original compact output. If that local render fails, the prediction is left empty and logged; the download still selects its template from the item's content type.

<a id="playlist-index-padding-upcoming"></a>

<a id="pad-playlist-numbers-to-more-digits-upcoming"></a>

## Pad playlist numbers to more digits

**Available in 2026.11.3, merged in [PR #253](https://github.com/TheBadFella/Pinchflat-NGX/pull/253), commit [`6dfc875`](https://github.com/TheBadFella/Pinchflat-NGX/commit/6dfc8757c8f767bce18c92394ac3f18d14ffeac6), for [issue #248](https://github.com/TheBadFella/Pinchflat-NGX/issues/248). Not included in stable 2026.11.2.**

`{{ media_playlist_index }}` is the item's position in the playlist, saved when the source is indexed. It is padded to two digits, so the third video becomes `03`. Add `:N` to choose another width from 1 to 6:

| Template | Position 3 | Position 120 |
| --- | --- | --- |
| `{{ media_playlist_index }} - {{ title }}.{{ ext }}` | `03 - Title.mp4` | `120 - Title.mp4` |
| `{{ media_playlist_index:3 }} - {{ title }}.{{ ext }}` | `003 - Title.mp4` | `120 - Title.mp4` |

Numbers longer than the width are never cut short. `{{ media_upload_date_index }}` accepts the same `:N` width, and so do the upcoming [title episode variables](#title-episode-numbers-upcoming). Other variables do not, and the Media Profile or Source form rejects a template that sets a width on them, uses a width outside 1 to 6, or has a `{{ }}` variable it can't read. Aliases such as `{{ static_season__episode_by_index }}` keep their two-digit numbers.

yt-dlp's own `%(playlist_index)03d` does not work here because Pinchflat-ngx downloads each video by its own URL, so yt-dlp has no playlist position. Use it only for playlists whose order does not change. Avoid it for channels, where positions shift as new videos are posted.

Changing the width affects later downloads only. Existing files keep their names until reconciliation applies the new paths, or a forced re-download or quality upgrade replaces them.

<a id="title-episode-numbers-upcoming"></a>

## Name episodes from numbers in video titles

**Available in 2026.12.0, [PR #391](https://github.com/TheBadFella/Pinchflat-NGX/pull/391), commit [`4cdacb8`](https://github.com/TheBadFella/Pinchflat-NGX/commit/4cdacb864151e2b274abb4d00264f8c31c476cfa).**

Some shows put the real episode number in the video title, for example `My Show - Episode 2301 - Full Episode`. Two template variables use that number instead of the upload date:

- `{{ title_episode }}` is the episode number found in the title. If the original title has none, the [translated title](Source-settings#translated-titles-upcoming) is checked.
- `{{ title_episode_season }}` is the first episode number of the season block that episode falls in. Blocks are 100 episodes unless the source sets another size, so episodes 2301 to 2400 give `2300`.

Both are padded to two digits and accept a `:N` width from 1 to 6, like `{{ media_playlist_index }}`. Nothing changes for a profile or source that does not use them.

With the template

```text
{{ series_root }}/Season {{ title_episode_season }}/S{{ title_episode_season }}E{{ title_episode }} - {{ title }}.{{ ext }}
```

| Video title | Path inside the source folder |
| --- | --- |
| `... - Episode 2301 - Full Episode` | `Season 2300/S2300E2301 - ... - Episode 2301 - Full Episode.mp4` |
| `... Ep 2400` | `Season 2300/S2300E2400 - ....mp4` |
| `... Ep 2401` | `Season 2400/S2400E2401 - ....mp4` |
| `Promo - Coming soon`, published 9 March 2021 | `Season 2021/S2021E0309 - Promo - Coming soon.mp4` |

The thumbnail and NFO file get the same name, and the NFO contains `<season>2300</season>` and `<episode>2301</episode>`. When a title has no episode number, the season is the publication year and the episode is the publication month and day, the same numbers as `{{ season_by_year__episode_by_date }}`. A `:N` width does not change these date numbers. To skip such videos instead, use the source's title filter.

Episodes 1 to 100 fall in season `00`. Plex and Kodi treat season 0 as Specials.

### Which numbers are recognised

The built-in pattern finds the first number after `Episode` or `Ep`, ignoring case, for example `Episode 2301`, `Ep. 2301`, `EP: 42`, `Episode - 42` and `Episode No. 2301`. In `Ep 2301 & 2302` it uses 2301. Words that only contain `ep`, such as `Epic 2` or `Deep 5`, do not count. `Debut EP 2024` does count, so set a custom pattern for sources where that matters.

On the source's edit form, under **Output path template overrides**:

- **Episode number regex (optional)** replaces the built-in pattern for this source. It is a PCRE regular expression and ignores case. If it has a group named `episode`, such as `Part\s+(?<episode>\d+)`, that group is used. Otherwise the first capture group is used, or the whole match if there are no groups. The first run of digits in it becomes the number, so `0042` gives 42. The form rejects a pattern that cannot be compiled.
- **Season block size (optional)** sets how many episodes each season holds, from 1 to 100000. Blank means 100. With 1000, episode 2301 is in season 2000.

These two settings are also available as `episode_number_regex` and `episode_season_block_size` in the source API.

### Keep filenames unique

Keep `{{ title }}` or `{{ id }}` in the filename. If two videos in a source have the same episode number and the filename has neither, the second download replaces the first file and both videos point at it. Reconciliation reports such paths as collisions.

### Existing downloads

Changing the template, the pattern or the block size affects later downloads only. To rename and move existing files with their thumbnails, NFO files and subtitles, run reconciliation and review its preview before applying it. If YouTube later changes a title and removes the episode number, reconciliation proposes moving that video to its date-based path.

<a id="upcoming-restrict-filenames-template-text"></a>

<a id="restrict-filenames-and-template-text-upcoming"></a>

## Restrict Filenames and template text

**Available in 2026.11.3, merged in [PR #279](https://github.com/TheBadFella/Pinchflat-NGX/pull/279), commit [`83a224e`](https://github.com/TheBadFella/Pinchflat-NGX/commit/83a224eace8ce493baab7f426c40632e96a5392c), with the change from [@Asinin3](https://github.com/Asinin3) in [PR #277](https://github.com/TheBadFella/Pinchflat-NGX/pull/277), for [issue #273](https://github.com/TheBadFella/Pinchflat-NGX/issues/273). Not included in stable 2026.11.2.**

**Restrict Filenames** (Settings, Extractor) now also applies to the text in the filename part of an output path template, the part after the last `/`. Before, only the values yt-dlp fills in, such as the title, were restricted, so text you typed around them kept its spaces and symbols.

With the template `/{{ source_custom_name }}/{{ upload_yyyy_mm_dd }} - {{ title }}.{{ ext }}` and a source named `My Channel`:

| Restrict Filenames | Result |
| --- | --- |
| Off | `My Channel/2026-11-20 - Video Title.mkv` |
| On, stable 2026.11.2 | `My Channel/2026-11-20 - Video_Title.mkv` |
| On, 2026.11.3 | `My Channel/2026-11-20_-_Video_Title.mkv` |

- Folder names stay exactly as you typed them, in both modes. This includes `{{ source_custom_name }}`, `{{ source_collection_name }}` and the `Season 2026/` folders from the season aliases. Fields yt-dlp fills in, such as `{{ channel }}`, are still restricted by yt-dlp wherever they appear, as before.
- In the filename, accented Latin letters lose their accents (`Café` becomes `Cafe`), while letters and digits with no ASCII form, such as Cyrillic, Greek or CJK, are kept as typed. This matters for `{{ translated_title }}`, which is inserted as text.
- With Restrict Filenames off, only characters Windows can't use (`<>:"|?*`) typed into the filename part are replaced with `_`.

**After upgrading,** with Restrict Filenames on, filenames that contain template text change, for example `2026-11-20 - Video_Title.mkv` becomes `2026-11-20_-_Video_Title.mkv`. Folders don't change. New downloads, thumbnails and NFO files use the new names. Existing files keep their old names until reconciliation applies the new paths, or a forced re-download or quality upgrade replaces them. Preview the moves in reconciliation first if your media server tracks files by name.

## Related guides

- [Source settings](Source-settings) for locks, posters, player clients and availability.
- [Retention and protection](Retention-and-protection) for independent cutoff and age-based cleanup.
- [Notifications](Notifications) for Apprise and optional video titles.
- [All feature guides](Pinchflat-ngx-Features).

<a id="upcoming-yt-dlp-plugins"></a>

## Yt-dlp plugins

Available in **2026.11.0**. Added by [PR #179](https://github.com/TheBadFella/Pinchflat-NGX/pull/179). See [yt-dlp plugins](yt-dlp-plugins) for installation, global per-plugin options, security limits and recovery.

<a id="fast-indexing-cookie-recovery-upcoming"></a>

## Fast indexing cookie recovery

**Available in 2026.11.3, not included in 2026.11.2:** [PR #217](https://github.com/TheBadFella/Pinchflat-NGX/pull/217), reported in [issue #215](https://github.com/TheBadFella/Pinchflat-NGX/issues/215).

Fast Indexing can discover a video through RSS or the YouTube API but still need yt-dlp to fetch its details before adding it to the source. With **Cookie Behaviour > When Needed**, that metadata request starts without cookies. A recognized sign-in or members-only error now allows one retry with cookies when the selected player client supports them. A successful retry adds the video and queues its download if the source and profile allow it. This works with source artwork disabled too.

**Disabled** never enables cookies. **All Operations** sends cookies on the first request. Other errors do not trigger this retry, and an unsuccessful authenticated retry still leaves the video unindexed. Check the logs for the metadata error; a completed fast-indexing job alone does not prove that every discovered video was added. Valid cookies and permission to access the video are still required.

After installing the development image, set the affected source back to **When Needed** and wait for the next fast check. Confirm that the video appears in the source's **Videos** tab and that its download completes. On stable **2026.11.2**, **All Operations** is the workaround for this specific failure; it also sends cookies on other supported operations.

<a id="upcoming-ordered-codec-preferences"></a>

<a id="ordered-video-and-audio-codec-preferences-upcoming"></a>

## Ordered video and audio codec preferences

**Available in 2026.11.3, merged in [PR #232](https://github.com/TheBadFella/Pinchflat-NGX/pull/232), commit [`cacc589`](https://github.com/TheBadFella/Pinchflat-NGX/commit/cacc589bf7a6209262e1f7e2ee811d8a11280cb2), with the list editor reworked in [PR #249](https://github.com/TheBadFella/Pinchflat-NGX/pull/249), commit [`e9f2908`](https://github.com/TheBadFella/Pinchflat-NGX/commit/e9f2908026a802901fecb415fd483ccb46d92369), and the drag preview added in [PR #263](https://github.com/TheBadFella/Pinchflat-NGX/pull/263). Not included in stable 2026.11.2.** This addresses [issue #224](https://github.com/TheBadFella/Pinchflat-NGX/issues/224).

Pinchflat-ngx supports ordered codec preferences for video and audio streams via **Settings > Codec Options**. Rather than choosing only a single preferred codec or accepting hardcoded defaults, you can define an ordered priority list for video codecs and audio codecs.

### Set the order

Each list shows every supported codec once:

1. Tick the codecs you want Pinchflat-ngx to prefer. Ticked codecs are tried from the top down and are numbered 1, 2, 3 in that order.
2. Reorder rows by dragging the handle on the left with a mouse, or with the up and down arrows on the right. Rows slide aside while you drag to show where the codec will land. The arrows also work from the keyboard and on touch screens.
3. Save your changes. Builds with the [floating save card](#upcoming-settings-save-controls) use **Save changes**.

Unticked codecs are listed below in yt-dlp's own order and are not part of the preference. **Reset to yt-dlp order** unticks every codec in that list, which leaves the stream's codec choice to yt-dlp (see *Cleared / empty lists* below). A list holds at most nine codecs, enough to tick every audio codec.

### Format selection behavior and precedence

- **Resolution priority preserved**: Selected resolution still takes precedence over codec preferences. yt-dlp first narrows candidate streams by resolution bounds (such as 1080p), and codec ordering is applied within that resolution tier.
- **Ordered list evaluation**: When multiple codecs are specified (for example, Video: `vp9, avc, av1`), the bundled yt-dlp plugin (`PinchflatNgxCodecOrderPP`) prioritizes formats matching the first codec in the list, then falls back to the second, and so on.
- **Single vs. multi-entry lists**:
  - Single-entry preferences (e.g. Video: `avc`, Audio: `m4a`) pass that preference directly through the plugin, ensuring your explicit choice is honored even when yt-dlp's default codec weighting would prefer another codec (such as Opus over AAC).
  - Multi-entry preferences pass the full priority list to the plugin to sort candidates accordingly.
- **Cleared / empty lists**: Clearing either list leaves that stream's codec selection entirely to yt-dlp's native sorting defaults without forcing a fallback codec. For example, clearing Video while ordering Audio sorts video according to yt-dlp defaults (such as AV1/VP9) while applying your custom audio order.
- **Supported codecs and aliases**: Supported video codecs are `avc` (h264), `vp9`, `av1`, `hevc` (h265), `vp8` and `mp4v` (h263). Supported audio codecs are `m4a` (aac), `opus`, `vorbis` (ogg), `mp3`, `flac`, `wav` (aiff), `ac3` (dts), `eac3` and `ac4`. Aliases such as `aiff` automatically canonicalize to `wav` to maintain compatibility with validation and yt-dlp.

<a id="per-profile-codec-preferences-upcoming"></a>

### Per-profile codec preferences

**Available in 2026.12.0, [PR #412](https://github.com/TheBadFella/Pinchflat-NGX/pull/412), merged into `dev` as [`fad1a7d`](https://github.com/TheBadFella/Pinchflat-NGX/commit/fad1a7de931e8a572ac6dcdbe2b7191544c7941c).** This addresses part of [issue #388](https://github.com/TheBadFella/Pinchflat-NGX/issues/388).

A media profile can use its own codec order instead of the one in Settings:

1. Open the profile's **Edit** form and go to **Quality Options**.
2. Turn on **Set codec preferences for this profile**. The video and audio lists appear, prefilled with the current order from Settings.
3. Change either list, then save the profile.

The lists then apply to every source that uses the profile, for new downloads and resolution upgrades. Already downloaded files are not changed; use [Upgrade Video Quality](Download-recovery#upgrade-video-quality) or a redownload to replace them.

- With the switch off, the profile follows **Settings > Codec Options**. Existing profiles start this way after upgrading.
- An empty list on the profile follows Settings for that stream only. For example, set only the audio list to keep the global video order.
- Turning the switch off and saving clears both profile lists.
- The codec-order plugin check also runs when only a profile asks for more than one codec.
- In the API, media profiles have `video_codec_preference` and `audio_codec_preference` as comma-separated strings; `null` follows Settings.

### Settings storage and upgrade/downgrade behavior

- Preferences are stored in the existing `settings` table as comma-separated multi-value strings in the `preferred_video_codec` and `preferred_audio_codec` columns (for example, `"vp9,avc,av1"`).
- Existing installations with single-codec values (like `"avc"` or `"m4a"`) seamlessly upgrade to single-item ordered lists without requiring schema migrations.
- If downgrading to a version without ordered codec preferences, the older application may read the comma-separated string as a literal single codec name unless reset in Settings.

### Plugin failure and transient recovery

- Pinchflat-ngx bundles the `pinchflat_ngx_codec_order` plugin inside the application image and validates plugin availability via preflight checks before invoking yt-dlp with ordered preferences.
- If the plugin is missing, unloaded, or reports a postprocessor error at runtime, the download attempt fails with an actionable diagnostic message and enters a transient snooze state (retrying after 60 seconds) rather than marking the media permanently failed or getting stuck in an immediate rapid retry loop.
- Once the container image or plugin environment is restored, the next retry automatically proceeds.

<a id="prefer-hdr-upcoming"></a>

## Prefer HDR on media profiles

**Upcoming on `dev` ([PR #496](https://github.com/TheBadFella/Pinchflat-NGX/pull/496), commit [`e955a6b1`](https://github.com/TheBadFella/Pinchflat-NGX/commit/e955a6b1), [#489](https://github.com/TheBadFella/Pinchflat-NGX/issues/489)). Not yet in a stable release.**

Open **Media Profiles > Edit** and enable **Prefer HDR** (off by default) to prefer HDR streams ahead of codec preferences at the selected resolution.

When enabled, `QualityOptionBuilder` places `hdr` right after `res:` in `format_sort`. When ordered codec preferences are active (for example, `h264,vp9,av1`), `CodecOrderPP` receives `hdr=1` and moves yt-dlp's native `hdr` rank ahead of video and audio codec ranks so HDR streams win even on H.264-first profiles while preserving yt-dlp's HDR hierarchy (`DV > HDR12 > HDR10+ > HDR10 > HLG > SDR`).

Caveats:
- With empty codec preferences, enabling **Prefer HDR** emits `res:<height>,hdr` so the configured resolution cap is preserved.
- Plain `hdr` sorts ahead of `fps` (so 30fps HDR can beat 60fps SDR) and ranks Dolby Vision first.

<a id="thumbnail-format-upcoming"></a>

## Thumbnail format on media profiles

**Upcoming on `dev` ([PR #495](https://github.com/TheBadFella/Pinchflat-NGX/pull/495), commit [`eee22579`](https://github.com/TheBadFella/Pinchflat-NGX/commit/eee22579), [#491](https://github.com/TheBadFella/Pinchflat-NGX/issues/491)). Not yet in a stable release.**

Open **Media Profiles > Edit** and choose **Thumbnail Format** (`thumbnail_format` in the API):

- **JPEG** (default): converts thumbnails to JPEG, matching previous behavior.
- **WebP**: converts thumbnails to WebP.
- **Native**: keeps the image format downloaded by yt-dlp without conversion.

This setting applies to downloaded sidecar thumbnails, embedded thumbnails, and internal metadata thumbnails. Source artwork remains JPEG.

Caveats:
- yt-dlp may still convert WebP to PNG when embedding thumbnails in MP4 files, while keeping the `.webp` sidecar.
- Changing a profile's format affects future downloads and reconciliation backfills only; existing thumbnail files are not deleted or replaced automatically.
- Podcast feeds serve the stored thumbnail file directly, and some podcast clients reject WebP artwork.
- Media Watch treats `thumbnail.jpg`, `thumbnail.jpeg`, `thumbnail.png`, and `thumbnail.webp` in an item's metadata directory as generated files.

<a id="subtitle-availability-upcoming"></a>

## Subtitle availability tracking and per-video toggle

**Upcoming on `dev` ([PR #498](https://github.com/TheBadFella/Pinchflat-NGX/pull/498), commit [`8c271b4b`](https://github.com/TheBadFella/Pinchflat-NGX/commit/8c271b4b), [#475](https://github.com/TheBadFella/Pinchflat-NGX/issues/475)). Not yet in a stable release.**

Pinchflat tracks remote subtitle availability per video against the media profile subtitle preferences (`download_subs`, `download_auto_subs`, `sub_langs`) during reconciliation backfills:

- **Available**: matching subtitle files were written.
- **No matching subtitles** (`none_matching`): yt-dlp exited cleanly without matching subtitle files for the current preferences.
- **Unknown**: the check failed (for example, network or auth error), so temporary failures are not treated as confirmed unavailability.

Reconciliation skips remote subtitle backfill when:
- **Disable Subtitle Fetching** is enabled on the video (available in the video edit form; also omits subtitle download options on future downloads of that video),
- the source is archived,
- the video is marked permanently unavailable, or
- the last check confirmed `none_matching` for the current subtitle preferences within the 30-day default recheck window.

Changing the media profile subtitle preferences invalidates the stored fingerprint so the video is eligible to be checked again. Existing local subtitle files are preserved.
