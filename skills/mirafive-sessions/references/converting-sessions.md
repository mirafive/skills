# Compare successful visits

1. Read the conversion definitions in `get_project`. Decide whether the question concerns
   any conversion or a specific action. A newsletter sign-up, a first order and a repeat order
   represent different outcomes.
2. Ask `list_sessions` for the relevant visits and again with `convertedOnly` for any
   conversion. To narrow to a particular event use `event_name` and check any conditions
   in `get_session`. Use a sequence for ordered steps or a longer completion window.
3. Use `query_breakdown` by landing page, device or channel with the same period and
   filters to check whether the pattern holds beyond the sample. Keep conversions and
   sessions that converted separate when one visit can complete more than once.
4. Sample both groups across dates. Inspect the event order before the conversion, looking
   for a path or action also present in visits without that outcome. Exclude confirmation
   pages and other actions that only become possible after success.

Give one testable pattern, its base counts and an alternative explanation. If only a few
visits support the pattern, present it as a lead to investigate.
