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

## Read status before downloading

Latest includes status information rather than only completed downloads. Queued, running, downloaded, prevented or failed items can appear together. Available actions follow the item's state; a download action does not mean the item is already stored.

Other Home tabs remain available for focused views of pending, failed, active and downloaded work. If you cannot find an item in Latest, widen the indexed range or open its source. See [download recovery](Download-recovery) for failure/queue guidance and [retention and protection](Retention-and-protection) before manually downloading older videos.

[All feature guides](Pinchflat-ngx-Features)
