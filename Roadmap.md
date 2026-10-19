# Roadmap

Reconciled on **19 October 2026** against release [2026.10.19](https://github.com/TheBadFella/Pinchflat-NGX/releases/tag/2026.10.19), commit `602536ef3b3d41489658e01748d33122cf65a3b3`. A merge into `master` alone does not establish that a release or container image has been published.

Use [feature guides](Pinchflat-ngx-Features) for instructions, [GitHub issues](https://github.com/TheBadFella/Pinchflat-NGX/issues) for bugs and requests, and [GitHub Releases](https://github.com/TheBadFella/Pinchflat-NGX/releases) for published versions.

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

## Subscription import extensions

[Basic CSV import](Import-subscriptions) is released. It remains bounded to 100 entries and 100 KB, with one-at-a-time processing tied to the open page. These extensions remain pending:

1. Larger exports with bounded batching, pagination and selective import; establish limits using representative exports rather than only raising the upload cap.
2. Durable background processing, saved progress and recovery after navigation/restart, with idempotent retries and cancellation.
3. Retry failed rows without repeating the full import, plus downloadable failure reports.
4. Localized headers, other formats/encodings and column mapping when real files establish a need. Per-row profiles and cookie-based subscription discovery are outside the basic version.

## Tracked enhancements

Tracked requests prioritized for upcoming work:

- **Separate output path template for Shorts** ([#152](https://github.com/TheBadFella/Pinchflat-NGX/issues/152)): Add an optional `output_path_template_shorts` setting to media profiles and sources so Shorts can route to distinct directories (such as `Specials/` or a separate folder) without requiring two separate sources for the same channel. Falls back to the main template when unset.

## Deferred proposals

These are proposals, not promises for the next release. Reconsider them when a concrete user need justifies their ongoing cost.

| Proposal                                   | Reason to defer and condition for reconsideration                                                                                    |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| CSV import extensions                      | Extend the released import workflow with the capabilities above rather than introducing a second import subsystem.                   |
| Channel event notifications (WebSub)       | Adds webhook/sidecar operation and channel state. Reconsider if measured polling delays or provider load justify it.                 |
| Transfer support for future feature tables | Current-schema transfer is corrected. Add coverage alongside future schema changes, rather than implementing speculative tables now. |
| Dynamic announcements banner               | Adds a fetched feed, cache and retention rules without an established user need. Release notes remain available on GitHub.           |

The [Roadmap 31Oct 2026 milestone](https://github.com/TheBadFella/Pinchflat-NGX/milestone/2) is a planning reference, not a commitment to every historical proposal. Older local ledgers describe snapshots; merged code and published releases determine current status.
