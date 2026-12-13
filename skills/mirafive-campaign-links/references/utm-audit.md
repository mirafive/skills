# Audit campaign tagging

1. Confirm a project, date range and time zone. Use 28 days if the person left the
   period open and say so. Read `get_data_quality` for `spend_join`, `untagged_ads`,
   `connectors`, `currency` and `spend_drift`.
2. Use `query_breakdown` by `channel` and examine the actual paid channels. Run a
   breakdown by `campaign` with a channel filter for each channel in question. Inspect
   missing campaign values and truncated tables. Use paging for complete counts.
3. Compare `utm_source` and `utm_medium` in separate breakdowns. Look for duplicate
   spellings, empty values, unresolved macros and paid traffic tagged as organic. Check
   `get_project` for a custom rule that explains a difference.
4. Use `get_ad_spend` at campaign level. Narrow ad sets or ads with `campaignId`.
   Compare the same provider account and project dates. Inspect the destination of the
   ads with spend and no observed match. Missing consent, a redirect or unavailable
   tracking may leave the relationship unknown.
5. For a sample visit confirm where the browser lands and what the project stored.
   Where a link can be corrected, preserve its working platform and analytics parameters.
   For existing history, explain separately what a channel rule could change.

List the affected campaign, evidence, proposed repair, person responsible and a test for
the next click. Keep reported cost separate from revenue and estimated conversion value.
A missing spend match leaves return on that spend uncertain.
