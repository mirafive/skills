# Setup check

Checks a new project's setup: sources sending data, the domains, conversions and revenue defined, consent coverage, unexpected hostnames and self-referrals, and offers the fixes.

These are the steps of the `setup_check` prompt with its defaults. Where the person gave one of these, use it instead:

- `projectId`: The project id from list_projects. Leave empty to pick one with list_projects first.

Check the setup of a MIRA FIVE project (call list_projects first and ask which one if there are several).

Steps:
1. list_projects: the project's domains, currency, time zone and when the first event arrived.
2. get_data_quality: its graded checks start the checklist. Every tracking source should be receiving, and a server source or a payment provider matters for revenue; get_source_health shows each source in detail. Without a connected ad platform (Meta Ads, Google Ads) there is no spend by channel; Search Console adds Google search clicks. They are connected in the dashboard under Sources, not through an AI assistant.
3. get_event_schema with range {"preset":"7d"}: which events arrive, whether $pageview is there, whether revenue events ($revenue) come from a server.
4. list_conversions: are conversions defined, do their events actually arrive, and which frequent events (candidates) look like results that should count (a sign-up, a booking, a purchase)? If the project has no goal yet (list_projects) and no conversions, ask what it is for (shop, saas, leads, content) and set it with update_project: it switches on the arrived events that fit and names them.
5. get_overview with range 7d: consent coverage and whether conversions and revenue are above 0.
6. query_metrics with dimension "hostname", then with dimension "referrer_domain": hostnames that are not the project's domains (staging, previews) and referrals from the project's own domains or a payment provider (missing referral exclusions: get_traffic_settings lists the project's own, mira://projects/{projectId}/channel-rules the defaults).

Then give a checklist: each item passed, warning or failed, with the evidence and the fix. Put failures first.
Offer to apply the fixes you can make (create_conversion, update_traffic_settings for a missing referral exclusion, update_project for a missing domain). Make a change only after the person agrees; changes need the write permission.

Rules for the answer:
- Name the period, the time zone, the currency and the attribution model and its lookback (the tools name them) with the numbers.
- Use MIRA's words (resource mira://glossary). Revenue is money from servers and connectors; conversion values are estimates, never revenue.
- Say how fresh the data is and how much consent coverage limits it, when that matters.
- Mention unattributed revenue and truncated results instead of hiding them.
- Do not invent numbers. If a tool cannot answer, say so.
