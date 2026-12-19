# Use the management API

Applies to **2026.11.0**. This release protects management API reads and writes when Basic Auth or OIDC is configured. OIDC browser login does not authorize management API calls.

## Choose the correct credentials

| Installation                                                    | Management API behavior                                                                                                      |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Both `BASIC_AUTH_USERNAME` and `BASIC_AUTH_PASSWORD` configured | Send those credentials with HTTP Basic Auth.                                                                                 |
| OIDC enabled, no Basic Auth credentials                         | Management API requests are rejected. Configure both Basic Auth variables for API clients; the browser continues using OIDC. |
| Only one Basic Auth variable configured                         | Management API access is rejected. Configure both or remove the incomplete configuration.                                    |
| Neither OIDC nor Basic Auth configured                          | The app does not require management API credentials. Network exposure still follows your deployment configuration.           |

Set credentials using your existing secret-management method, then recreate the application container. See [Environment variables](Environment-Variables) and [OIDC single sign-on](OIDC-Single-Sign-On).

## Make a read-only request

Interactive API documentation is at `/api/docs`; the specification is at `/api/spec`. Adjust the host and deployment prefix in this example:

```sh
curl --user 'YOUR_USERNAME' \
  --header 'Accept: application/json' \
  'https://pinchflat.example.com/api/media/recent_downloads?limit=10'
```

curl prompts for the password rather than putting it in the example command. Use HTTPS across untrusted networks. A successful request returns JSON; `401` means the app did not accept the supplied credentials. A browser session cookie or a scoped share token does not substitute for Basic Auth here.

## Separate routes have separate access rules

- `/healthcheck` and `/api/spec` remain public.
- `/api/share/intake` uses a profile-bound Bearer token. See [sharing and bookmarklets](Sharing-and-bookmarklets).
- Podcast feeds and streaming retain their existing Basic Auth/exposure/route-token behavior. Enabling feed exposure does not make the management API public.
- Browser forms still use their normal browser authentication and CSRF protection. Do not reuse internal form action URLs as management API endpoints.

During legacy or PostgreSQL migration review, management API writes are held with `423` until the required review is completed. Authentication still applies to reads. See [SQLite-to-PostgreSQL migration](SQLite-to-PostgreSQL-migration) or [Migrating from Pinchflat](Migrating-from-Pinchflat).

## List or create sources

**Available in 2026.12.0, [PR #377](https://github.com/TheBadFella/Pinchflat-NGX/pull/377).**

Use `GET /api/sources` to list sources. The JSON response contains a `data` array.

Use `POST /api/sources` with `Content-Type: application/json`. Put the source settings inside a `source` object, for example `{"source":{"original_url":"https://www.youtube.com/playlist?list=YOUR_PLAYLIST_ID","media_profile_id":1}}`. Replace the example profile ID with a profile from `GET /api/media_profiles`. Use the management credentials described above when authentication is configured. A successful request returns `201` and the created source. Validation errors return `422`.

On 2026.11.3, use `GET /sources` with `Accept: application/json` to list sources. Create sources from **Sources > New Source** on that version.

**Available in 2026.12.0, [source filters and exclusion reasons](https://github.com/TheBadFella/Pinchflat-NGX/pull/381).** Source create and update requests accept `description_filter_regex` and `excluded_playlist_ids`. The description regex accepts a match in either configured text filter when combined with `title_filter_regex`. From [PR #400](https://github.com/TheBadFella/Pinchflat-NGX/pull/400) (upcoming), sources also have `text_filter_operator`, `"or"` (default) or `"and"`. With `"and"`, media has to match both filters that are set; with `"or"`, either. An empty filter lets everything through. See [Title & Description Filter](Source-settings#title-and-description-filter-upcoming). Upcoming on `dev` from [PR #497](https://github.com/TheBadFella/Pinchflat-NGX/pull/497), not yet in a stable release: sources also accept the boolean `match_description_hashtags` (default `false`). With `true`, the title filter also matches the description's hashtags; see [description hashtags](Source-settings#title-filter-description-hashtags). Pass playlist IDs as an array of strings on a channel source. Send an empty array to clear the list. From [PR #426](https://github.com/TheBadFella/Pinchflat-NGX/pull/426) (upcoming, [issue #420](https://github.com/TheBadFella/Pinchflat-NGX/issues/420)), channel sources also accept `playlist_filter_mode`: `"exclude"` (default, skip selected playlists) or `"include"` (download only videos in at least one selected playlist). From [PR #436](https://github.com/TheBadFella/Pinchflat-NGX/pull/436), passing `"include"` with an empty `excluded_playlist_ids` list saves as `"exclude"` with `[]`, so everything downloads. Playlist and single-video sources ignore both fields and force `"exclude"` with an empty list.

## Check outcomes, not only request submission

Queue actions distinguish accepted work, duplicates and failures. A successful enqueue is not a completed download; batch operations can report partial failure with `503`. Read the returned outcomes and inspect [Diagnostics](Diagnostics) before retrying a whole batch. Use [download recovery](Download-recovery) for failed media.

**Available in 2026.11.3 ([PR #267](https://github.com/TheBadFella/Pinchflat-NGX/pull/267)):** `POST /api/sources/:id/actions/download_pending` reports the counts in its `message`, for example `"3 queued, 1 already queued, 0 failed."`. On a source with downloads turned off it returns `200` with `"Downloads are disabled for this source. No jobs were queued."`, which is not an error. See [queue outcome counts](Download-recovery#queue-outcomes-upcoming).

<a id="find-which-channels-your-playlist-sources-cover-upcoming"></a>

## Find which channels your playlist sources cover

**Available in 2026.11.3, [PR #314](https://github.com/TheBadFella/Pinchflat-NGX/pull/314). Not included in stable 2026.11.2.**

Source responses include two fields:

- `owner_channel_id` (read-only): the channel that owns the source. That is the playlist owner for a playlist, the channel itself for a channel, and the uploader for a single-video source. It is `null` when YouTube reports no owner, for example for a mix, and for existing sources until their next metadata refresh.
- `only_owner_uploads`: when `true` on a playlist source, videos from other channels are listed but not downloaded. You can set it when creating or updating a source. See [Source settings](Source-settings#only-download-the-playlist-owners-uploads-upcoming).

To list each source with its owner channel:

```sh
curl --user 'YOUR_USERNAME'   --header 'Accept: application/json'   'https://pinchflat.example.com/sources' |
  jq -r '.data[] | [.id, .collection_type, .owner_channel_id, .only_owner_uploads, .custom_name] | @tsv'
```

A browser extension or userscript can use this list to tell whether a channel's videos are already covered by an existing source.

## Watch settings and deletion conflicts

**Available in 2026.11.0:** [PR #173](https://github.com/TheBadFella/Pinchflat-NGX/pull/173) adds the watch-window behavior below. **2026.10.20** does not include it.

Media profile/source inputs accept `watch_window_days` from `0` to `365`; a source `null` inherits its profile. `GET /api/media/{id}` includes a read-only `watch` object for enrolled items. Watch protection can reject destructive requests with HTTP `409`; ending protection is a separate browser confirmation, not authority supplied by `delete_files` or a force flag. See [Watch downloaded videos](Watch-downloaded-videos#api-and-verification-limits).

[All feature guides](Pinchflat-ngx-Features)
