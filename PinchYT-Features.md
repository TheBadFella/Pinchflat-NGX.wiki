# PinchYT features

PinchYT follows Pinchflat's core download model while adding controls for a more hands-on self-hosted workflow.

## Sources

- Add one YouTube video as a source.
- Index playlists before choosing which items to download.
- Start, pause, stop, and delete sources from their management views.
- Route each source to a selected folder with template-aware paths.

## Interface

- Material 3 styling with an AMOLED base and shared semantic theme tokens.
- Responsive source, job, history, profile, and settings views.
- Collapsible desktop navigation and searchable settings.
- Live download-speed visibility in job and media tables.

## Downloads

- Upload, paste, and inspect the shared `cookies.txt` file in Settings.
- Test a YouTube API key before using it for indexing.
- Distinguish unavailable, removed, ignored, and filtered media.
- Review failed downloads and retry one item or a group.
- Select stable, nightly, frozen-nightly, fallback, or pinned yt-dlp update policies.
- Maintain extra yt-dlp options through Settings.

## Operations and access

- Inspect, retry, cancel, and clear Oban jobs from queue diagnostics.
- Tune download, indexing, and metadata concurrency independently.
- Use structured logs for source creation, indexing, enqueueing, and skipped downloads.
- Protect browser routes with [OIDC single sign-on](OIDC-Single-Sign-On).
- Run published `amd64` or `arm64` images from `ghcr.io/thebadfella/pinchyt`.

For shared behavior such as media profiles, naming templates, podcast feeds, SponsorBlock, retention, and custom
scripts, use the [Pinchflat wiki](https://github.com/kieraneglin/pinchflat/wiki).
