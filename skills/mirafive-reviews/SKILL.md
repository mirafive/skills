---
name: mirafive-reviews
description: Writes the recurring marketing reports from MIRA FIVE through its MCP tools, each with fixed steps and a fixed shape. Covers the weekly marketing review, why revenue, leads, orders or sign-ups went up or down between two periods, which campaign or channel should get more or less budget, and an agency's report for a client. Use when the person asks for a review, report, summary or recap of a week or month, asks why a number changed, dropped or grew, asks where to move ad budget or which campaign to scale, cut or pause, or asks for a client report. For a single number or a quick look use mirafive-analyze. For what visitors did on the site use mirafive-sessions.
license: MIT
---

# Recurring reports from MIRA FIVE

Four reports. Each has its steps and the shape of its answer in a reference file: read the file of
the report that was asked for, then follow its steps in order. This file holds what the steps do
not say: what to check before a report's headline, and what a report may claim.

| Asked for | Report | Steps and shape |
| --- | --- | --- |
| A review, recap or summary of the week | Weekly review | [references/weekly-marketing-review.md](references/weekly-marketing-review.md) |
| Why revenue (or leads, orders, sign-ups) went up or down | Why a number changed | [references/why-did-revenue-change.md](references/why-did-revenue-change.md) |
| Where the budget should go, which campaign to scale or cut | Budget shift | [references/budget-shift.md](references/budget-shift.md) |
| A report for a client, or for a month | Client report | [references/client-report.md](references/client-report.md) |

Parameters are in the tool schemas and definitions in the resource `mira://glossary`. The skill
`mirafive-analyze` has the rules for stating any number and what each note of an answer means; they
hold here. Without it, read `mira://glossary` for each id in an answer's `glossary` before you
write.

## Before the headline

1. **The project.** `list_projects` once: its goal decides the report's main number, revenue for a
   shop or a subscription business, conversions and what one cost for a lead business or a
   publisher. Lead the report with it, and rank rows by it.
2. **Tracking before marketing.** The data checks for the report's period come before any
   explanation: the briefing's own where the steps start from `get_briefing`, else
   `get_data_quality`. A source that went quiet, a connector that stopped, or a falling share of
   revenue credited to a visit can make the whole change on its own: then that is the headline, at
   the top and never in a footnote, and no channel is blamed for it.
3. **Is there a change to explain?** Read the key numbers' answer for these before writing one:
   - `notComparable` with `paid_later`: the period is too young to be paid. The report has no
     revenue change and no ROAS verdict. Say that its revenue is still being paid and about how
     long that takes, and build the report on conversions and cost per conversion. A week of a
     lead business is nearly always in this state; "why did revenue drop?" then gets this as its
     answer, followed by what happened to the leads.
   - `notComparable` with another reason: that number has no earlier value. It gets no change, no
     driver and no "new". Say since when it is tracked.
   - `previousAsOf`: the earlier period's revenue is counted at the same point of its life. Call
     the comparison "at the same point".
   - `pipelineValue` (in a briefing, the number `pipeline_value`): what this period's cases are
     worth, paid money plus the open cases' expected value; its `open` part is what they may still
     bring. Its earlier value counts those cases at the same point of their life, so the change is
     fair; past days still change until their cases close. Only its `paid` part is money.
   - a note that the period is not credited yet: wait a few minutes and ask again before ranking
     channels.

## What a report may claim

- **Drivers add up or say what they leave.** For each driver give its own change and its share of
  the total change. Say what the named drivers leave unexplained. A change in unattributed revenue
  is a tracking question, never a channel's.
- **Counts beside percents.** A change that rests on a handful of conversions is noise: write
  the two counts ("from 3 orders to 5"), not the percent alone.
- **A superlative is checked against every row.** "Best", "weakest" and "the only one" hold for
  the metric named, over all rows of the answer, or they are left out.
- **Credit is not cause.** A channel "was credited with" the change. A recommendation says what
  the credit suggests and how to test it.
- **What the team noted.** `list_annotations` for the period: a launch, a price change or a
  newsletter beside the week it happened in explains more than a breakdown does. Without a note,
  never guess what the team did.
- **Next steps: three at most**, each tied to a number of the report. A step that changes
  something in MIRA FIVE names the skill for it (`mirafive-configure`, `mirafive-campaign-links`,
  `mirafive-debug-tracking`); a step in an ad account is the person's.
- **Only numbers a tool returned**, each with its period, currency and attribution model. No
  benchmark, no forecast, no reason the data does not show. Where a tool cannot answer, say so.
- **Consent limits journeys, not counts.** Every visit and conversion is counted. Without consent
  a journey ends with the day, so less of the revenue finds its visit: say that, never that the
  numbers cover the consented part only.
- **Times of day in the project's time zone.** Instants in an answer are UTC: convert them or
  leave the time out.
- **Note ids stay out of the text.** `paid-later` is for you; the reader gets "these leads have not
  paid yet".

## Per report

- **Weekly review.** The steps compare the last 7 days with the 7 before. When the person means
  calendar weeks, or wants several weeks side by side, `list_changes` has each finished week
  (Monday to Sunday) against the one before, with the channels that moved it. One page.
- **Why a number changed.** The steps are written for revenue. For a lead business, or whenever
  revenue has no comparison, run the same steps on conversions: order the breakdowns by
  conversions and split the change into visitors and conversion rate instead of volume and value.
- **Budget shift.** MIRA FIVE has credit, cost and payback, not saturation or incrementality: the
  report recommends a step that can be taken back and names the number to watch.
- **Client report.** The reader is the client, not the agency: plain words, their main number,
  one project per report.

Answer in the person's language with the dashboard's words (`mira://glossary`).
