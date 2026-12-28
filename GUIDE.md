# Find the 15% price drop, not the 15% change in the wrong product

A useful price alert answers four questions: **which offer, in which currency, changed from what to what, and where is the evidence?** Two different prices on a webpage are not, by themselves, evidence of a price change.

Consider a fictional 250 g bag of Lotus coffee listed in two authorized snapshots:

| Snapshot | Variant | Currency | Current offer |
| --- | --- | --- | ---: |
| Before | LOTUS-250 / retail | VND | 100,000 |
| After | LOTUS-250 / retail | VND | 85,000 |

The difference is −15,000 VND. Divide that by the original 100,000 VND to get **−15%**. That is a meaningful candidate for an alert. If the second row is EUR, a different pack size or an offer with no price, the right response is *review*, not “15% cheaper.” If the original price is zero, a percentage decrease is undefined.

**Try this in your own workflow**

1. Start with two snapshots of product data you are authorized to use. Keep the product/variant identifier, source reference and currency with the price. Don't upload customer or order records.
2. Open [BCM Product Price & Offer Change Auditor](https://apify.com/bcm98/bcm-product-offer). Inspect the example, inputs, pricing and permissions before starting any run. To test your own change, put the older snapshot under `baseline_pages` and the newer snapshot under `pages`. Keep the URL, SKU, offer identifier and currency consistent.
3. Review the old and new amount, whether the offers match, and the source supporting the change. Send a notification to your own dashboard only after the match is trustworthy. Do not automatically change retail prices based on one alert.

**Why not simply match 85,000?** For a unit cost of 70,000 VND, a fixed fee of 1,000 VND, a 5% selling fee and a 15% target margin, the illustrative floor is (70,000 + 1,000) ÷ (1 − .05 − .15) = 88,750 VND. If prices are set in 1,000 VND increments, that rounds **up to 89,000 VND**. This is a contribution estimate based on supplied costs, not net profit or an instruction to reprice.

**Which tool if you have something else?**

| What you already have | What the tool gives you | Successful-run event fee (USD) |
| --- | --- | ---: |
| Authorized HTML snapshots | [Web-to-AI](https://apify.com/bcm98/bcm-web-ai): Markdown and chunks that refer back to their source | $0.0005 |
| Caption cues in SRT, WebVTT or JSON | [Caption-to-AI](https://apify.com/bcm98/bcm-caption-ai): chunks with time references, not speech transcription | $0.0005 |
| HTML and a sitemap you want to compare | [Site Link & Sitemap Auditor](https://apify.com/bcm98/bcm-site-index): link and indexability findings within supplied evidence, not a site-wide live crawl | $0.001 |
| Product pages or structured offer snapshots | [Product Price & Offer Change Auditor](https://apify.com/bcm98/bcm-product-offer): comparable offers, price changes and provenance | $0.001 |
| Two authorized ad-data snapshots | [Ad Dataset Precision & Compact](https://apify.com/bcm98/bcm-ad-compact): changed, new and missing records with deduplication, not ad-spend estimates | $0.001 |

BCM98 makes these paid Actors. Fees above are for one successful run, not per item. Actual Apify platform usage is additional under your plan. Reading the examples does not start a run. No external advertising, checkout, audience data or third-party sign-in is needed to understand the example.
