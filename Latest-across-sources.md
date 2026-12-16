# Check Latest across all sources

Available since **2026.10.16**. This guide applies to **2026.10.19**. Latest is the default Home tab and collects recently indexed media across sources, including media that has not been downloaded.

## Find recently discovered media

1. Open **Home > Latest**.
2. Choose **1 day**, **7 days**, or **Custom** for the indexed time range. On phones, open the filter sheet for the additional options.
3. For Custom, choose **From** and **To**. Both dates are included in the configured application timezone.
4. Choose a list or grid layout, and optionally group **By source**.
5. Open an item's source or media details, or use its available download/stop action.

The **1 day** range is the past 24 hours; **7 days** is the past seven days. The custom range uses calendar days in the timezone displayed by the filter. See [Environment variables](Environment-Variables#common-settings) for `TZ` and `TIMEZONE`.

## Indexed date is not publication or download date

The range filters **Indexed At**, when Pinchflat-ngx added the item to its library. An older video discovered today can appear in Latest even though it was published years ago.

**Sort by** can use **Indexed At**, **Upload Date**, or **Downloaded At**, with the selected order. Changing the sort does not change which field the date range filters. With **By source**, sources are ordered by their newest indexed item and the selected sorting applies within each source.

<a id="sorting-upcoming"></a>

**Available in 2026.11.3 ([#321](https://github.com/TheBadFella/Pinchflat-NGX/pull/321)):** the **Sort by** and **Order** menus are removed. In the list layout, click the **Upload Date**, **Indexed At** or **Downloaded At** column header to sort by that date; click it again to reverse the order. The highlighted header shows the current sort. The grid layout and phone cards have no headers, so they show one **Sort** menu whose choices name the date: **Recently indexed** (the default), **Oldest indexed**, **Newest uploads**, **Oldest uploads**, **Recently downloaded** and **Oldest downloads**.

## Read status before downloading

Latest includes status information rather than only completed downloads. Queued, running, downloaded, prevented or failed items can appear together. Available actions follow the item's state; a download action does not mean the item is already stored.

Other Home tabs remain available for focused views of pending, failed, active and downloaded work. If you cannot find an item in Latest, widen the indexed range or open its source. See [download recovery](Download-recovery) for failure/queue guidance and [retention and protection](Retention-and-protection) before manually downloading older videos.

<a id="excluded-upcoming"></a>

<a id="excluded-items-upcoming"></a>

### Excluded items

**Available in 2026.11.3, merged in [PR #296](https://github.com/TheBadFella/Pinchflat-NGX/pull/296), commit [`cbe4f8e`](https://github.com/TheBadFella/Pinchflat-NGX/commit/cbe4f8e0508ec24d4d80d82c810972c40fc92a22). Not included in stable 2026.11.2.**

In 2026.11.2, Latest can label an item **Pending** even though its source's rules mean it will never download, for example a Short on a media profile that excludes Shorts. The **Pending** tab already leaves those items out.

From this change, Latest leaves them out too. It lists items that are downloaded, waiting to download, prevented or failed. A new Home **Excluded** tab, after **Downloaded**, lists items the source's rules skip:

- the media profile's Shorts or livestream setting;
- the source's [title filter](Source-settings#test-a-title-filter) or the profile's duration limits;
- a publication date (upload date) before the source's [download cutoff](Retention-and-protection), for example a video published on 2026-10-15 when the cutoff is 2026-10-17;
- the source's availability policy, such as members-only media the source does not download.

Excluded items stay indexed and nothing is deleted. To get one anyway, use its download button, which forces that single download. Once the file is stored it appears under **Downloaded**, and on **Latest** when its indexed date is in the selected range. To include similar items automatically, change the profile or source rule instead. Items you prevented yourself and failed downloads stay on **Latest** and **Failed**, not under **Excluded**.

<a id="library-navigation-and-artwork-upcoming"></a>

<a id="exclusion-reasons-upcoming"></a>

### See why a video was excluded

**Available in 2026.12.0, [source filters and exclusion reasons](https://github.com/TheBadFella/Pinchflat-NGX/pull/381).**

On **Home > Media History > Excluded**, each item shows the first rule that blocked its automatic download. If the reason is a download cutoff, Pinchflat-ngx displays the video's publication date and the source's cutoff date. Use the **Exclusion Reason** column on larger screens or **Sort by exclusion reason** in the card view.

From [PR #400](https://github.com/TheBadFella/Pinchflat-NGX/pull/400) (upcoming), a source with both text filters set to **OR** shows **Title or description filter**. With **AND**, the reason names the filter that did not match: **Title filter**, or **Description filter** when the title matched. See [Title & Description Filter](Source-settings#title-and-description-filter-upcoming).

## Library navigation and artwork

**Available in 2026.11.3, merged in [PR #211](https://github.com/TheBadFella/Pinchflat-NGX/pull/211), commit [`7367896`](https://github.com/TheBadFella/Pinchflat-NGX/commit/73678960d5fd89e3e3a803345c3f142c0ef40fdc). Not included in stable 2026.11.2.**

Home keeps **Latest**, **Pending**, **Failed** and **Downloaded**. Its profile, source, download and library-size counts appear in one compact strip. From [PR #236](https://github.com/TheBadFella/Pinchflat-NGX/pull/236), commit [`8d99f67`](https://github.com/TheBadFella/Pinchflat-NGX/commit/8d99f6742bf91b644cd2b0dcf3012b3931890084), that strip is two by two on a phone and one row on a wider screen, with title-size numbers. History cards and rows show [saved video thumbnails](Download-settings#library-thumbnails-upcoming); the **Action** column is hidden when no listed item has a task with an available stop action.

When **Latest > 1 day** has no results, the message reads **Nothing was indexed in the past 24 hours.** Choose **Show past 7 days** to widen the indexed-date range, or **View downloaded** to open completed downloads. These links only change the view; they do not index sources, queue downloads or alter files. Other empty date ranges keep their existing message.

<a id="activity-upcoming"></a>

### Activity

Open **Activity** in the sidebar for **Active Tasks**, **Job Queue** and **System Health**. Existing operational Home bookmarks redirect as follows:

| Existing URL | Destination |
| --- | --- |
| `/?tab=active-tasks` | `/activity?tab=active-tasks` |
| `/?tab=job-queue` | `/activity?tab=job-queue` |
| `/?tab=system-health` | `/activity?tab=system-health` |

Opening `/activity` without a tab selects **Active Tasks**. The page uses the same management authentication and migration gates as Home. Moving these views does not change jobs or queue settings. For troubleshooting, see [Diagnostics](Diagnostics) and [download recovery](Download-recovery).

<a id="global-search-upcoming"></a>

## Global search

Use **Search** in the sidebar or phone bar, or press `Ctrl+K` (`⌘K` on Mac). **Everything** lists matching sources before media. Search by a channel name to find its videos as well as the source. When the video for a single-video source appears in Everything, the results omit the duplicate source entry. Type a page name to find a sidebar destination. When the search field is empty, Everything and Pages and actions show only the Add a source quick action. Clearing the query brings that action back ([PR #353](https://github.com/TheBadFella/Pinchflat-NGX/pull/353)). This is upcoming on `dev` in [the Sources and search follow-up](https://github.com/TheBadFella/Pinchflat-NGX/pull/350).

[All feature guides](Pinchflat-ngx-Features)
