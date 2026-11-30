# Budget shift

Which campaigns (or channels) should get more budget, which less, and which need a fix before
anyone can tell. The answer is a recommendation with its evidence and its limits, never an order.

## Steps

1. **The period.** Long enough to hold conversions that have been paid: 28 days for a shop, 90 for
   a business whose customers pay weeks after the first contact, unless the person names one. Use
   the same period in every step.
2. **Can the numbers carry it?** `get_data_quality` for that period. Three checks decide what this
   report may say: `spend_join` and `untagged_ads` (spend whose links carry no id cannot be
   credited) and `attribution` (the share of revenue and conversions credited to a visit). Ads and
   campaigns they name go into "fix first", not into the ranking.
3. **Credit under every model.** `get_attribution` with `models: true` and `dimension: "campaign"`
   (`"channel"` when the question is about channels), with `metric` set to the project's main
   number. Per row it gives each model's conversions, revenue and ROAS on the row's spend.
4. **Cost.** `get_ad_spend` by campaign: spend, cost per conversion, the platform's own numbers
   beside MIRA FIVE's, customers acquired, CAC and payback, how each row joins visits (`join`) and
   its delivery status. For the campaigns that end up in the recommendation, the same at
   `level: "adset"` or `"ad"` with the campaign's id.
5. **What the customers were worth.** `get_revenue` with `view: "ltv"` by the same dimension, over
   an older and longer period (the customers acquired in the last 90 days or 12 months), so they
   had time to pay again: LTV so far, CAC and payback per row. Leave this step out when the project
   has no revenue in the ledger, and say that the recommendation rests on cost per conversion
   alone.
6. **A pipeline, where the project has one** (`list_funnels`): `get_funnel_report` broken down by
   campaign gives the cost per stage. For a lead business the cost of a qualified or won lead says
   more than the cost of a lead, so this step decides there.

Run every step that applies. Where one does not (no revenue in the ledger, no pipeline), say so
under what the recommendation rests on.

## Reading the models

- Strong under every model: the evidence does not depend on how credit is split.
- Strong under first touch, weak under last non-direct: it opens demand that other campaigns
  close. Cutting it shows up later, in their numbers.
- Strong only under last touch or last non-direct (retargeting, a brand search campaign): it
  closes demand that others opened. Whether more budget there buys more is not in the credit:
  that is a step to test, not a result.
- A row with an empty `value` is traffic without a campaign, not a campaign.

## Sorting the campaigns

- **More:** better cost per conversion (or ROAS, where revenue is the main number) than the
  account's total under the project's model, among the better campaigns under every other model
  too, with enough conversions to trust, and a payback the business can wait for. Ask what payback
  it can wait for when that decides it.
- **Less:** links that carry ids, a period long enough to be paid, and worse than the account's
  total under the project's model and among the weaker campaigns under every other model, or
  spent and credited nothing.
- **Fix first, no verdict:** a `join` other than `id`, spend that no visit names, a period too
  young to be paid (`paid_later`), or too few conversions to tell. Zeros on such a row are a gap
  in the data, not a result. `mirafive-campaign-links` fixes the links.
- **Hold:** good under one model and poor under another.

The account's total exists under the project's model only. Across models compare the campaigns
with each other, and check a "best", "weakest" or "only" against every row before writing it.

## What MIRA FIVE cannot tell

- Whether more budget buys more of the same: credit says what happened at this spend, not at
  twice the spend.
- Whether a campaign caused the sales it was credited with.
- What the ad platform will do with a new budget. MIRA FIVE changes nothing in an ad account.

So recommend a step small enough to take back, name the number to watch (cost per conversion on
the campaigns that changed) and when to read it again: after the time a conversion takes to be
paid, not the next morning.

## Shape of the answer

1. The recommendation in two or three sentences: more for which, less for which, what to fix
   first.
2. A table of the campaigns that matter: spend, credited conversions, cost per conversion, ROAS
   under the project's model, the lowest and highest ROAS (or conversions) across the models, LTV,
   CAC and payback where known, and the verdict (more, less, hold, fix first).
3. What it rests on: the period, the currency, the model and lookback, the share of revenue that
   is unattributed, the platform's numbers where they differ much, and that credit is not cause.
4. How to test it: the step, the number to watch, the date to look again.
