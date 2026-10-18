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

## Deferred proposals

These are proposals, not promises for the next release. Reconsider them when a concrete user need justifies their ongoing cost.

| Proposal | Reason to defer and condition for reconsideration |
| --- | --- |
| Subscription import from CSV | The existing bounded text import now has preview, deduplication, progress and cancellation. Add CSV parsing to that flow if real export files and onboarding demand establish a need; avoid a second import subsystem. |
| Channel event notifications (WebSub) | Adds webhook/sidecar operation and channel state. Reconsider if measured polling delays or provider load justify it. |
| Transfer support for future feature tables | Current-schema transfer is corrected in #135. Add transfer coverage alongside any future schema change, rather than implementing speculative tables now. |
| Dynamic announcements banner | Adds a fetched feed, cache, retention rules and UI without an established user need. Release notes remain available on GitHub. |

The [Roadmap 31Oct 2026 milestone](https://github.com/TheBadFella/Pinchflat-NGX/milestone/2) is a planning reference, not a commitment to implement every historical proposal. Older local owner ledgers and handoffs describe snapshots; merged code and published releases determine current status.
