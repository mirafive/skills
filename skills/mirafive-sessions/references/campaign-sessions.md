# Follow traffic from a campaign

1. Use `query_breakdown` by `campaign` to identify the exact stored name. If the same
   name appears on several platforms, narrow by source or medium too. Check the requested
   project and time zone before treating an empty result as zero traffic.
2. Apply the same campaign filter to `query_metrics`, a breakdown by `landing_page` and
   `list_sessions`. Name the scope. A campaign attached to a visit and credit received for a
   later payment answer different questions. Use `get_attribution` for the latter.
3. Compare entry pages, device mix and conversions with the baseline for the same dates.
   When there is enough traffic, compare like devices and landing pages. Use `get_session`
   on a few recent visits with contrasting outcomes to look for evidence of a mismatch
   between the ad and the page.
4. `get_signals` can narrow to a channel, page and device. Avoid presenting a channel's
   signals as campaign-specific. Verify campaign membership in the session details.

Report counts, the most common entry and next action supported by the evidence, one
anonymous example and a practical change to test.
