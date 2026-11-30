# Campaigns and spend

What a campaign, an ad set or an ad cost and what it was credited with. A decision to move budget
is a report of its own: the skill `mirafive-reviews`.

## Which report

| Wanted | Report |
| --- | --- |
| Campaigns beside all other traffic: visitors, conversion rate, credited conversions and revenue, spend, cost per conversion, ROAS | `query_metrics` by `campaign` (or `channel`, `source`) |
| Ad sets and ads, clicks and cost per click, the platform's own numbers beside MIRA FIVE's, customers acquired, CAC and payback, how spend joins visits | `get_ad_spend`; narrow to one campaign's ad sets or ads with its id |
| The same campaigns under every attribution model | `get_attribution` with `models: true` |
| What the customers a campaign acquired paid over time | `get_revenue` with `view: "ltv"` |

## Reading it

- **Name the model.** Conversions, revenue, ROAS and cost per conversion on a campaign are credit
  under one attribution model. Another model moves them; say which one the answer used.
- **Where money comes in later, ROAS of a recent period is too low by design.** With `paid_later`
  in `notComparable`, judge campaigns by conversions and cost per conversion (`paid-later`).
- **No cost per conversion below one credited conversion.** The field is null or left out: give
  the spend alone, never 0 and never "infinite". Under a model that splits credit a campaign can
  hold a fraction of a conversion.
- **A cost from few conversions is noise.** Give the count beside it, and prefer a longer period
  to a verdict.
- **`join` says whether credit can reach a row.** `id`: the links carry the ad's id. `name`: only
  the campaign joins, so its ads show no visits and no credit. `none`: nothing joins. Zeros on a
  row that is not joined by id are a tagging gap, never a result; the answer's coverage lists the
  ads to fix, and `mirafive-campaign-links` fixes them.
- **Spend that is on no row is still spent.** The flexible report's total spend is its rows plus
  what spent and was credited nothing (`idle`), campaigns no visit names (`unspent`) and rows past
  the limit (`pastLimit`). Say what the listed rows leave out.
- **Two sets of numbers.** The platform's conversions and value follow its own attribution setting,
  which the answer names; MIRA FIVE's follow the model. Report both with whose they are
  (`platform-numbers`); the gap is no error.
- **CAC and payback** count customers from the revenue ledger. A CAC without payback months means
  not paid back yet, not never. On a short or recent period one customer makes a CAC of the whole
  spend: read them over months.
- **A status other than active** (a paused or ended campaign) belongs beside its numbers.

MIRA FIVE reads ad platforms and changes nothing in them: pausing an ad or moving budget is the
person's step in the ad platform.
