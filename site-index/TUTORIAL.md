# A two-minute preflight for a static site release

Before publishing, export the landing page and one destination it links to. Export the sitemap from the same build. You don't need a production crawl to catch a staging directive accidentally shipped with that release.

1. Open [the two-page fixture](examples/input.json). Its sitemap lists `/launch`; search that page's supplied HTML for `noindex`. Both statements can be true, and only the site owner can say which is intended.
2. Open [the resulting report](examples/report.json). Look for `sitemap_page_declares_noindex_in_head`. Follow the finding's numeric `node` to the matching `id` in `result.nodes`. Now you know the actual page and which supplied sitemap described it.
3. The second finding, `supplied_http_error_for_link_target`, has a date and a referring page. This example has a synthetic HTTP 410 for a retired collection. In real use, attach a recent observation; missing response data means “unknown,” not “broken.”
4. Compare [the edited input](examples/input-fixed.json): the home page no longer links to the retired collection, and the launch page no longer declares noindex. [The second output](examples/report-fixed.json) shows 2 → 0 findings **for these inputs only**. Inspect your own release and recheck stale status observations before copying the fix.

The [BCM Actor](https://apify.com/bcm98/bcm-site-index) takes a bounded snapshot, not a mandate to crawl. The sample reports are free to read. An optional live run costs $0.001 per success plus actual Apify platform usage.
