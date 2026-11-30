# Several projects at once

An agency reading its clients, or a company with several products or shops. For one client's
written report use the skill `mirafive-reviews`.

## What differs per project

Every project has its own currency, time zone, goal, attribution model, lookback and day revenue
counts on. So:

- **Never add money across projects** unless they share a currency, and say so when you do. No
  conversion at a rate of your own.
- **Never rank projects by one number when their goals differ.** A shop leads with revenue, a lead
  business with leads and cost per lead. Compare each project with its own period before, and rank
  by the change of each one's main number.
- **"Today" and "this week" are per project:** the dates in each answer are in that project's time
  zone.
- **Caveats are per project.** One client's week is too young to be paid (`paid-later`), another's
  tracking began after the comparison period (`not-comparable`): carry each flag on its own line,
  never as a footnote for all.

## Steps

1. `list_projects`: the organizations and projects this connection reads, each with its goal. A
   client that is missing was not picked for this connection; the person adds it in MIRA FIVE,
   under AI assistants.
2. With more than a handful of projects and no selection named, ask which ones, or say that you
   start with the key numbers of each.
3. Per project, one `get_overview` for the same period. That is the whole first pass.
4. Go deeper (channels, campaigns, data quality) only on the projects that stand out or that the
   person names. Before a project's numbers go into a decision or a report, run its
   `get_data_quality`.

## Shape of the answer

One line per project: its name, its main number with the change against its own period before,
cost per conversion or ROAS where it has ad spend, and at most one flag (a failed check, still
being paid, no comparison). Then two or three sentences on which projects need a look and why.
Keep each client's numbers in its own line or section: a text that goes to one client holds no
other client's data.
