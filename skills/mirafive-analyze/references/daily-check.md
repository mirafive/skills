# A daily check

1. Choose the shop's project from `list_projects`. Use `get_project` for its time zone, currency
   and conversions. In an agency workspace, keep the client name next to the project.
2. For a partial day use `query_metrics` with today's range and `same_elapsed`. For yesterday,
   compare a full day with a full day. For a named week, choose explicit dates in project time.
3. Lead with revenue and its matching comparison, paired with the sales count. Name refunds
   when they moved the day, and ad spend with the returned cost per conversion where the shop
   advertises.
4. If the change matters, check `get_source_health` and `get_data_quality` before interpreting
   it. A quiet source, a reporting backlog or a late spend sync may explain incomplete totals.
   Then use `query_breakdown` to find the channel or landing page worth inspecting.

A useful answer fits in a short paragraph. State how much of the day has elapsed, the current
measure and comparable earlier value, one caveat and the next check if needed. Avoid forecasts
from a partial day. If the comparison is missing, give the observed count alone.
