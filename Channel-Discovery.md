# Channel Discovery

Channel Discovery finds YouTube channels related to sources you already have, then lets you review them before they become sources. It does not add sources on its own.

Suggestions come from optional generators:

- **Mentions** scan locally stored source descriptions and source metadata (not video descriptions or watch history) for channel references.
- **Featured** looks at channels featured by sources you already subscribe to. In 2026.12.0, it also reads the featured channels of up to 10 current suggestions (see below).

A suggestion is validated with `yt-dlp` before it appears in the list. Channel Discovery does not use the YouTube API key, so configuring a key does not change scan results or validation. Accept opens the normal New Source form with the channel URL, name, and Channel type filled in. You still choose the media profile and save the source yourself.

## How to run a scan

1. Open **Channel Discovery** in the sidebar.
2. Click **Scan now**. Manual scans work even when scheduled discovery is off.
3. Wait for the status line to show that the scan completed, then click **Refresh** if the list has not updated yet.
4. Review **Suggestions**. Each card shows a discovery score and the evidence string that produced it.
5. Click **Accept** to open New Source, or **Dismiss** to hide the channel.
6. Restore a dismissed channel from **Dismissed suggestions** if you want to review it again.

Only one discovery scan can be queued or running at a time.

**Available in 2026.11.3, [PR #352](https://github.com/TheBadFella/Pinchflat-NGX/pull/352):** Suggestions are displayed from highest to lowest score. Suggestions with the same score keep their relative order across refreshes when the same channels are shown. When more channels are available than the page can show, a refresh can select different channels.

**Available in 2026.11.3, [PR #355](https://github.com/TheBadFella/Pinchflat-NGX/pull/355):** Accept no longer removes the suggestion by itself. If you close New Source without saving, the channel stays in **Suggestions**. It leaves the list once a channel source for it is saved. On upgrade, suggestions that were accepted but never saved as a source return to the list. On 2026.11.2 and earlier, closing the form after Accept hides that channel from later scans.

**Available in 2026.12.0, [PR #363](https://github.com/TheBadFella/Pinchflat-NGX/pull/363):** Channels whose playlists you already have as sources are not suggested.

**Available in 2026.12.0, [PR #364](https://github.com/TheBadFella/Pinchflat-NGX/pull/364):** Featured scans include the owner channels of playlist sources, check each channel once, and pick sources in random order so repeated scans of larger libraries reach different channels.

**Available in 2026.12.0, [PR #378](https://github.com/TheBadFella/Pinchflat-NGX/pull/378):** A scan skips recently validated channels before choosing which candidates to validate. If a scan continues to find zero suggestions, look for `discovery_scan_completed` in the application logs. It shows how many candidates were found, checked, and added, along with counts for validation failures.

**Available in 2026.12.0, [tester follow-ups](https://github.com/TheBadFella/Pinchflat-NGX/pull/397):** Scans can check a different set of channels each time when more candidates are available than one scan can validate. The completion notice counts suggestions from the scan that are still eligible to appear.

**Available in 2026.12.0, [Discovery validation](https://github.com/TheBadFella/Pinchflat-NGX/pull/399):** Channel validation reads the channel page without inspecting its latest upload. The scan log includes `checked`, the number of channel lookups attempted, and `validated`, the number of distinct eligible channels returned by those lookups.

**Available in 2026.12.0, [PR #409](https://github.com/TheBadFella/Pinchflat-NGX/pull/409):** When **Discover Featured Channels** is enabled, a regular scan also reads the featured channels of up to 10 current suggestions, chosen at random each scan. These suggestions show "Featured by a suggested channel" as their evidence and score below channels featured or mentioned by your own sources. Regular scans stop within two steps of your sources. **Load more** can look further, as described below. This helps libraries where most channels your sources feature or mention are already subscribed.

**Available in 2026.12.0, [PR #428](https://github.com/TheBadFella/Pinchflat-NGX/pull/428):** Mention scans select up to 100 sources in random order rather than the first 100 by ID, so repeated scans of libraries over 100 sources reach different sources. Handle matching follows YouTube rules (3-30 characters starting with a letter or digit).

<a id="load-more-and-block-upcoming"></a>

### Load more and block channels

**Available in 2026.12.0, [discovery and indexing changes](https://github.com/TheBadFella/Pinchflat-NGX/pull/382).**

Discovery shows up to 12 suggestions on the first page, ordered by score. Click **Load more** to show the next saved suggestions. If all saved suggestions are visible, **Load more** queues a scan. Blocking a channel frees its slot for a saved suggestion or queues one scan if there is no replacement. **Blocked channels** is only a Discovery list. Click **Unblock** to let a channel appear again.

**Available in 2026.12.0, [PR #428](https://github.com/TheBadFella/Pinchflat-NGX/pull/428):** When **Load more** queues a scan and it finds no channel that was not already suggested, the status notice explains that Discovery reads your sources' descriptions and featured channels, so adding sources gives it more to work with.

**Available in 2026.12.0, [PR #466](https://github.com/TheBadFella/Pinchflat-NGX/pull/466).** After you reach the end of the saved suggestions, **Load more** checks up to ten suggestions that were found through featured channels. It starts with channels it has never checked and waits 24 hours before revisiting a channel. If those featured pages yield no eligible new suggestions, Discovery searches YouTube for video titles that name one of those channels in a collaboration. It validates new channels before showing them and skips saved, subscribed, and blocked channels. **Discover Featured Channels** must be enabled for this wider search. The number of results depends on the public links and videos available for those suggestions.

**Available in 2026.12.0, [PR #470](https://github.com/TheBadFella/Pinchflat-NGX/pull/470).** Discovery gives more weight to channels your sources feature, channels that several sources mention and channels that share topics with your library. Mention scans now read only descriptions from your sources and their saved metadata.

When a suggestion leads to another channel, Discovery checks the new channel against your library. It looks for one shared word in the channel name or two words in its description that match the same source. It ignores links, handles, short words and some common words. For collaboration searches, the channel name must follow a credit such as “with” or “featuring” in the video title.

The comparison runs locally using names and descriptions from up to 500 of the newest sources and up to 1,000 recently indexed video titles. If there are no usable words, Discovery relies on channel links and credits alone. A scan can return fewer results or miss channels that use different vocabulary.

Existing cards stay visible. To compare results, use **Scan now** and then **Load more** until a scan runs. Look at the new cards and use **Block** to hide any older suggestions you no longer want.

## Scheduled scans

Scheduled discovery is off by default.

1. Open **Settings** and choose the **Channel Discovery** group.
2. Enable **Enable Channel Discovery**.
3. Enable **Discover Channels from Mentions** and/or **Discover Featured Channels**. Those toggles do nothing until Channel Discovery itself is enabled.
4. Select **Save Settings**. On 2026.11.3 and later, use the [floating save card](Download-settings#upcoming-settings-save-controls).

The Discovery page shows whether scheduled scans, mention discovery, and featured discovery are enabled. Change those values in Settings, not on the Discovery page.

Featured discovery and validation call `yt-dlp` without using the YouTube API key. Mentions read source descriptions and source metadata already stored on this instance.
