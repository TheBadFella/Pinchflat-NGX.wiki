# PinchYT features

PinchYT follows Pinchflat's core download model while adding controls for a more hands-on self-hosted workflow.

This page summarizes PinchYT-specific behavior. Shared Pinchflat functionality remains documented in the [Pinchflat wiki](https://github.com/kieraneglin/pinchflat/wiki).

## Feature status

- **Available** — included in the current PinchYT release.
- **In progress** — actively being implemented in an open pull request.
- **Planned** — approved for future implementation, but not yet available.
- **Parked** — intentionally deferred until another feature or deployment change is stable.

## Sources

- Add one YouTube video as a source.
- Index playlists before choosing which items to download.
- Start, pause, stop, and delete sources from their management views.
- Route each source to a selected folder with template-aware paths.
- Create channel, playlist, and individual-video sources through the same source workflow.
- Use automatic source-type detection, with explicit source-type selection planned below.
- Configure source-specific media profiles, cookie behavior, and download controls.
- Keep manually selected playlist items separate from automatically monitored media.

## Interface

- Material 3 styling with an AMOLED base and shared semantic theme tokens.
- Responsive source, job, history, profile, and settings views.
- Collapsible desktop navigation and searchable settings.
- Live download-speed visibility in job and media tables.
- Home history tabs for pending, failed, active tasks, and downloaded media.
- Paginated and sortable source management views.
- Queue controls and diagnostics for inspecting active, scheduled, retryable, and failed work.
- Source and media status indicators for downloaded, pending, failed, unavailable, ignored, and filtered items.

Home history currently uses a fixed ordering. Sortable Upload Date, Indexed At, and Downloaded At columns are planned in the roadmap.

## Downloads

- Upload, paste, and inspect the shared `cookies.txt` file in Settings.
- Test a YouTube API key before using it for indexing.
- Distinguish unavailable, removed, ignored, and filtered media.
- Review failed downloads and retry one item or a group.
- Select stable, nightly, frozen-nightly, fallback, or pinned yt-dlp update policies.
- Maintain extra yt-dlp options through Settings.
- Configure source-specific cookie behavior where authentication requirements differ.
- Use media profiles for format, naming, subtitles, SponsorBlock, and related download choices.
- Preserve structured error text and queue state for diagnostics and retry workflows.

## Operations and access

- Inspect, retry, cancel, and clear Oban jobs from queue diagnostics.
- Tune download, indexing, and metadata concurrency independently.
- Use structured logs for source creation, indexing, enqueueing, and skipped downloads.
- Protect browser routes with [OIDC single sign-on](OIDC-Single-Sign-On).
- Use Basic Auth when configured for a self-hosted deployment without OIDC.
- Run published `amd64` or `arm64` images from `ghcr.io/thebadfella/pinchyt`.
- Review database, queue, source, and storage health in Settings > Diagnostics.

Operational configuration is documented separately in [Environment Variables](Environment-Variables), [Diagnostics](Diagnostics), [Installation](Installation), and [Upgrading and Rollback](Upgrading-and-Rollback).

## Database and deployment status

PinchYT currently uses SQLite by default and remains compatible with the existing `latest` image workflow.

PostgreSQL support is being developed separately in [PR #39](https://github.com/TheBadFella/PinchYT/pull/39). The PostgreSQL work includes the database adapter, deployment configuration, and native Oban engine support.

The existing SQLite release will remain available. A PostgreSQL-specific image or tag will not be documented as available until that work has been reviewed, tested, and released.

For SQLite backup and restore procedures, use [Backups and Restore](Backups-and-Restore). Do not treat a copy of only the database file from a running WAL-mode deployment as a complete backup.

## Roadmap

The roadmap describes planned work, not release dates. Each feature should be implemented and reviewed as a separate pull request where practical.

| Status | Feature | Planned scope |
| --- | --- | --- |
| In progress | PostgreSQL deployment | PostgreSQL adapter, deployment configuration, and native Oban engine. Tracked in [PR #39](https://github.com/TheBadFella/PinchYT/pull/39). |
| Planned | Sortable Home history | Sort Upload Date, Indexed At, and Downloaded At columns while preserving tabs, filters, and pagination. |
| Planned | Availability policies | Persist yt-dlp availability and add per-source controls for public and members-only media. |
| Planned | Persistent download reasons | Distinguish transient and permanent errors, plus manual, policy, and error-based prevention. |
| Planned | Per-source player-client override | Select a validated yt-dlp player client or client chain per source. |
| Planned | PO-token integration | Add optional bgutil provider support, health diagnostics, and yt-dlp integration. |
| Planned | Local temporary staging | Complete downloads on local storage before moving them to a network destination. |
| Planned | Metadata locks | Lock source names and descriptions against automated metadata refreshes. |
| Planned | Custom posters | Upload or import validated custom source artwork and preserve it over automatic artwork refreshes. |
| Planned | Explicit source-type selection | Choose Channel, Playlist, Video, or Automatic before source inspection. |
| Planned | Source library views | Add poster-grid sources, progress indicators, source statistics, and grouped media views. |
| Planned | Channel Discovery | Discover, validate, score, accept, and dismiss related YouTube channels. |
| Parked | PostgreSQL in-app backups | Create, retain, download, and remove compressed PostgreSQL dumps after PostgreSQL deployment is stable. |

## Roadmap notes

- Roadmap entries do not imply a release date.
- SQLite remains the default until PostgreSQL support has completed review and testing.
- New features should preserve existing behavior for current users unless a release note says otherwise.
- A feature moves to **Available** only after it is merged, documented, and included in a tested release.
- Detailed implementation sequencing is maintained in the repository's local execution plan and is not a substitute for release documentation.

For shared behavior such as media profiles, naming templates, podcast feeds, SponsorBlock, retention, and custom scripts, use the [Pinchflat wiki](https://github.com/kieraneglin/pinchflat/wiki).
