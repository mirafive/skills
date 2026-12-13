# Weekly marketing review

Use the last completed Monday through Sunday in the project's time zone for “last week”.
For a rolling seven days, include the actual dates and say whether today is still running.

1. Call `get_briefing` for the dates. Request detail when a channel, campaign or entry page
   matters. It returns the busiest rows, so do not equate first place with greatest revenue.
2. Check `get_findings` for observations the reports support. Preserve the comparison and
   the scope of each finding. A finding by itself cannot explain why a change happened.
3. Use `query_breakdown` by channel, campaign or landing page when a top list hides the change.
   Select the relevant sort. Use `get_attribution` for channel credit, including unattributed
   outcomes. If paid traffic matters, inspect `get_ad_spend` for cost and missing rates.
4. Choose one follow-up: refunds and top products from `get_revenue`, an acquisition cohort
   from `get_cohorts`, or the checkout sequence in `get_funnel_report`.

Lead with the primary outcome and comparison. Give the supporting change and the strongest
limitation. Finish with one action and the observation that would make the team reconsider it.
