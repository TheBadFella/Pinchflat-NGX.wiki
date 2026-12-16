# Browse YouTube and add videos or sources

Available since **2026.10.19**. Browse searches YouTube from Pinchflat-ngx and shows whether results are already present in your library.

## Search and download a video

1. Open **Browse** from the navigation.
2. Choose a **Media Profile**. If none exists, choose **Create Profile** first. The profile controls format, naming and related download options.
3. Enter a query and choose **Search**. Use **Videos** or **Channels** to choose the result type.
4. Open a video's details to review its metadata and library status. Use preview playback where available.
5. Choose the download action when the video is eligible. Check Home's queue/download views for progress.

Searching and previewing do not enqueue downloads. The query, result tab and media profile are retained in the page URL across reloads and reconnects. Search text is limited to 200 characters. During a new search, previous results may remain visible but inactive until the new request finishes.

Library status depends on existing copies and the selected profile. An existing, queued, prevented or unavailable item may not offer another download. Read the displayed reason rather than repeatedly submitting the same request.

## Paste one video URL

**Available in 2026.11.1 ([PR #194](https://github.com/TheBadFella/Pinchflat-NGX/pull/194)):** **Paste URL** sits beside **Search** in the search card. On **2026.11.0**, it is in the header above that card. Opening and closing the dialog preserves the typed query and selected profile. Closing an untouched dialog leaves an ongoing search running. Escape, the close button and a backdrop click return focus to **Paste URL**.

On **2026.11.3**, **Quick Download** on **Sources** opens Browse with this same dialog empty (`/browse?paste=1`). Nothing is downloaded until you resolve a URL and confirm the download, and closing the dialog leaves you on Browse. In 2026.12.0 the dialog stays on Sources.

1. Choose **Paste URL** on Browse, or **Quick Download** on Sources.
2. Select the media profile and paste a YouTube video, Short or live-stream link.
3. Choose **Resolve** and review the returned video and library status.
4. Choose the download action to submit it. Closing the dialog before submission leaves the library unchanged.

Resolve checks the URL and fetches metadata; it does not start the download. A `/browse?url=...` link, including the bookmarklet, opens this review flow. A new single-video source may be created when the confirmed download needs one. Single-video sources are indexed once, with Fast Indexing disabled.

The Paste URL dialog accepts individual videos. It does not search playlists or subscribe to a pasted channel. A video URL containing playlist parameters is handled as that individual video. Use **Sources > New Source** for a channel or playlist URL, review its profile, cutoffs and download settings, then save. See [source settings](Source-settings#source-type).

<a id="upcoming-other-websites-experimental"></a>

## Other Websites (experimental)

**Available in 2026.12.0, [PR #393](https://github.com/TheBadFella/Pinchflat-NGX/pull/393), commit [`f35cd98`](https://github.com/TheBadFella/Pinchflat-NGX/commit/f35cd98664a6dda10869c326c0073f6625fbc328), not in stable 2026.11.3.** It is the first step toward [issue #300](https://github.com/TheBadFella/Pinchflat-NGX/issues/300).

**Quick Download** on **Sources** opens the YouTube Paste URL dialog on the Sources screen. Closing it returns focus to **Quick Download** and leaves you on Sources. **Browse YouTube > Paste URL** remains available.

For a video hosted elsewhere:

1. Open **Other Websites** in the sidebar and choose a **Media Profile** from the header picker (or **Create a media profile** under the picker if none exist). The configured default is preselected when available. The profile controls quality, output paths and retention.
2. Paste an individual video URL and choose **Fetch details**. This retrieves a preview; it does not download media or create a source. Review the detected site, title, creator, duration and publication date when provided.
3. If the site requires a login, use **Cookies for this site**, which appears below the URL after a fetch (also when the fetch fails). Choose a Netscape `cookies.txt` exported from that site, choose **Save file**, then fetch the details again. In 2026.12.0 ([PR #438](https://github.com/TheBadFella/Pinchflat-NGX/pull/438)), cookies are stored per site, for example `/config/extras/cookies/vimeo.com/cookies.txt`, and replace the earlier **Use uploaded cookies** toggle. They are used only for that site's videos added on this page and never mixed with the YouTube cookies in **Settings**. netrc configuration is not available on this page.
4. Choose **Download video**, then **Open video source** to check indexing, downloads and any errors. The source also appears under **Sources > Individual videos**. Acceptance into the queue does not mean the download has finished.

The page creates a one-off source with recurring and Fast Indexing disabled. It uses the existing download workers and the selected profile's naming and storage settings. YouTube player-client and SponsorBlock options are omitted, and short portrait videos from other sites are not treated as YouTube Shorts. An already-added video links to its existing source under the selected profile instead of creating another copy; use that source's controls to retry a failed job. To download another video, paste its URL on Other Websites; the URL on an existing experimental source cannot be changed.

**Saved site cookies** lists each site with a file and when it was last updated; **Remove** deletes that site's file. A video added without cookies keeps downloading without them after you upload a file for its site; delete that source and add the video again to use the cookies. Treat a cookies file like a password. Changing the URL clears the old preview. Videos without a usable publication date can be previewed but cannot be downloaded yet. Accounts, channels and playlists are not supported by this experimental page; pasting one shows an error and nothing is added. The presence of an extractor in [yt-dlp's list](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md) does not guarantee that the site currently works.

In 2026.12.0 ([PR #396](https://github.com/TheBadFella/Pinchflat-NGX/pull/396)), choose **Share a result or report a problem** on Other Websites to [open a new GitHub issue](https://github.com/TheBadFella/Pinchflat-NGX/issues/new/choose). Include the site, app version, a public example URL, the failed step and redacted error text. Remove cookies, credentials and private URLs. PeerTube passed a live download check. Nebula and Floatplane still need authenticated testing.

## Find individually added videos

**Available in 2026.11.0 ([PR #175](https://github.com/TheBadFella/Pinchflat-NGX/pull/175), commit `d8eb133`):** Sources has separate **Channels & playlists** and **Individual videos** tabs. Version **2026.10.20** shows these sources in one list.

Open **Sources > Individual videos** to find single-video sources, including videos added with Paste URL, Browse search results, bookmarklets or share tokens. This includes sources still preparing or waiting to download. Open a source to inspect its media and download state. The existing table and poster layouts, sorting, pagination and selection actions work within the selected tab.

After Paste URL accepts a new video, choose **View in Individual videos** in the confirmation. If the video was already indexed under an existing source for the selected profile, **View video** opens that existing media page instead. Those videos stay with their channel or playlist and do not appear as separate individual-video sources.

This groups sources by their existing type; it is not a history of which button submitted a download. Existing single-video sources appear automatically. No files are moved and no downloads are restarted by changing tabs.

## Music and mobile source URLs

**Available in 2026.11.0 ([PR #177](https://github.com/TheBadFella/Pinchflat-NGX/pull/177), commit `4a1bd10`):** This change is not included in 2026.10.20. Source intake accepts `music.youtube.com` and `m.youtube.com` URLs in the source form and source API. These two hosts are changed to `www.youtube.com` before validation and inspection, and the canonical URL is saved. Existing channel, playlist and video path rules still apply; other YouTube subdomains are not added.

For an album, use its `/playlist?list=...` URL and choose **Automatic** or **Playlist**. A `/watch?v=...&list=...` URL with **Automatic** creates a single-video source. Ordinary host conversion preserves the path, query parameters and fragment; [show URL conversion](YouTube-show-URLs) still discards tracking parameters when constructing its playlist URL.

On 2026.10.20, use the equivalent `www.youtube.com` URL when creating a source. Paste URL already accepts Music and mobile video links; playlists belong in the source form. Existing Music sources can still be indexed and have unrelated settings edited. This update does not rewrite existing sources or move downloaded files. A changed source URL is inspected again, and the usual download settings apply.

URL acceptance does not bypass private-playlist access, cookies or YouTube availability restrictions. Album and mix IDs are passed through unchanged; their contents still depend on yt-dlp and YouTube. See [download settings](Download-settings) and [download recovery](Download-recovery) if inspection or processing fails.

## Subscribe to a channel from search

1. Search under **Channels** and inspect the channel preview.
2. Select the intended media profile.
3. Choose the subscription action and read the confirmation.
4. Choose **Confirm Subscription** only when the proposed behavior is what you want.

A Browse subscription monitors the channel and enables downloads. The new source has no download cutoff by default, so the initial indexing pass can make older videos eligible too. Review the source's cutoff and limits promptly if you do not want its backlog. This differs from [CSV subscription import](Import-subscriptions), which starts new channels with downloads paused.

## If a request fails

- **Provider is busy:** wait and search again; the extractor has reached its capacity.
- **No results:** try a narrower query and check that the selected result tab matches your search.
- **Source/downloads disabled or policy blocked:** inspect the existing source's settings and the video's status. Browse does not silently override those restrictions.
- **Download accepted but no file yet:** inspect the real job state and any failure guidance in [download recovery](Download-recovery).

Browse is not a signed-in YouTube session. Authentication requirements still depend on your configured cookies, availability policies and the extractor. See [download settings](Download-settings).

[All feature guides](Pinchflat-ngx-Features)

## Video names and output paths

Available in **2026.10.20** via [#155](https://github.com/TheBadFella/Pinchflat-NGX/pull/155).

Single-video intake initially creates a generated name. Indexing replaces an unchanged, unlocked generated name with the video title before queueing the first download, even with source artwork disabled. This uses metadata already fetched during indexing. Re-indexing can also resolve an existing unchanged placeholder.

Locks and edits committed during a fetch are preserved. Ordinary unlocked standalone-video names can still follow later metadata refreshes; lock a custom name to keep it fixed. Missing metadata leaves the generated name in place.

Source names used in paths are literal filename components: directory separators, reserved characters and controls become underscores, and template expressions inside names are not evaluated. Put folder nesting and expressions in the output path template. Templates escaping the media root are rejected.

Saving settings does not move existing downloads. Future downloads use the resolved name and selected output template; a later re-download or quality upgrade can relocate a file after a successful replacement. See [download recovery](Download-recovery#replace-a-downloaded-file-safely).
