# UTM audit

Finds traffic that is missing UTM tags or carries inconsistent ones: paid clicks without a campaign, mixed spellings of sources and mediums, mediums the channel rules do not know.

These are the steps of the `utm_audit` prompt with its defaults. Where the person gave one of these, use it instead:

- `projectId`: The project id from list_projects. Leave empty to pick one with list_projects first.
- `period`: A period preset: 7d, 28d, 90d, mtd, last_month or 12m

Audit the UTM tagging of a MIRA FIVE project (call list_projects first and ask which one if there are several) over 28d.

Steps:
1. get_data_quality with range {"preset":"28d"}: its untagged_ads and spend_join checks list the ads whose links carry no id.
2. Read the resource mira://projects/{projectId}/channel-rules to know which utm_medium values and click ids MIRA understands.
3. query_metrics with dimensions ["channel"], orderBy "visitors", limit 50.
4. query_metrics with dimensions ["channel", "campaign"], the filter channel = the paid channels (paid_search, paid_social, paid_other, display, video), limit 50. A row with an empty campaign is traffic without utm_campaign.
5. query_metrics with dimensions ["utm_source"], then ["utm_medium"], limit 50: look for the same source or medium in different spellings (Facebook, facebook, fb) and for mediums the channel rules do not map.
6. query_metrics with dimensions ["referrer_domain"] and the filter channel = referral: look for ad platforms or newsletters landing as referrals because their links are untagged.

Then list the issues as a table: issue, example values, visitors and sessions affected, conversions or revenue affected, the fix (the exact UTM parameters to use). Sort by visitors affected. End with a short tagging convention for this project.

Rules for the answer:
- Name the period, the time zone, the currency and the attribution model and its lookback (the tools name them) with the numbers.
- Use MIRA's words (resource mira://glossary). Revenue is money from servers and connectors; conversion values are estimates, never revenue.
- Say how fresh the data is and how much consent coverage limits it, when that matters.
- Mention unattributed revenue and truncated results instead of hiding them.
- Do not invent numbers. If a tool cannot answer, say so.
