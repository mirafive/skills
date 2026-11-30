# The daily check

The glance a person takes several times a day: is the day on track, where does it come from, what
do the ads cost. Three or four calls, a short answer in the same shape every time, no review.

## Steps

All for the period the person names; without one, today.

1. **The key numbers.** For today, `get_live`: its `today` holds the project's numbers, the main
   one first, each against yesterday up to the same hour (`get_overview` for today compares with
   the whole of yesterday). For any other period, `get_overview`.
2. **Channel and source.** `query_metrics` by `channel`, then by `source`, ordered by the project's
   main number (`revenue` for a shop or a subscription business, `conversions` for a lead business
   or a publisher). Each row carries what the check needs: visitors, conversions, the conversion
   rate, revenue, and on paid rows spend and cost per conversion.
3. **The ads.** With an ad platform connected, `get_ad_spend` at `level: "ad"`. One day rarely
   holds enough conversions per ad, so read the ads over 7 days unless the person asks for today.

`get_data_quality` is not part of the glance. Call it when something looks wrong: no events today,
a source that brought visitors yesterday and none today, spend without visits.

## Reading it

- **Today is partial.** Compare it with yesterday up to the same hour, never with a whole day. Ad
  platforms report whole days: today's spend and cost per conversion are still filling up.
- **Each business by its own main number:**
  - a shop: revenue and orders today, the conversion rate per source, ROAS on the ads;
  - a subscription business: sign-ups or trials today and revenue; MRR is no daily number, ask for
    it by the month (`get_revenue` with `view: "mrr"`);
  - a lead business: leads and cost per lead. Its revenue pays in days or weeks later, so today's
    is near zero by design (`paid-later`): no ROAS verdict on a day;
  - an agency: one line per client project, each by that project's goal.
- **Cost per conversion needs conversions.** It is left out below one credited conversion; give the
  spend alone then. Next to a cost from a handful of conversions, give the count.
- **An ad with visits and conversions of 0 and a `join` other than `id`** has links without the
  ad's id: its credit cannot reach it. That is a tagging gap (the skill `mirafive-campaign-links`),
  not a failed ad.

## Shape of the answer

1. One line: the main number so far today, against yesterday at this hour.
2. The other key numbers in one line.
3. Sources: the top five as a small table (visitors, conversions, conversion rate, revenue, cost
   per conversion where there is spend).
4. Ads: the ones that spent most, with spend, conversions and cost per conversion, and the period
   they are read over.
5. One line only when something limits the numbers. No next steps unless asked.
