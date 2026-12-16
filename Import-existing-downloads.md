# Import existing downloads

This guide registers media files already on disk. To add channel subscriptions from Google Takeout CSV or a text URL list, use [Import subscriptions](Import-subscriptions). Neither flow replaces database migration.

Open an existing source, pause it, wait for running jobs to finish, and choose **Import Downloads**. In 2026.12.0 ([PR #406](https://github.com/TheBadFella/Pinchflat-NGX/pull/406)), contributed by [@Asinin3](https://github.com/Asinin3)), it is the first item in the source's **Actions** menu, next to **Edit Source**, on every screen size. Enter a folder relative to the downloads mount and choose **Preview Import**. Check the matching files, then choose **Import Matching Files**.

The importer scans yt-dlp `.info.json` files and matches media by the same filename stem. Supported extensions are `.mp4`, `.mkv`, `.webm`, `.m4a`, `.mp3`, `.opus`, `.ogg`, `.flac`, `.wav`, `.aac`, `.mov`, `.avi`, and `.m4v`. It does not guess IDs from titles or filenames. Files without usable metadata need an info sidecar before they can be imported.

New items require metadata matching the source's channel, playlist, or video ID. Already indexed items can match their media ID within that source. Metadata must contain an ID, title, and valid upload date. Missing or ambiguous media files, mismatched sources, and paths already owned by another item are skipped. Existing downloaded records are left alone.

Imports record the existing paths and byte sizes, mark items downloaded, and protect them from automatic retention deletion. Files are not moved, rewritten, transcoded, or fetched from the network. Existing metadata sidecars are retained; thumbnail, subtitle, and NFO sidecars are not separately registered by this initial import flow. No download jobs are enqueued. You can unpause the source when you have reviewed the imported library and its normal download/retention settings.

See [retention and protection](Retention-and-protection) for the independent cutoff and age-based cleanup rules and the effect of Prevent Automatic Deletion.

Preview tokens expire after 15 minutes. Applying an import rescans the source and folder; changes invalidate the preview. Database changes are transactional, so an error does not leave a partial batch. Media and metadata must remain mounted and unchanged during import. The scan skips symlinks, is limited to 5,000 files, and accepts metadata up to 5 MB per sidecar. Choose smaller subfolders for larger libraries.

Database migration from an original Pinchflat installation remains separate. Use that route when you already have its database, rather than importing the same files as a new library.

## Import a channel that YouTube no longer serves

**Available in 2026.12.0 ([PR #463](https://github.com/TheBadFella/Pinchflat-NGX/pull/463)).**

1. Open **Sources > New Source > Add Archived Channel**. Enter the channel name and the YouTube channel ID beginning with `UC`, choose a media profile, and select **Create Archived Channel**. You can add a description here and [upload a source poster](Source-settings#custom-posters) later.
2. On **Import Downloads**, enter the folder relative to the downloads mount. Select **Preview Import**, review the matches, then select **Import Matching Files**.
3. Open the source and check the imported videos. Use **Reconcile Files** to preview any local path changes before applying them.

For example, `episode.mp4` and `episode.info.json` go in the same folder. A sidecar for a video published 8 December 2025 needs the matching channel ID, the video ID, the title, and the upload date `20251208`. The import uses that date and records the existing file in place. An NFO or filename by itself does not provide enough information for this import.

The archive can be created and imported offline. See [archived channel settings](Source-settings#archived-channels) for what the source can do and how to activate it if it returns.

**Available in 2026.12.0, [PR #480](https://github.com/TheBadFella/Pinchflat-NGX/pull/480).** For archived sources, **Reconcile Files** can render the path from a sidecar that omits the list of available download formats. It uses the local media extension for the proposed filename. Native archive layouts need a compatible `.info.json` beside each media file.

<a id="relink-moved-files-upcoming"></a>

## Relink moved files

**Available in 2026.12.0, [PR #370](https://github.com/TheBadFella/Pinchflat-NGX/pull/370) for [issue #359](https://github.com/TheBadFella/Pinchflat-NGX/issues/359). Not included in stable 2026.11.3.**

If you moved or renamed already-downloaded files outside Pinchflat-ngx, open the source's **Actions > Relink Moved Files** page (`GET /sources/:id/relink`). Opening the page scans the media directory once (up to 500,000 files) for that source's downloaded items whose recorded file is missing, matching in this order:

1. Video ID in the filename
2. Video ID in an `.info.json` sidecar beside the file
3. Video ID in an `.nfo` sidecar beside the file, from its `<uniqueid type="youtube">` entry. **Available in 2026.12.0, [PR #395](https://github.com/TheBadFella/Pinchflat-NGX/pull/395), commit [`41a8095`](https://github.com/TheBadFella/Pinchflat-NGX/commit/41a8095e369150112df031ba0ebc46f152f5b323), not in stable 2026.11.3.** This finds files renamed by a media-center tool or script, such as `S2300E2301 - Show - Episode 2301.mp4`, as long as the `.nfo` Pinchflat-ngx wrote kept the same base name. Other `uniqueid` types and NFO files over 1 MB are ignored.
4. A unique exact title match

Paths already recorded for other items are excluded. Items with multiple candidates or no match are listed separately and left unchanged. Submitting **Update Selected Paths** rescans and updates only the database paths (`media_filepath`, `thumbnail_filepath`, `nfo_filepath`, and `subtitle_filepaths`); **files are never moved, renamed, or deleted**, and nothing is downloaded again.
