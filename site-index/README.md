# Find sitemap / noindex conflicts before a release

Your launch page is listed in the sitemap. Its HTML still says `noindex`. Which one should change? Use [BCM Site Link & Sitemap Auditor](https://apify.com/bcm98/bcm-site-index) to compare your **supplied HTML and XML snapshots** and see the evidence before deciding. No crawler, search-ranking estimate or AI model required.

[Watch the 28-second demo](demo/release-check.mp4) · [View its findings card](demo/two-findings.png)

**Try without an account or a paid run:** open [sample input](examples/input.json) and [actual sample findings](examples/report.json). Two fictional pages and one sitemap produce two findings:

| Evidence | What a release owner can do |
|---|---|
| `/launch` appears in `sitemap.xml`, but its supplied HTML head contains `noindex`. | If the launch page should appear in search, remove an unintended staging directive. If the page should stay private or unlisted, review its sitemap membership instead. |
| The home snapshot links to `/retired`; a supplied dated status record says HTTP 410. | Review the observed date. If the record still holds, replace or remove the home-page link. No HTTP status is guessed for other URLs. |

Compare the [fixed input](examples/input-fixed.json) with its [actual second report](examples/report-fixed.json). The same release now has **0 findings in this sample**, not a clean bill of health for a live website. All domains and HTTP observations in the demo are fictional. No site was contacted.

### Use your own snapshot

1. Export HTML for the pages you own or can audit and XML for their sitemap. Remove private URLs, personal information and credentials. Use the same origin and include the entry page if you want to see sampled click paths.
2. On the [Actor's Store page](https://apify.com/bcm98/bcm-site-index), use `examples/input.json` as the input shape; replace its sample content. `data_authorized: true` confirms that you may process it.
3. A live run is optional and may incur charges: **$0.001 per successful run plus actual Apify platform usage**. No monthly or per-result custom fee. Review your account and cost limits before choosing to run.
4. When the run succeeds, open its **Dataset**. `summary` shows the counts; `item` rows with `payload.record_type: "findings"` identify the issue. Match each numeric `node` to the `id` in that same run's node rows to recover the URL. A complete JSON report is available as the `REPORT` key in the run's default key-value store.

**Scope:** up to 20 same-origin HTML snapshots, eight sitemap files and 300 supplied HTTP observations per bounded input (1 MiB compact JSON limit). This is neither an autonomous link crawler nor Google Search Console. A missing snapshot is not evidence that a page returns a 404. An empty findings list doesn't prove that a page is indexed.

**Automation:** see [n8n, Make, MCP and API](WORKFLOWS.md). Offline previews contain real, previously computed example output, no token or public Actor call.
