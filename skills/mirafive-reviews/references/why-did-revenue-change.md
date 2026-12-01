# Why did revenue change?

Breaks the change in net revenue between a period and the one before into its drivers: channels and campaigns under the project's model, the weeks it moved in and the notes beside them, refunds, and volume against value per order.

These are the steps of the `why_did_revenue_change` prompt with its defaults. Where the person gave one of these, use it instead:

- `projectId`: The project id from list_projects. Leave empty to pick one with list_projects first.
- `period`: A period preset: 7d, 28d, 90d, mtd, last_month or 12m

Explain why revenue changed for a MIRA FIVE project (call list_projects first and ask which one if there are several), comparing 28d with the period before.

Steps:
1. get_revenue with range {"preset":"28d"}: gross, refunds and disputes, net revenue and orders against the period before, on the payment day. If net revenue is 0 in both periods, say so and stop.
2. get_attribution with the same range, dimension "channel" and metric "revenue". Take the attribution model (model.id) and the lookback (lookbackDays) from its answer and name both with every credited number. For each row compute the change (revenue minus previous revenue) and its share of the total change. Its revenue counts on the project's revenue day, so its total can differ from get_revenue's: say which one a number is.
3. For the one or two channels that carry most of the change: get_attribution with dimension "campaign" and a filter on that channel.
4. Compare unattributed revenue and the coverage between the periods: a change there is a tracking question, not a marketing one.
5. list_changes with the same range: the weeks the number moved in and the channels that moved it.
6. list_annotations with the same range: notes (a campaign started, a price changed, a source began sending) in those weeks.
7. Split the change in net revenue into volume (orders), value per order, and refunds and disputes.

Then answer in this order: the change in one sentence; the two or three drivers that explain most of it, with numbers; what is noise or tracking; what to check or do next.

Rules for the answer:
- Name the period, the time zone, the currency and the attribution model and its lookback (the tools name them) with the numbers.
- Use MIRA's words (resource mira://glossary). Revenue is money from servers and connectors; conversion values are estimates, never revenue.
- Say how fresh the data is and how much consent coverage limits it, when that matters.
- Mention unattributed revenue and truncated results instead of hiding them.
- Do not invent numbers. If a tool cannot answer, say so.
