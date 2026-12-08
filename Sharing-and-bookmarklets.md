# Share video URLs with bookmarklets and scoped tokens

Available since **2026.10.19**. Bookmarklets open a video URL for review in your signed-in browser. Scoped share tokens let an external shortcut or tool submit a single video using one fixed media profile.

These are two separate flows: the bookmarklet does not need a share token, and the token API submits download work without an interactive review screen.

<a id="share-from-android-upcoming"></a>

## Share from Android

**Upcoming in the next stable release, [PR #433](https://github.com/TheBadFella/Pinchflat-NGX/pull/433), contributed by [@Asinin3](https://github.com/Asinin3). Not included in stable 2026.11.3.**

Install Pinchflat-ngx as a web app to add it to Android's share sheet. This opens **New Source** for review; sharing a link does not save a source or start a download.

1. Open your Pinchflat-ngx instance over HTTPS in a browser that supports Android web app share targets, such as Chrome, Edge or Samsung Internet.
2. Sign in if required, then use the browser's **Install app** or **Add to Home screen** option to install the web app. The wording varies by browser. A home screen shortcut alone does not register a share target.
3. In YouTube or another app, share a video, playlist or channel link and choose **Pinchflat-ngx**. Android may put it under **More** in the share sheet.
4. Sign in to Pinchflat-ngx if required. Review the prefilled URL, source type and name in **New Source**, choose the media profile and other settings, then choose **Save source**.

YouTube video, Shorts and live links are normalized to a watch URL. Shareable playlists and channel links preselect the matching source type. If the sending app includes a title, it supplies the source name; otherwise the form's existing URL lookup can fill it in. Members-only downloads start disabled in the shared form. Enable them explicitly and configure cookies when needed.

Other website links are passed to the form for its usual detection; sharing does not guarantee that a site is supported. YouTube mixes, Watch Later and Liked Videos links do not preselect Playlist as their source type. They still go through the form's normal inspection and access rules.

The web app needs network access. It does not cache media or provide offline browsing. It uses the instance's existing browser sign-in and does not need a scoped share token. Installing the app adds public manifest and service-worker endpoints containing no instance data; the share entry point remains protected by the normal browser authentication.

If Pinchflat-ngx does not appear in the share sheet, check that you installed the web app rather than a shortcut and that the browser supports share targets. Chrome on Android may offer only a shortcut on devices without Google Play services. Firefox and iOS do not support this Android share-target flow. Use the bookmarklet instead, or an iOS Shortcut calling the [scoped token API](#create-a-scoped-token); that API accepts individual YouTube videos, not channels or playlists.

## Use the bookmarklet

1. Open **Settings > API & Access** and find the bookmarklet section.
2. Save the provided bookmarklet to your browser's bookmarks bar.
3. Open a YouTube video and activate that bookmark.
4. Sign in to Pinchflat-ngx if required. Review the video and profile in Browse, then explicitly submit the download.

Opening the bookmarklet alone does not enqueue a download. It uses the configured External Base URL when present, otherwise the current application origin/path. If it opens the wrong address, correct External Base URL and copy the bookmarklet again. A browser that blocks bookmarklets or new windows may require you to paste the URL manually instead.

<a id="new-source-bookmarklet-upcoming"></a>

## New Source bookmarklet

Available on the `dev` branch ahead of the next stable release ([#241](https://github.com/TheBadFella/Pinchflat-NGX/pull/241)).

1. Open **Settings → API & Access** and find **New Source bookmarklet**.
2. Save it to your browser's bookmarks bar.
3. On a YouTube channel, playlist, or video page, run the bookmarklet to open **New Source** with `original_url` filled in.

When name or source type are omitted, Pinchflat-ngx can fill them from the URL on the server. You still complete and save the form in your signed-in browser session.

<a id="youtube-quick-add-userscript-optional"></a>

<a id="youtube-quick-add-userscript-optional-upcoming"></a>

## YouTube quick add userscript (optional)

Your instance hosts the script. Install it in your browser to open the full **New Source** form from YouTube.

Adapted by TheBadFella; contributed originally by [@Asinin3](https://github.com/Asinin3) in [discussion #227](https://github.com/TheBadFella/Pinchflat-NGX/discussions/227).

1. Install [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/).
2. Open **Settings → API & Access** on your Pinchflat-ngx instance.
3. Under **YouTube quick add userscript**, use **Install YouTube quick add** or copy the install URL (`/browser/userscripts/youtube-quick-add-source.user.js` on your **External base URL**). The hosted script does not contain credentials; set External base URL correctly before sharing the link.
4. On a YouTube watch page, select the Pinchflat button and choose **Channel** or **Video**. On a thumbnail, channel, or playlist page, use the inline button to open **New Source** with its URL, name, and type prefilled where possible.

Open the userscript manager's menu on YouTube to change **Skip upcoming streams & premieres** (on by default), **Only show thumbnail buttons on channel pages** (off by default), or **Hide buttons on Shorts** (off by default). To download members-only media, enable that setting yourself in the **New Source** form and configure cookies when needed.

<a id="upcoming-mark-added-and-close-after-save"></a>

**Available in 2026.11.3 (merged in [PR #278](https://github.com/TheBadFella/Pinchflat-NGX/pull/278), from [#268](https://github.com/TheBadFella/Pinchflat-NGX/pull/268) by [@Asinin3](https://github.com/Asinin3)):** the menu has two more options.

- **Mark sources already in Pinchflat** (on by default): buttons for a channel, playlist or video you already have as a source show a green check and the label *Already in Pinchflat*. The script reads your source list from your instance with the browser's Pinchflat sign-in and keeps it for five minutes. The first time, your userscript manager asks you to allow requests to your Pinchflat host; allow it, or the marks never appear.
- **Close Pinchflat tab after saving a source** (off by default): after you save the **New Source** form, the tab closes and you return to YouTube. It only closes tabs the script opened, and only after the new source's page loads. If saving fails, or your sign-in has expired, the tab stays open with the form or the sign-in page.

<a id="youtube-quick-add-source-status-upcoming"></a>

**Upcoming in userscript 1.5.0 ([#390](https://github.com/TheBadFella/Pinchflat-NGX/pull/390)).** With **Mark sources already in Pinchflat** enabled, click a green check to open the existing source. On channel pages, the green check stays visible on video and playlist thumbnails you’ve already added as sources.

A purple check next to a channel name means you’ve added a playlist or video from that channel. Click it to add the whole channel. On a video’s watch page, open the Pinchflat button and choose **Channel** to view an existing channel source. Use **Video** to open **New Source** when you want to add that video on its own.

<a id="youtube-channel-tab-reloads-upcoming"></a>

**Upcoming in userscript 1.5.1 ([#398](https://github.com/TheBadFella/Pinchflat-NGX/pull/398), contributed by [@Asinin3](https://github.com/Asinin3)).** The channel button also appears when you reload a channel tab or open its link directly and YouTube rewrites the address to an older custom URL, such as `/carbotanimations/videos`. The script uses the page's canonical channel ID, with the handle in the channel header as a fallback. A display name that looks like another handle does not change which channel is added.

Reinstall the script from **Settings → API & Access** after upgrading if your userscript manager does not update it automatically.

The script does not store Pinchflat credentials. YouTube layout changes may require script updates; pull requests against `extras/browser/` are welcome. For development without the hosted URL, edit `PINCHFLAT_BASE` in the repository copy under [`extras/browser/userscripts/`](https://github.com/TheBadFella/Pinchflat-NGX/tree/dev/extras/browser/userscripts).

## Create a scoped token

1. Create the intended media profile first.
2. Open **Settings > API & Access > Create New Share Token**.
3. Enter a client name and choose the **Bound Media Profile**.
4. Choose **Never** or **30 days** under **Expires after**, then choose **Create Token**.
5. Copy the secret immediately and store it in your client. It is shown only once. Dismiss the secret banner when finished.

The token cannot change the assigned profile, download format, output path or settings, and cannot force a download past normal restrictions. Treat it as a credential. The token list shows status, expiry and last use without revealing the secret again.

## Submit from a shortcut or API client

Send a JSON POST to your application's `/api/share/intake` route:

```sh
curl --request POST 'https://pinchflat.example.com/api/share/intake' \
  --header 'Authorization: Bearer YOUR_SHARE_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{"url":"https://www.youtube.com/watch?v=VIDEO_ID"}'
```

Replace the host, token and `VIDEO_ID` with your values. Include your deployment prefix when using a subpath. The example queues work when run with a valid eligible video; it is not a read-only check. Use the generated example in Settings for the current application address.

Only an individual YouTube video is accepted. Channels/playlists and profile/force overrides are rejected. The body limit is **8 KiB** and the per-token rate limit is **10 requests per minute**. A `202` response means accepted, not completed.

| Response                       | Next step                                                                        |
| ------------------------------ | -------------------------------------------------------------------------------- |
| `401`                          | Check token validity, expiry and revocation.                                     |
| `409`                          | Video is already present or queued; inspect it instead of repeating the request. |
| `413` / `415`                  | Reduce the body size / send `application/json`.                                  |
| `422`                          | Check the video URL, bound profile and reported download policy.                 |
| `429`                          | Wait according to `Retry-After` before retrying.                                 |
| `423` / `503` during migration | Complete migration review or transfer before submitting more work.               |

## Revoke access

Choose **Revoke** beside the token and confirm. New requests are rejected; already accepted downloads are not cancelled. Delete removes the token record. If you lose the secret or a profile is deleted, create a new token for a valid profile and update the client.

Scoped tokens do not authorize general management API calls. See [API access](API-access) for Basic Auth and OIDC behavior.

[All feature guides](Pinchflat-ngx-Features)

## Video names and output paths

Available in **2026.10.20** via [#155](https://github.com/TheBadFella/Pinchflat-NGX/pull/155).

Single-video intake initially creates a generated name. Indexing replaces an unchanged, unlocked generated name with the video title before queueing the first download, even with source artwork disabled. This uses metadata already fetched during indexing. Re-indexing can also resolve an existing unchanged placeholder.

Locks and edits committed during a fetch are preserved. Ordinary unlocked standalone-video names can still follow later metadata refreshes; lock a custom name to keep it fixed. Missing metadata leaves the generated name in place.

Source names used in paths are literal filename components: directory separators, reserved characters and controls become underscores, and template expressions inside names are not evaluated. Put folder nesting and expressions in the output path template. Templates escaping the media root are rejected.

Saving settings does not move existing downloads. Future downloads use the resolved name and selected output template; a later re-download or quality upgrade can relocate a file after a successful replacement. See [download recovery](Download-recovery#replace-a-downloaded-file-safely).
