# Ad creative change detector for Meta ad exports

Two carousel ads can have **the same headlines and the same URLs but point shoppers to different pages**. This example catches that change without fetching any ads.

[Open Ad Compact on Apify](https://apify.com/bcm98/bcm-ad-compact) · [24-second demo](ad-creative-diff.mp4) · [Example input](input.json) · [Actual result](report.json)

## Follow the evidence

| Headline | First export | Second export |
|---|---|---|
| Tea Tin | /tea | /coffee |
| Coffee Tin | /coffee | /tea |

In the sample, ad `700` belongs to advertiser `4200`. The two headline-to-URL pairs changed, so the Actor reports `changed_fields: ["card_layout"]`. Open `/previous/ads/0/snapshot/cards/1` and `/current/ads/0/snapshot/cards/1` in the input to see the exact source records. The result says **what changed**, not which page is commercially “correct.”

**Try without running anything:** compare [the two snapshots](input.json) with [the resulting dataset](dataset-output.json). Both are synthetic. The real offline run emitted one summary and three item rows:

| Ad | What the report says | Why it matters |
|---|---|---|
| 700 | Changed | The carousel pairs changed. |
| 703 | New in this export | It wasn't in the earlier snapshot. |
| 702 | Missing from this export | Absence here is not proof of a stopped campaign. |
| 701 | Unchanged (counted, not emitted) | Repeated rows and whitespace differences don't trigger a creative-change alert. |

Advertiser `42009` did not match `4200`. The summary counts one unchanged ad even though `changes_only: true` leaves it out of the item rows.

## Run it with your records

1. Open the Actor's **Input**, switch to JSON and paste the sample, or substitute your own exports. Use the tool only on ad records you're authorized to process; never include access tokens, customer details or sensitive data in the input.
2. Set the exact numeric advertiser ID as a **string**. Set actual capture times with timezone; mark each snapshot complete only if ingestion completed. The scope must correspond to genuinely identical filters and coverage in both snapshots. A missing scope/completeness match is a reason to withhold change claims, not something to override.
3. If you choose to incur a platform run, start it once. Wait for success, then check the report’s own status: require `ok` and `result.comparison.mode == "comparable_snapshots"` before treating results as differences. Evidence is in the default store’s `REPORT` and item-level data is in the run’s dataset.

**Price:** $0.001 per successful run plus actual Apify platform usage, billed separately. No monthly or per-row event fee. A run that fails validation or cannot compare can still consume platform resources. No ad collection, image/video comparison, campaign performance scores, ROAS prediction, external LLM or automatic campaign edits.

[Use with n8n, Make, REST or an AI agent](integrations.md). Importing a template does not schedule a run. The deterministic fixture and published sample reports can be read without an account.
