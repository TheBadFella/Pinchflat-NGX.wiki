# Roadmap

Reconciled on **15 December 2026** against release [2026.12.0](https://github.com/TheBadFella/Pinchflat-NGX/releases/tag/2026.12.0), commit `93ff8c496dda10a17e890bdab24e5e56b15eb1bc`.

Use [feature guides](Pinchflat-ngx-Features) for instructions, [GitHub issues](https://github.com/TheBadFella/Pinchflat-NGX/issues) for bugs and requests, and [GitHub Releases](https://github.com/TheBadFella/Pinchflat-NGX/releases) for published versions.

## Release 2026.12.0

Relink downloads after moving them, import an offline channel from existing files and compatible yt-dlp sidecars, or compare and restore a saved original with Media Watch. [Import existing downloads](Import-existing-downloads) · [Media Watch](Watch-downloaded-videos)

Channel sources can filter downloads by playlist or description. The release also adds one-time automatic quality checks, optional accurate SponsorBlock cuts, and experimental intake for individual videos from other websites. [Source settings](Source-settings) · [Download recovery](Download-recovery#automatic-quality-check) · [SponsorBlock settings](Download-settings#keep-audio-and-video-in-sync-after-a-sponsorblock-cut) · [Other Websites](Browse-and-URL-intake#other-websites-experimental)

See [Upgrading to 2026.12.0](Upgrading-and-Rollback#upgrading-to-2026120) for backup and rollback steps.

<a id="library-ui-refresh-merged-unreleased"></a>

## Library UI refresh (2026.11.3)

**Available in 2026.11.3, merged in [PR #211](https://github.com/TheBadFella/Pinchflat-NGX/pull/211), commit [`7367896`](https://github.com/TheBadFella/Pinchflat-NGX/commit/73678960d5fd89e3e3a803345c3f142c0ef40fdc). Not included in stable 2026.11.2.**

The library refresh adds video thumbnails, a separate Activity page, new source-page defaults and simpler source-row controls. [PR #236](https://github.com/TheBadFella/Pinchflat-NGX/pull/236), commit [`8d99f67`](https://github.com/TheBadFella/Pinchflat-NGX/commit/8d99f6742bf91b644cd2b0dcf3012b3931890084), keeps **Edit** and **More actions** pinned on a wide Sources table and adds **Download video** on Sources. See [Latest and Activity](Latest-across-sources#library-navigation-and-artwork-upcoming), [source navigation](Source-settings#library-navigation-upcoming), [individual source actions](Bulk-source-management#individual-source-actions-upcoming) and [thumbnail requirements](Download-settings#library-thumbnails-upcoming).

<a id="sources-page-overhaul-merged-unreleased"></a>

## Sources page overhaul (2026.11.3)

**Available in 2026.11.3, merged in [PR #320](https://github.com/TheBadFella/Pinchflat-NGX/pull/320), commit [`97b6c29`](https://github.com/TheBadFella/Pinchflat-NGX/commit/97b6c295e2b88b257c25715aa4abaf0e16b9ce61). Not included in stable 2026.11.2.**

[@Asinin3](https://github.com/Asinin3)'s overhaul from [PR #313](https://github.com/TheBadFella/Pinchflat-NGX/pull/313) adds search, a four-state status icon, a denser grid and table, per-source actions, bulk Delete and More actions, and Select All for up to 500 sources. Bulk actions confirm with a second click, and a bulk cutoff applies straight away unless downloaded media would become eligible for cleanup. The follow-up from [PR #326](https://github.com/TheBadFella/Pinchflat-NGX/pull/326) adds a status switch and inline index frequency and cutoff controls. See [the Sources and search follow-up](https://github.com/TheBadFella/Pinchflat-NGX/pull/350) for the final confirmation and mobile layout fixes. See [the Sources toolbar](Bulk-source-management#sources-toolbar-upcoming).

<a id="ordered-codec-preferences-merged-unreleased"></a>

## Ordered codec preferences (2026.11.3)

**Available in 2026.11.3, merged in [PR #232](https://github.com/TheBadFella/Pinchflat-NGX/pull/232), commit [`cacc589`](https://github.com/TheBadFella/Pinchflat-NGX/commit/cacc589bf7a6209262e1f7e2ee811d8a11280cb2). Not included in stable 2026.11.2.**

Adds ordered video and audio codec preferences with fallback to yt-dlp native sorting when cleared, bundled `pinchflat_ngx_codec_order` plugin, a settings list that shows every codec once with tick boxes, drag and keyboard reordering and a reset ([PR #249](https://github.com/TheBadFella/Pinchflat-NGX/pull/249)), and transient snooze recovery. See [ordered codec preferences](Download-settings#upcoming-ordered-codec-preferences).

<a id="source-and-settings-form-navigation-merged-unreleased"></a>

## Source and settings form navigation (2026.11.3)

**Available in 2026.11.3, not included in stable 2026.11.2.** [PR #231](https://github.com/TheBadFella/Pinchflat-NGX/pull/231), [#233](https://github.com/TheBadFella/Pinchflat-NGX/pull/233), [#234](https://github.com/TheBadFella/Pinchflat-NGX/pull/234), [#235](https://github.com/TheBadFella/Pinchflat-NGX/pull/235) and [#237](https://github.com/TheBadFella/Pinchflat-NGX/pull/237), through commit [`cc637c7`](https://github.com/TheBadFella/Pinchflat-NGX/commit/cc637c75b142fc957077d67d883cd4d1ef20b336).

Source, media profile and Settings forms keep a section list and a setting search. Standard/Advanced editing mode is gone on those forms. See [Find settings in long forms](Download-settings#upcoming-settings-navigation) and [source form layout](Source-settings#source-form-layout-upcoming).

## Patch release 2026.11.2

Released bulk retries for permanently failed downloads, separate transient retry controls and bulk reset for discarded jobs. See [download recovery](Download-recovery#retry-failed-downloads-in-bulk) and [Diagnostics](Diagnostics#queue-controls).

PostgreSQL fixes cover large-library transfers, timestamp and float validation mismatches ([#198](https://github.com/TheBadFella/Pinchflat-NGX/pull/198), [#199](https://github.com/TheBadFella/Pinchflat-NGX/pull/199)), and new downloads whose task progress exceeds 2 GiB ([#201](https://github.com/TheBadFella/Pinchflat-NGX/issues/201)). See [migration recovery](SQLite-to-PostgreSQL-migration#large-library-transfer-fixes) and [upgrade notes](Upgrading-and-Rollback#upgrading-to-2026112). The maintainer release automation is also included; it does not change installation settings.

## Patch release 2026.11.1

Released channel indexing cutoff handling ([#193](https://github.com/TheBadFella/Pinchflat-NGX/pull/193)) and PostgreSQL migration routing, source controls and Browse draft retention ([#194](https://github.com/TheBadFella/Pinchflat-NGX/pull/194)). See [cutoffs](Retention-and-protection#upcoming-channel-indexing-stops-with-combined-cutoffs), [migration](SQLite-to-PostgreSQL-migration) and [Browse](Browse-and-URL-intake).

## Released

| Workflow                                                                  | Release and usage guide                                                                                                                                                                                                                                        |
| ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Global Latest tab                                                         | 2026.10.16, [#129](https://github.com/TheBadFella/Pinchflat-NGX/pull/129). [Latest across sources](Latest-across-sources).                                                                                                                                     |
| In-app YouTube browser and URL intake                                     | 2026.10.19, [#131](https://github.com/TheBadFella/Pinchflat-NGX/pull/131), [#134](https://github.com/TheBadFella/Pinchflat-NGX/pull/134). [Browse and URL intake](Browse-and-URL-intake).                                                                      |
| Scoped sharing and bookmarklet                                            | 2026.10.19, [#132](https://github.com/TheBadFella/Pinchflat-NGX/pull/132). [Sharing and bookmarklets](Sharing-and-bookmarklets).                                                                                                                               |
| Plex/Jellyfin/Emby refresh                                                | 2026.10.19, [#133](https://github.com/TheBadFella/Pinchflat-NGX/pull/133). [Media-server refresh](Media-server-refresh).                                                                                                                                       |
| Protected management API and proxy/browser controls                       | 2026.10.19, [#134](https://github.com/TheBadFella/Pinchflat-NGX/pull/134), [#135](https://github.com/TheBadFella/Pinchflat-NGX/pull/135). [API access](API-access), [environment reference](Environment-Variables).                                            |
| Reviewed source import and basic Takeout CSV                              | 2026.10.19, [#135](https://github.com/TheBadFella/Pinchflat-NGX/pull/135), [#146](https://github.com/TheBadFella/Pinchflat-NGX/pull/146). [Import subscriptions](Import-subscriptions).                                                                        |
| Failure guidance, safe replacement and cancellation                       | 2026.10.19, [#137](https://github.com/TheBadFella/Pinchflat-NGX/pull/137), [#139](https://github.com/TheBadFella/Pinchflat-NGX/pull/139), [#141](https://github.com/TheBadFella/Pinchflat-NGX/pull/141). [Download recovery](Download-recovery).               |
| Configurable retention schedule, upgrade eligibility and cleanup guidance | 2026.10.19, [#136](https://github.com/TheBadFella/Pinchflat-NGX/pull/136), [#149](https://github.com/TheBadFella/Pinchflat-NGX/pull/149), [#150](https://github.com/TheBadFella/Pinchflat-NGX/pull/150). [Retention and protection](Retention-and-protection). |
| Bulk Pause/Resume, profile assignment and cutoff preview                  | 2026.10.19, [#142](https://github.com/TheBadFella/Pinchflat-NGX/pull/142), [#143](https://github.com/TheBadFella/Pinchflat-NGX/pull/143), [#145](https://github.com/TheBadFella/Pinchflat-NGX/pull/145). [Bulk source management](Bulk-source-management).     |
| Optional notification titles                                              | 2026.10.19, [#140](https://github.com/TheBadFella/Pinchflat-NGX/pull/140). [Notifications](Notifications).                                                                                                                                                     |
| Separate development images and build identification                      | 2026.10.19, [#138](https://github.com/TheBadFella/Pinchflat-NGX/pull/138), [#144](https://github.com/TheBadFella/Pinchflat-NGX/pull/144). [Upgrading and rollback](Upgrading-and-Rollback#stable-and-development-images).                                      |
| SQLite-to-PostgreSQL transfer                                             | Core flow in 2026.10.15 via [#87](https://github.com/TheBadFella/Pinchflat-NGX/pull/87); current-schema corrections in 2026.10.19 via [#135](https://github.com/TheBadFella/Pinchflat-NGX/pull/135). [Migration guide](SQLite-to-PostgreSQL-migration).        |
| Separate Shorts output paths                                              | 2026.10.20, [#153](https://github.com/TheBadFella/Pinchflat-NGX/pull/153). [Download settings](Download-settings#separate-output-paths-for-youtube-shorts).                                                                                                    |
| Shared-video titles and safe output paths                                 | 2026.10.20, [#155](https://github.com/TheBadFella/Pinchflat-NGX/pull/155). [Sharing guide](Sharing-and-bookmarklets#video-names-and-output-paths).                                                                                                             |

<a id="upcoming-watch-windows-and-saved-originals"></a>

## Watch windows and saved originals

[PR #173](https://github.com/TheBadFella/Pinchflat-NGX/pull/173), merged as [`76c8ccf`](https://github.com/TheBadFella/Pinchflat-NGX/commit/76c8ccf3b5a261f56d32fe444c74a0c18abc7804) on November 1, 2026, adds opt-in monitoring after a new download completes, confirmed-change notifications and saved-original protection. See [Watch downloaded videos](Watch-downloaded-videos). This feature ships in **2026.11.0**. Live YouTube changes, external Matrix delivery and ARM64 runtime verification remain outside the original PR test evidence.

<a id="upcoming-yt-dlp-plugin-management"></a>

## Yt-dlp plugin management

[PR #179](https://github.com/TheBadFella/Pinchflat-NGX/pull/179), merged as [`940207a`](https://github.com/TheBadFella/Pinchflat-NGX/commit/940207aeea17e49a044367a18c998d20bf1d2e26) on November 4, 2026, ships in **2026.11.0**. Native archive and URL installation, manual updates, per-plugin config and import-failure alerts are documented in [yt-dlp plugins](yt-dlp-plugins). Plugins execute arbitrary Python inside the container. The release images were smoke-tested on AMD64 with synthetic local data. Completed live-provider downloads and ARM64 runtime remain unverified.

## Subscription import extensions

[Basic CSV import](Import-subscriptions) is released. It remains bounded to 100 entries and 100 KB, with one-at-a-time processing tied to the open page. These extensions remain pending:

1. Larger exports with bounded batching, pagination and selective import; establish limits using representative exports rather than only raising the upload cap.
2. Durable background processing, saved progress and recovery after navigation/restart, with idempotent retries and cancellation.
3. Retry failed rows without repeating the full import, plus downloadable failure reports.
4. Localized headers, other formats/encodings and column mapping when real files establish a need. Per-row profiles and cookie-based subscription discovery are outside the basic version.

<a id="optional-youtube-userscript"></a>

## Optional YouTube userscript (repository helper)

**Available in 2026.11.3:** optional operator tooling; not part of the application image.

Pinchflat-ngx supports deep links to the full **New Source** form via `GET /sources/new` query parameters (`original_url`, `custom_name`, `source_type`). The Browse bookmarklet on **Settings → API & Access** targets **Browse** for single-video review only.

An optional userscript adds buttons on YouTube and opens the signed-in **New Source** page with those fields prefilled. Install via Tampermonkey or Violentmonkey using the hosted URL on **Settings → API & Access**, or follow [Sharing and bookmarklets](Sharing-and-bookmarklets#youtube-quick-add-userscript-optional). Source: [`extras/browser/userscripts/`](https://github.com/TheBadFella/Pinchflat-NGX/tree/dev/extras/browser/userscripts).

The script relies on YouTube page markup and may break when YouTube changes layout. Pull requests against `extras/browser/userscripts/` are welcome. Adapted by TheBadFella; contributed originally by [@Asinin3](https://github.com/Asinin3) in [discussion #227](https://github.com/TheBadFella/Pinchflat-NGX/discussions/227).

<a id="new-source-metadata-prefill-upcoming"></a>

## New Source metadata prefill

**Available in 2026.11.3 (via [PR #241](https://github.com/TheBadFella/Pinchflat-NGX/pull/241)):** when `original_url` is present on `/sources/new` but name or type are omitted, Pinchflat-ngx resolves the URL with the same yt-dlp inspection used at source creation and suggests `custom_name` and `source_type` without failing the page when lookup fails. The New Source bookmarklet and optional YouTube userscript on **Settings → API & Access** use this. Browse, share tokens and scoped intake stay unchanged.

## Deferred proposals

These are proposals, not promises for the next release. Reconsider them when a concrete user need justifies their ongoing cost.

| Proposal                                   | Reason to defer and condition for reconsideration                                                                                    |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| CSV import extensions                      | Extend the released import workflow with the capabilities above rather than introducing a second import subsystem.                   |
| Channel event notifications (WebSub)       | Adds webhook/sidecar operation and channel state. Reconsider if measured polling delays or provider load justify it.                 |
| Transfer support for future feature tables | Current-schema transfer is corrected. Add coverage alongside future schema changes, rather than implementing speculative tables now. |
| Dynamic announcements banner               | Adds a fetched feed, cache and retention rules without an established user need. Release notes remain available on GitHub.           |

The [Roadmap 31Oct 2026 milestone](https://github.com/TheBadFella/Pinchflat-NGX/milestone/2) is a planning reference, not a commitment to every historical proposal. Older local ledgers describe snapshots; merged code and published releases determine current status.
