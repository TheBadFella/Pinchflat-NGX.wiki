# Configure download helpers and policies

Applies to **2026.11.0**. Use this page to locate existing download settings; use [download recovery](Download-recovery) to troubleshoot a failed job.

## Choose the setting in the right place

1. In **Settings**, use **Cookies** for the shared cookie file, **Extractor** for API/concurrency controls, and **yt-dlp** for extractor update/configuration options.
2. Open the source's **Edit** form for its Cookie Behaviour, player client, availability rules and profile. Switch to Advanced editing mode if needed.
3. Save changes, then check the next indexing or download job. Provider requirements still apply; changing a setting does not grant access to restricted media.

## Available controls

- Upload, paste, and inspect the shared `cookies.txt` file in Settings.
- Test a YouTube API key before using it for indexing.
- Distinguish unavailable, removed, ignored, filtered, and policy-blocked media.
- Review failed downloads and retry one item or a group.
- Keep a durable prevention or error reason: manual, policy, or error, plus whether a failure is transient or permanent.
- Use **Retry Now** for transient failures. **Force Retry** can attempt a permanent failure. On Home > Failed, filter by All, Transient, or Permanent failures.
- Treat YouTube rate limits and similar bot-challenge responses as transient, not as a permanent download block.
- Select stable, nightly, frozen-nightly, fallback, or pinned yt-dlp update policies.
- Maintain extra yt-dlp options through Settings.
- Configure source-specific cookie behavior where authentication requirements differ.
- Use media profiles for format, naming, subtitles, SponsorBlock, and related download choices.
- Preserve structured error text and queue state for diagnostics and retry workflows.
- Optionally complete downloads on local disk, then transfer finished files to the media library. See `DOWNLOAD_STAGING_PATH` in [Environment Variables](Environment-Variables).
- Optionally send yt-dlp through a bgutil-compatible PO-token provider. See `POT_PROVIDER_URL` in [Environment Variables](Environment-Variables) and [Diagnostics](Diagnostics).

<a id="upcoming-preserve-uploaded-youtube-cookies"></a>

## Preserve uploaded YouTube cookies

The cookie isolation fix in [PR #180](https://github.com/TheBadFella/Pinchflat-NGX/pull/180), reported in [issue #178](https://github.com/TheBadFella/Pinchflat-NGX/issues/178), ships in **2026.11.0**. It is not included in **2026.10.20**.

Cookie-using indexing, metadata and download commands use a private temporary copy of the uploaded `cookies.txt` file. Changes yt-dlp makes to that copy are discarded when the command finishes, including failed commands. Concurrent jobs use separate copies. The authenticated cookie-health check also uses its temporary copy.

If an earlier run removed login cookies from the shared file, upload fresh cookies in **Settings > Cookies** after upgrading, then retry the failed item. The fix preserves the uploaded file; it cannot restore cookies already lost or prevent YouTube from rejecting or expiring an account session. Keep the source's Cookie Behaviour enabled as needed. **When Needed** uses cookies for indexing and authentication-error recovery; **All Operations** also uses them for metadata and the initial download attempt.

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

## Related guides

- [Source settings](Source-settings) for locks, posters, player clients and availability.
- [Retention and protection](Retention-and-protection) for independent cutoff and age-based cleanup.
- [Notifications](Notifications) for Apprise and optional video titles.
- [All feature guides](Pinchflat-ngx-Features).

<a id="upcoming-yt-dlp-plugins"></a>

## Yt-dlp plugins

Available in **2026.11.0**. Added by [PR #179](https://github.com/TheBadFella/Pinchflat-NGX/pull/179). See [yt-dlp plugins](yt-dlp-plugins) for installation, global per-plugin options, security limits and recovery.
