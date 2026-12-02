# Why did revenue change?

Breaks the change in revenue between a period and the one before into its drivers in one call: channels, campaigns, landing pages, countries and devices under the project's model, volume against value per order, the spend and the notes beside it; then refunds from the ledger.

These are the steps of the `why_did_revenue_change` prompt with its defaults. Where the person gave one of these, use it instead:

- `projectId`: The project id from list_projects. Leave empty to pick one with list_projects first.
- `period`: A period preset: 7d, 28d, 90d, mtd, last_month or 12m

Explain why revenue changed for a MIRA FIVE project (call list_projects first and ask which one if there are several), comparing 28d with the period before.

Steps:
1. list_changes with drivers: true, metric "revenue" and range {"preset":"28d"}: the change, and per split (channel, campaign, landing page, country, device) the drivers with their delta and share, the other rows and what no row carries, which add up to the change; volume against value (more orders or conversions against a higher value per order or conversion); the spend and the campaigns whose spend moved; the notes of both periods. Name the attribution model with every credited number. If it has notComparable, say why and stop.
2. For the channel that carries most of the change: list_changes with drivers: true, the same range and metric, and within {"dimension":"channel","value":<its key>}: its campaigns, landing pages, countries and devices.
3. Read each split's unattributed part: a change there is a tracking question, not a marketing one.
4. get_revenue with the same range: gross, refunds and disputes, net revenue and orders on the payment day. Revenue in step 1 counts on the project's revenue day, so the totals can differ: say which one a number is.

Then answer in this order: the change in one sentence; the two or three drivers that explain most of it, with numbers and their share; volume or value; what is noise or tracking; what to check or do next.

Rules for the answer:
- Name the period, the time zone, the currency and the attribution model and its lookback (the tools name them) with the numbers.
- Use MIRA's words (resource mira://glossary). Revenue is money from servers and connectors; conversion values are estimates, never revenue.
- Say how fresh the data is and how much consent coverage limits it, when that matters.
- Mention unattributed revenue and truncated results instead of hiding them.
- Do not invent numbers. If a tool cannot answer, say so.
