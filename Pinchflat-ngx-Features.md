# Pinchflat-ngx feature guides

Choose the task you want to complete. These guides describe the released **2026.11.0** application; each guide identifies its applicable version. Release notes explain what changed, while these pages explain how to use it.

## Sources

| I want to...                                                                    | Guide                                                  |
| ------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Search YouTube, preview a video, download one URL or subscribe to a channel     | [Browse and URL intake](Browse-and-URL-intake)         |
| Try an individual video from another yt-dlp site (experimental, upcoming) | [Other Websites](Browse-and-URL-intake#upcoming-other-websites-experimental) |
| Import a Google Takeout subscription CSV or a text URL list                     | [Import subscriptions](Import-subscriptions)           |
| Pause/resume sources, change profiles or preview several cutoff changes         | [Manage sources in bulk](Bulk-source-management)       |
| Configure source type, metadata locks, posters, availability and player clients | [Source settings](Source-settings)                     |
| Find a source, profile or Settings field without scrolling the form | [Find settings in long forms](Download-settings#upcoming-settings-navigation) |
| Register files already on disk without downloading them again                   | [Import existing downloads](Import-existing-downloads) |
| Use a YouTube show URL                                                          | [YouTube show URLs](YouTube-show-URLs)                 |

## Interface

| I want to...                                                               | Guide                                          |
| -------------------------------------------------------------------------- | ---------------------------------------------- |
| See recently indexed media across sources, filter dates or group by source | [Latest across sources](Latest-across-sources) |
| Find Active Tasks, Job Queue and System Health after the library UI refresh | [Activity](Latest-across-sources#activity-upcoming) |
| Understand source health and indexing status                               | [Indexing health](Indexing-health)             |

Detail-page Actions stays beside the tabs on small screens; overflowing tabs scroll independently. Open a video's Actions menu to reach editing and protection settings. See [retention and protection](Retention-and-protection#protect-a-video).

<a id="search-upcoming"></a>

### Search

The command palette is on `dev` in [PR #340](https://github.com/TheBadFella/Pinchflat-NGX/pull/340). In **2026.11.2**, use the search field in the page header to find media.

Open **Search** from the sidebar or the phone bar. You can also press **Ctrl+K**, **Cmd+K** on macOS, or **/** when you are outside a text field. Search finds media by title or description, sources and media profiles by name, and pages. Enter at least two characters to search media.

Use the arrow keys to move through results and **Enter** to open the selected result. **Esc** clears the query first, then closes the palette. On phones, **Cancel** closes it. Choose **See all media results** to open the full search page with matching excerpts and publication and download details.

## Channel Discovery

Find related channels from local metadata and subscriptions, then accept or dismiss them. Scanning is off until enabled. See [Channel Discovery](Channel-Discovery).

## Downloads

| I want to...                                                       | Guide                                                         |
| ------------------------------------------------------------------ | ------------------------------------------------------------- |
| Understand failures, retry safely or replace an existing file      | [Download recovery and replacement safety](Download-recovery) |
| Understand cutoff deletion, retention days or per-video protection | [Retention, cutoffs and protection](Retention-and-protection) |
| Configure cookies, yt-dlp, concurrency, staging or source policies | [Download settings](Download-settings)                        |
| Set priority order for video and audio codecs           | [Ordered codec preferences](Download-settings#upcoming-ordered-codec-preferences) |
| Apply custom yt-dlp options to one media profile, source or video | [Scoped yt-dlp config files](Download-settings#custom-yt-dlp-options-for-a-profile-source-or-video) |
| Number playlist files with three or more digits         | [Pad playlist numbers](Download-settings#playlist-index-padding-upcoming) |
| Name episodes and seasons from numbers in video titles | [Episode numbers from titles](Download-settings#title-episode-numbers-upcoming) |

<a id="upcoming-download-monitoring"></a>

## Download monitoring

[Watch downloaded videos](Watch-downloaded-videos) covers opt-in duration/visibility checks, notifications and saved-original protection from [PR #173](https://github.com/TheBadFella/Pinchflat-NGX/pull/173). Available in **2026.11.0**; not included in **2026.10.20**.

<a id="upcoming-plugin-management"></a>

## Plugin management

Available in **2026.11.0**. Added by [PR #179](https://github.com/TheBadFella/Pinchflat-NGX/pull/179).

| I want to...                                                         | Guide                            |
| -------------------------------------------------------------------- | -------------------------------- |
| Install, update or remove yt-dlp plugins and configure their options | [yt-dlp plugins](yt-dlp-plugins) |

## Operations and access

| I want to...                                              | Guide                                                |
| --------------------------------------------------------- | ---------------------------------------------------- |
| Share a video, playlist or channel from Android (upcoming) | [Sharing and bookmarklets](Sharing-and-bookmarklets#share-from-android-upcoming) |
| Send a video from a browser bookmark or external shortcut | [Sharing and bookmarklets](Sharing-and-bookmarklets) |
| Add a YouTube channel or playlist from the browser (full New Source form, `dev` only) | [Sharing and bookmarklets](Sharing-and-bookmarklets#youtube-quick-add-userscript-optional) |
| Refresh Plex, Jellyfin or Emby after completed downloads  | [Media-server refresh](Media-server-refresh)         |
| Configure Apprise notifications and optional video titles | [Notifications](Notifications)                       |
| Authenticate API clients and understand response outcomes | [Management API access](API-access)                  |
| Sign in through an identity provider                      | [OIDC single sign-on](OIDC-Single-Sign-On)           |
| Inspect queues, storage and provider health               | [Diagnostics](Diagnostics)                           |

## Database and deployment

- [Installation](Installation) covers SQLite/PostgreSQL image choices and mounts.
- [Environment variables](Environment-Variables) is the configuration reference.
- [Upgrading and rollback](Upgrading-and-Rollback) covers stable/development builds and upgrade precautions.
- [Backups and restore](Backups-and-Restore) covers database/configuration recovery.
- [Migrating from Pinchflat](Migrating-from-Pinchflat) and [SQLite-to-PostgreSQL migration](SQLite-to-PostgreSQL-migration) cover separate migration workflows.

## Roadmap

See the [Roadmap](Roadmap) for released work and deferred proposals. A proposal is not a release promise. Published changes are recorded in [GitHub Releases](https://github.com/TheBadFella/Pinchflat-NGX/releases).

For shared functionality such as naming templates, profile format choices, SponsorBlock and custom scripts, use the [upstream Pinchflat wiki](https://github.com/kieraneglin/pinchflat/wiki). Where this fork changes the behavior, follow the guide above.
