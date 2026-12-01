# Why did revenue change?

Breaks the change in revenue between a period and the one before into its drivers: channel, campaign, landing page, country and device, and volume against value per conversion.

These are the steps of the `why_did_revenue_change` prompt with its defaults. Where the person gave one of these, use it instead:

- `projectId`: The project id from list_projects. Leave empty to pick one with list_projects first.
- `period`: A period preset: 7d, 28d, 90d, mtd, last_month or 12m

Explain why revenue changed for a MIRA FIVE project (call list_projects first and ask which one if there are several), comparing 28d with the period before.

Steps:
1. get_briefing with range {"preset":"28d"}. Note revenue, conversions and visitors with their change, and the findings. If revenue is 0 in both periods, say so and stop.
2. Read its data checks that warn or fail: a quiet source, a failing connector or a drop in attributed revenue can explain a change on its own. Check this before blaming marketing.
3. query_metrics with orderBy "revenue" and the comparison, once for each of the dimensions ["channel"], ["campaign"], ["landing_page"], ["country"], ["device_type"]. For each row compute the change (revenue minus previous revenue) and its share of the total change.
4. Split the total change into volume (more or fewer conversions) and value (revenue per conversion).
5. Compare unattributed revenue between the periods: a change there is a tracking question, not a marketing one.

Then answer in this order: the change in one sentence; the two or three drivers that explain most of it, with numbers; what is noise or tracking; what to check or do next.

Rules for the answer:
- Name the period, the time zone, the currency and the attribution model and its lookback (the tools name them) with the numbers.
- Use MIRA's words (resource mira://glossary). Revenue is money from servers and connectors; conversion values are estimates, never revenue.
- Say how fresh the data is and how much consent coverage limits it, when that matters.
- Mention unattributed revenue and truncated results instead of hiding them.
- Do not invent numbers. If a tool cannot answer, say so.
