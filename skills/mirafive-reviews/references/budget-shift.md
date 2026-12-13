# A budget decision

First ask what the shop wants to improve, its time horizon and any hard constraints. More
orders, more revenue after refunds and more new customers are different goals. Use the team's own
target if provided. Do not supply an industry benchmark or an invented spending amount.

## Can this evidence support a shift?

1. Select a period long enough for the usual delay to the order and for refunds to arrive. Check
   `get_data_quality` and `get_source_health`. Hold a verdict on rows with incomplete spend,
   failed joins, a material report backlog or insufficient tracking.
2. Read `get_ad_spend` by campaign. Give spend and outcome volume beside cost per conversion
   and ROAS. Flag `unratedCurrencies`, null ratios and very small volumes. Keep IDs distinct
   even when campaigns have the same display name.
3. Use `get_attribution` and `compare_attribution_models` for the same campaign dimension.
   Include unattributed outcomes. A ranking that changes with the allocation rule deserves
   a test before a larger allocation. Check missing tracking tags before calling spend wasted.
4. Use `get_cohorts` for the available acquisition and payback context. Apply a project figure
   only at project level. Speak of new customers only where the order history reaches far
   enough; a first order seen since the import can be a returning customer.

## Recommendation

Separate defensible findings from hypotheses. Say which campaign to investigate or keep steady,
the evidence, the main risk, and what would change your mind. When possible, propose a bounded
test using the team's constraints, a comparison group and a review after outcomes mature.
When attribution cannot answer the question of additional sales, say what an incremental test
would have to measure. A report alone never authorizes an ad account change.
