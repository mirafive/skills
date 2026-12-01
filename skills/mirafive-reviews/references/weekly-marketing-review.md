# Weekly marketing review

Last week's marketing in one page: the key numbers against the week before, what drove the change, the best and weakest channels, campaigns and landing pages, data caveats and next steps.

These are the steps of the `weekly_marketing_review` prompt with its defaults. Where the person gave one of these, use it instead:

- `projectId`: The project id from list_projects. Leave empty to pick one with list_projects first.

Write the weekly marketing review for a MIRA FIVE project (call list_projects first and ask which one if there are several).

Steps:
1. get_briefing with range {"preset":"7d"}: the key numbers against the week before, the top channels, campaigns and landing pages, the channels that moved the main number, the findings and every data check that warns or fails, which limits the numbers below.
2. query_metrics with dimensions ["campaign"], range 7d, orderBy the briefing's leading number, limit 15: the campaigns past its top five.
3. get_pages with view "landing", range 7d, when a landing page needs more than the briefing shows.

Then write:
- three headline numbers with their change against the previous 7 days;
- what moved them, as channels and campaigns with their share of the change;
- the best and the weakest channel, campaign and landing page, with a reason from the data;
- data caveats (freshness, coverage, unattributed revenue);
- at most three concrete next steps.

Rules for the answer:
- Name the period, the time zone, the currency and the attribution model and its lookback (the tools name them) with the numbers.
- Use MIRA's words (resource mira://glossary). Revenue is money from servers and connectors; conversion values are estimates, never revenue.
- Say how fresh the data is and how much consent coverage limits it, when that matters.
- Mention unattributed revenue and truncated results instead of hiding them.
- Do not invent numbers. If a tool cannot answer, say so.
