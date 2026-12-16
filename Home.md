# Pinchflat-ngx documentation

Pinchflat-ngx is a self-hosted YouTube media manager built on [Pinchflat](https://github.com/kieraneglin/pinchflat). This wiki covers the released application's features, setup and day-to-day operation.

**Using 2026.11.2?** Start with the [feature guides](Pinchflat-ngx-Features), or read [what changed in the release](https://github.com/TheBadFella/Pinchflat-NGX/releases/tag/2026.11.2). Guides identify their applicable release; older versions can have different controls or behavior.

<a id="library-ui-refresh-upcoming"></a>

## Library UI refresh

**Available in 2026.11.3, merged in [PR #211](https://github.com/TheBadFella/Pinchflat-NGX/pull/211), commit [`7367896`](https://github.com/TheBadFella/Pinchflat-NGX/commit/73678960d5fd89e3e3a803345c3f142c0ef40fdc). Not included in stable 2026.11.2.**

Home keeps **Latest**, **Pending**, **Failed** and **Downloaded**. **Active Tasks**, **Job Queue** and **System Health** move to **Activity** in the sidebar. See [Activity and existing bookmarks](Latest-across-sources#activity-upcoming).

<a id="deletions-history-upcoming"></a>

**Available in 2026.12.0, [PR #366](https://github.com/TheBadFella/Pinchflat-NGX/pull/366) for [issue #349](https://github.com/TheBadFella/Pinchflat-NGX/issues/349):** Home Media History adds a **Deletions** tab (25 items per page, newest first) recording deleted sources (preserving their URL so you can add them again) and deleted media files along with what caused the deletion.

The source-deletion count in [PR #379](https://github.com/TheBadFella/Pinchflat-NGX/pull/379) is the number of media records removed from the library. If you deleted a video's files before deleting the source, the record was still in the library and is included in that count. The history also shows whether file deletion was selected.

**Available in 2026.12.0, [tester follow-ups](https://github.com/TheBadFella/Pinchflat-NGX/pull/397):** New source-deletion entries also show how many downloaded media files were removed. Files that were already missing, videos that were never downloaded, and sidecar files do not add to this total.

**Available in 2026.12.0, [deletion history wording](https://github.com/TheBadFella/Pinchflat-NGX/pull/399):** Source-deletion entries show the files deleted first. The indexed entry total includes every download status at deletion time, including skipped and prevented videos.

**Available in 2026.12.0, [live source counts](https://github.com/TheBadFella/Pinchflat-NGX/pull/401):** The source overview updates its download-status counts when an indexing or download job for that source finishes, or when you refresh its media list. The Deletions entry records the indexed entry count at the time of deletion.

The refresh also adds [local video thumbnails](Download-settings#library-thumbnails-upcoming), [new source-page defaults](Source-settings#library-navigation-upcoming), and a [row action menu](Bulk-source-management#individual-source-actions-upcoming). [PR #236](https://github.com/TheBadFella/Pinchflat-NGX/pull/236) puts Home's profile, source, download and library-size counts in four cells: two by two on a phone, one row on a wider screen. These are development-branch instructions until a release includes them.

## Start here

- [Install Pinchflat-ngx](Installation)
- [Configure environment variables](Environment-Variables)
- [Set up OIDC single sign-on](OIDC-Single-Sign-On)
- [Upgrade or roll back](Upgrading-and-Rollback)
- [Back up and restore](Backups-and-Restore)

## Use the app

- [Browse YouTube and add videos or sources](Browse-and-URL-intake)
- [Import subscriptions from CSV or a URL list](Import-subscriptions)
- [Manage sources in bulk](Bulk-source-management)
- [Check Latest across all sources](Latest-across-sources)
- [Understand retention, cutoffs and deletion protection](Retention-and-protection)
- [Recover failed downloads and replace media safely](Download-recovery)
- [Share video URLs with bookmarklets and tokens](Sharing-and-bookmarklets)
- [Refresh Plex, Jellyfin and Emby](Media-server-refresh)
- [Configure notifications](Notifications)
- [Find every feature guide](Pinchflat-ngx-Features)

## Migrate and move data

- [Migrating from Pinchflat](Migrating-from-Pinchflat)
- [Backing up config before migration](Backing-up-config-before-migration)
- [SQLite to PostgreSQL migration](SQLite-to-PostgreSQL-migration)
- [Import existing downloaded files](Import-existing-downloads)

Subscription import adds sources; existing-download import registers files already on disk. Neither replaces a database migration.

## Operate and troubleshoot

- [Run diagnostics](Diagnostics)
- [Authenticate management API clients](API-access)
- [Understand indexing health](Indexing-health)
- [Configure database query timeout](Database-timeout)
- [Review the roadmap](Roadmap)

For behavior shared unchanged with Pinchflat, use the [upstream wiki](https://github.com/kieraneglin/pinchflat/wiki). If an NGX screen or setting differs, follow this wiki.

## Keeping these guides current

When changing a feature, update its existing task guide and any affected configuration reference before releasing it. Link the guide from the release note beside the change, retaining PR links and contributor credits. Update the Features directory and sidebar only when a new workflow needs a guide, and reconcile the roadmap after publication.

Check instructions against the released tag, name the applicable version, and document steps, expected results, limits, effects on files/jobs and recovery. Keep variable definitions in Environment variables and link to them from tutorials. User documentation lives here; do not maintain duplicate manuals in the application repository.
