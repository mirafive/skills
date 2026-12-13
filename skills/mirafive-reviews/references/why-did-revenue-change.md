# Explaining a change

1. Confirm which measure moved. `query_metrics` shows the selected KPI and series. `get_revenue`
   separates gross payments, refunds and net revenue. A change in one can hide stability in the
   others. Its top products show whether one product carries the change.
2. Use the same dates for current and comparison values. Check the first affected day against
   source freshness, consent coverage, attribution coverage and missing currency conversions.
3. Split by one dimension with `query_breakdown`. Inspect the previous values and totals. Follow
   a plausible row with one filter and a new dimension, for example a channel split by landing page.
   Two overlapping splits describe the same change. Never add their differences.
4. Use `get_attribution` to check whether credit moved to or from the unattributed group.
   Use `compare_attribution_models` to see whether a channel conclusion depends on the model.
5. Compare volume with rate and average order value where the tool supplies them. A recent
   order can still be refunded, and a young cohort can still order again. Check `get_cohorts`
   for maturity.
6. Ask about a sale, a price change, a stock outage or a campaign only when it would
   distinguish the remaining explanations. A matching date is evidence of timing, not proof of
   cause.

Report the change, where it is visible and the first check most likely to settle the open question.
If the data conflicts, describe the conflict before giving advice.
