# Roadmap

Reconciled on 18 October 2026 against merged code through [`75593d3`](https://github.com/TheBadFella/Pinchflat-NGX/commit/75593d3c33894b19d7defbcca355b0d04e599290) and the published releases. A merge into `master` does not mean a release or container image has been published.

Use [GitHub issues](https://github.com/TheBadFella/Pinchflat-NGX/issues) for bugs and smaller requests. Published versions and release notes are on [GitHub Releases](https://github.com/TheBadFella/Pinchflat-NGX/releases). The latest published release at reconciliation is [2026.10.16](https://github.com/TheBadFella/Pinchflat-NGX/releases/tag/2026.10.16).

## Released

| Item | Status |
| --- | --- |
| Global Latest tab | Released in 2026.10.16. Shows recently indexed media across sources with date filters and mobile controls. Implemented in [#129](https://github.com/TheBadFella/Pinchflat-NGX/pull/129); original request [#99](https://github.com/TheBadFella/Pinchflat-NGX/issues/99). |
| SQLite to PostgreSQL migration | The core migration shipped in 2026.10.15 via [#87](https://github.com/TheBadFella/Pinchflat-NGX/pull/87). Current-schema corrections are listed separately below. |

## Merged, awaiting release

These items are implemented in `master`. They are not included in the published 2026.10.16 release.

| Item | Merged implementation |
| --- | --- |
| In-app YouTube browser and URL intake | [#131](https://github.com/TheBadFella/Pinchflat-NGX/pull/131): search/browse, library status and reviewed URL intake with guarded single-video download and source-subscription actions. |
| Share links and bookmarklet | [#132](https://github.com/TheBadFella/Pinchflat-NGX/pull/132): scoped tokens, reviewed intake and rate limits. |
| Media-server library refresh | [#133](https://github.com/TheBadFella/Pinchflat-NGX/pull/133): optional Plex, Jellyfin and Emby refresh after completed downloads, with coalesced refresh jobs. |
| Proxy and browser hardening | [#134](https://github.com/TheBadFella/Pinchflat-NGX/pull/134): proxy handling and preservation of Browse search state. |
| Core reliability corrections | [#135](https://github.com/TheBadFella/Pinchflat-NGX/pull/135): authenticated management API access, current-schema SQLite transfer, transactional retry replacement, truthful queue feedback, source-import preview/progress/cancellation, and routine CI. |
| Download failure guidance | [#137](https://github.com/TheBadFella/Pinchflat-NGX/pull/137): plain failure explanations, recovery links, actual queue-state guidance and readable mobile cards in source views and global history. |

The transfer correction includes current sharing and completed legacy-review records, typed data and retired allocation IDs. It does not add tables for features that do not yet exist.

Management API clients need the existing Basic Auth credentials when Basic Auth or OIDC is configured. OIDC browser cookies alone do not authorize management API calls. Read the compatibility notes in #135 before upgrading.

## In development

### Basic Google Takeout CSV import

Basic CSV support is being implemented and validated locally. It has not been merged or released.

- Extend the existing source-import page with Google Takeout `subscriptions.csv` support. Text URL lists remain supported.
- Preview channel names, duplicate entries, existing channels, and rejected rows before confirmation. Preview does not contact YouTube.
- New CSV sources use one selected media profile, keep monitoring enabled, and start with downloads paused. Existing channels keep their profile, monitoring and download settings.
- Keep the current bounds: 100 entries and 100 KB per file. Larger files are rejected explicitly, without truncation.
- Import one source at a time with progress and per-source outcomes. Cancel stops after the current source and keeps completed additions. Keep the page open: closing it or restarting the app can interrupt the run, and progress is not saved.
- Initial CSV support expects UTF-8 and the `Channel Id,Channel Url,Channel Title` header. Quoted fields, embedded newlines and a UTF-8 BOM are supported.

Pending follow-up work:

1. Larger exports with bounded batching, pagination and selective import; establish limits using representative exports instead of only raising the upload cap.
2. Durable background processing, saved progress and recovery after navigation or application restart, with idempotent retries and cancellation.
3. Retry failed rows without repeating the whole import, plus downloadable failure reports.
4. Localized headers, other export formats/encodings and column mapping when real files establish a need. Per-row profiles/settings and cookie-based subscription discovery are outside this basic version.

## Deferred proposals

These are proposals, not promises for the next release. Reconsider them when a concrete user need justifies their ongoing cost.

| Proposal | Reason to defer and condition for reconsideration |
| --- | --- |
| CSV import extensions | Basic Takeout support is in local development above. Larger exports, durable recovery, selective retry and wider format support remain pending; extend the existing workflow rather than adding a second import subsystem. |
| Channel event notifications (WebSub) | Adds webhook/sidecar operation and channel state. Reconsider if measured polling delays or provider load justify it. |
| Transfer support for future feature tables | Current-schema transfer is corrected in #135. Add transfer coverage alongside any future schema change, rather than implementing speculative tables now. |
| Dynamic announcements banner | Adds a fetched feed, cache, retention rules and UI without an established user need. Release notes remain available on GitHub. |

The [Roadmap 31Oct 2026 milestone](https://github.com/TheBadFella/Pinchflat-NGX/milestone/2) is a planning reference, not a commitment to implement every historical proposal. Older local owner ledgers and handoffs describe snapshots; merged code and published releases determine current status.
