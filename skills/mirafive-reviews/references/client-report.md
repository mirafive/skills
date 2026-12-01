# Client report

An agency's report for one client: what the marketing brought in a period, what drove it, what
comes next. The client reads it, so it uses plain words and the client's own main number. One
project per report; for a look across all clients use the skill `mirafive-analyze`.

## Steps

1. **The client and the period.** `list_projects` for the client's project, its goal, currency and
   time zone. Without a period named: last month against the month before.
2. `get_data_quality` for the period.
3. **The key numbers.** `get_overview` for the period with the comparison. For a seasonal business
   whose project is old enough, ask whether the same period a year earlier is the better
   comparison.
4. **Where it came from.** `query_metrics` by `channel`, then by `campaign`, each ordered by the
   project's main number: visitors, conversions, conversion rate, revenue, and on paid rows spend,
   cost per conversion and ROAS.
5. **The ads**, with an ad platform connected: `get_ad_spend` for the spend per platform and the
   platform's own numbers beside MIRA FIVE's. Clients often hold the platform's numbers in their
   hands: explain the gap once, in one sentence.
6. **Pages.** `get_pages` for the landing pages.
7. **By the kind of business:**
   - a subscription business: `get_revenue` with `view: "mrr"` for MRR and its movements;
   - a lead business with a pipeline (`list_funnels`): `get_funnel_report` for how the period's
     leads moved through the stages. What the period's cases are worth is the "Pipeline value"
     (`get_overview`), and never revenue: only its paid part is money.
8. **What happened in the period.** `list_annotations` for what the team noted (a launch, a price
   change), `list_changes` for the weeks that stood out.

## What goes in, and what stays out

- Work the agency did appears only where a note in MIRA FIVE or the person names it. Never
  describe work that is not in the data.
- The agency's fee and hours are not in MIRA FIVE: leave them out, or ask.
- No other client's numbers, no personal data, no person named.
- A number without a comparison says why in the client's words: "tracked since" with the date, "these
  leads have not paid yet". Never 0 and never a percent in its place.
- A check of `get_data_quality` that failed is the client's business too: one plain sentence on
  what it limits and who fixes it.

## Shape of the answer

1. **Title:** the client, the period as dates, the currency.
2. **Summary**, three sentences: the main number and its change, what drove it, what comes next.
3. **Key numbers** as a table: the main number first, each with the period before and the change.
4. **Channels** and **campaigns**, a table each: spend, conversions, cost per conversion, revenue
   and ROAS where the project has them. Name the unattributed amount under the table.
5. **What was done and what followed**, only from notes or what the person said.
6. **What limits these numbers:** in plain words, two or three lines at most.
7. **Next:** three steps at most, each tied to a number above.

Write it in the client's language.
