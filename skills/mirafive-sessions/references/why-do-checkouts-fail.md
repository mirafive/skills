# Trace a failed step

1. Ask which event proves success if the project has several outcomes. An order may arrive
   from the order import or the server after the visitor closes the tab, and an express
   checkout can skip steps. Check `get_event_schema` and the
   conversion definitions in `get_project` before calling an exit a failed payment.
2. Use `get_funnel_report` with the saved sequence, or use the known start and success
   events for a temporary one. State whether it follows visits or people, the entry period
   and the completion window. Recent entrants can still finish.
3. For the step that lost the most entrants, run `get_signals` for its exact path.
   Compare the same device class for the affected and earlier periods. If dates differ,
   name them. A repeated click is evidence of interaction, not proof of a broken button.
4. Filter `list_sessions` by the step event or path. Read `get_session` for visits
   ending there and for visits that went on. Look for an error just after submission,
   a return to the same field, a redirect or an absent success event.
5. For a visual hypothesis check `get_heatmap`. A payment handoff to another domain
   can be invisible. For a missing outcome compare `get_revenue` and event collection
   before suggesting a layout change.

Give the measured drop, which evidence supports the likely explanation, what still needs
reproduction and the first test to run. Do not assign a financial loss to a signal.
