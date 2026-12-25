# Campaigns and spend

Start with `get_campaign_check` for the whole shop. Compare `roasBefore` and `roas` for the
same campaigns. If `waiting` lists a reason, report it and withhold the ranking. Explain the
shop total with its three parts in `split`. The unlinked amount is already included. The
runner-up scenario never assigns this money to a campaign and never proves incremental lift.

Use `query_breakdown` by campaign for visits beside other traffic. Use `get_ad_spend` for cost,
impressions, clicks, visits, conversions and credited revenue at platform, campaign, ad set or ad
level. The report's total includes rows beyond the displayed list.

Use `get_creatives` for the pictures and videos themselves. It joins every ad that shows the same
one. `visitors`, `revenue` and `roas` are null where no visit carries the ad's ID. Say so and
quote `platform` as the platform's own claim. Before calling a creative worn out, read it again
with `creative` set to its `key` and compare the click rate of its `days`.

1. Read the selected period, currency and model. Confirm `connected`, then check freshness in
   `get_source_health`. An incomplete day or currencies in `unratedCurrencies` limit comparisons.
2. Identify rows by platform and ID. Identical campaign names can belong to different accounts.
   Clicks, link clicks and measured visits have different definitions. When spend has no joined
   visits, check the URL tags and redirects with `mirafive-campaign-links` before judging results.
3. Report the returned cost per conversion and ROAS beside the credited volume. Keep null rates
   unavailable. Model credit can be fractional. A few conversions make a ratio unstable.
4. Check `get_attribution` and `compare_attribution_models` by campaign before recommending a
   shift. Include what could not be credited. For a customer payback question, use `get_cohorts`
   and describe the cohort it actually covers.

`get_products` compares what each ad, campaign or landing page promotes with what the orders
credited to its visits bought, net of refunds, by product. It counts only visits that came
through an ad. An order shared with an organic or direct visit gives the ad only its own share.
Links whose `source` is `none` have no product yet: name them instead of guessing one, and
offer `mirafive-configure` to assign it.

A recent campaign's orders can still be refunded. Compare periods whose refunds have had time
to arrive, or say how recent the orders are. The platform's own purchase count is a separate
claim from the conversions MIRA credits. Never infer additional sales from a channel's
attributed share.
