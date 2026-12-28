# Should a shop match a 15% price drop?

A 250 g bag of coffee appears at 85,000 VND in today's synthetic catalog snapshot, down from 100,000. The owner sells it for 99,000. The [BCM Product Offer Actor](https://apify.com/bcm98/bcm-product-offer) can answer two separate questions: did the *same* offer change, and what is the lowest candidate consistent with this shop's stated margin?

## Start without running anything

1. Open [the sample input](sample-input.json). Both captures are fictional, use the same URL, SKU and offer ID, and declare the price in VND. The URL under `.example` is a source label, not a site to visit.
2. Read [the actual report produced offline by the release](sample-report.json). The first row compares `100000` with `85000`, a difference of `-15000`, or `-15.00` percent. It points back to each capture's price. No tokens, login, credit card or live request are needed to read these files.
3. Check the scenario: `(70,000 + 1,000) ÷ (1 − 0.05 − 0.15) = 88,750`. Rounded up to the merchant's 1,000 VND price step, the floor is **89,000 VND**. Matching 85,000 instead would leave only 9,750 VND after the declared costs, or about 11.47%. At 89,000 the estimate is 13,550 VND, about 15.22% (report truncation). This is contribution before unmodelled costs, not net profit.

## Use your own authorized captures

- Start with one SKU and one offer. Replace `baseline_pages` with your earlier capture and `pages` with your newer capture. Use the same page URL, stable SKU/offer identity, one currency and comparable terms. The caller supplies the order; the Actor does not authenticate timestamps.
- Set `changes_only: true` and the threshold string `alert_min_percent: "5"` for a 5% threshold. Leave off `promotion_rules` if you don't want to send margin assumptions. When using them, replace **all** sample costs and fees, including the source URL, offer ID, currency and SKU. Shipping, tax, returns and overhead are not guessed.
- In the [Actor](https://apify.com/bcm98/bcm-product-offer), review the input and pricing before starting a real run. Read `status` and `result.rows`. No earlier snapshot is different from "no changes"; an incomparable offer is not evidence of a discount. An empty filtered list is not proof all offers were valid: check summary and issues.
- One successful run has a **USD 0.001 custom fee**, plus actual Apify platform usage. An unsuccessful attempt may still use platform resources. There is no automatic change to your shop.

## Reuse it

[Manual n8n workflow](n8n-workflow.json) · [Make blueprint](make-blueprint.json) · [API and MCP setup](integrations.md). The templates submit the fictional snapshots, not a live retailer. Before setting up any schedule, replace sample data with a source you have rights to, check one output, choose a budget and keep cost assumptions private.

[Watch the 24-second silent demo](product-offer-demo.mp4) · [Vietnamese subtitles](demo-vi.srt). This is an illustrated walkthrough of the offline sample report, not a recording of a live customer run.
