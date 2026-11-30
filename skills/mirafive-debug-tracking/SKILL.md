---
name: mirafive-debug-tracking
description: Finds out why MIRA FIVE tracking is wrong and names the fix. Covers events that are missing or refused, a source that stays waiting or went quiet, visitors at the wrong consent tier or low consent coverage, revenue that is missing, counted twice or credited to no visit, the team's own visits and test traffic in the numbers, visits left out as bots, and personal data that was redacted. Use when the person says that events, visits, conversions or purchases do not arrive in MIRA FIVE (mirafive), that it shows fewer or more visits, orders or revenue than really happened (than the shop, the payment provider or another tool counts), that tracking stopped, or asks to check a project's setup or tracking. Use mirafive-install when nothing is installed yet, mirafive-track to add new events, mirafive-campaign-links when ad spend or UTM tags do not join visits, and mirafive-analyze for what the numbers mean once they are right.
license: MIT
---

# Debug MIRA FIVE tracking

A number is wrong, or nothing arrives. Find which step lost it: the code that sends, the ingest
that accepts, or the settings that count. Then name the fix, and make it only where it is yours to
make.

Answer in the person's language.

## 1. Start from the symptom and one call

Get the symptom in the person's words and one concrete case of it: which event, which page, which
order, since when. A case can be followed through; "the numbers are off" cannot.

Then `get_data_quality` for the project, with a range that covers the case. It grades every part
of the setup at once, failures first, each with its finding, its fix and the tool that shows the
detail. Follow its `fail` checks before its `warn` checks, and its own `fix` and `next` before
anything here. What each check means for tracking, and what its fix looks like in code:
[references/checks.md](references/checks.md).

Without MIRA FIVE's tools you can still debug the sending side (the table below, first column),
and the person reads Sources in the dashboard for the rest. Say how to connect the tools: the
`mirafive-install` skill has the line for each client.

Before you call a number wrong: reports for a period that is still running can be about a minute
behind, and money is credited to visits every few minutes. Look again before you dig.

## 2. Follow the symptom

| Symptom | Look at | Usual causes |
| --- | --- | --- |
| Nothing arrives; the source is `waiting` | The browser's network panel: is there a `POST` to `/v1/batch`, and what does it answer? For a backend: the check its package's guide names | No request: the SDK is not loaded on that page, the key's variable is empty in this build (a key that is inlined at build time needs a rebuild after the env file changes), or the page was opened without a real browser. 401: a wrong or revoked key, or a key of another project. 403: the page's address is none of the source's addresses, or a secret key sits in browser code. 402: collection is paused, see `get_usage` |
| It arrived before and stopped; the source is `quiet` | `get_source_health`: `lastEventAt`, then the deploys around that time | A release dropped the snippet or the provider, an env variable is missing in the new hosting, the key was rotated, the domain changed |
| Some events are missing | `get_source_health`: `ingestLast24h.refused`, then `get_rejected_events` for that source | The reason and the failing field are in the answer; [references/checks.md](references/checks.md) has the fix per reason |
| A server event never arrives | The server's logs for the SDK's error callback | The process ended before the batch went out (no flush at the end of a script or a serverless function), the secret key is not set in that environment, the SDK is switched off there |
| Visitors, but journeys of one day only; low consent coverage | `get_consent_coverage`, and `get_live` for a visit you make yourself | The banner's choice does not reach the SDK: a banner the site built itself without the SDK's consent call, or the consent set to a fixed value in code |
| Far fewer visitors than another tool shows | Where the SDK is loaded | It sits behind the banner's script blocking, so everyone who declines is missing. It belongs outside: MIRA FIVE decides by itself what each consent state allows |
| Revenue is missing | `get_source_health`: `revenueDropped`, and the `revenue_source` check | Revenue sent from the browser, which is stored without the money. A payment provider connected in test mode. No server source and no connector at all |
| Revenue is counted twice | `get_revenue` with view `ledger`: the two entries of one payment | A connector and the server both report the payment, and the server's entry does not carry the provider's id. A retried job without a stable id |
| A conversion is counted twice | `get_event_schema`: two names for one fact, or twice the expected count | The browser and the server both send the result. A result without a stable event id that a retry sent again |
| Revenue or conversions with no source | `get_attribution`: its uncredited revenue by reason, each with its fix | The payment names nobody. The payer never identified on the site. The server event lacks the visitor's id |
| The team's own visits, staging or localhost in the numbers | `query_metrics` by `hostname`, then `get_traffic_settings` | No internal IP range or team host is set. The production key is used in local development or on staging |
| Too many visits, direct traffic inflated | `get_event_schema`: `startsVisit` of frequent custom events; `query_metrics` by `referrer_domain` | A heartbeat or background event starts visits. A payment or sign-in page starts a new visit on the way back |
| Your own test visit shows nowhere | How you made it | A headless browser or a request without a browser's user agent is a declared bot: stored, in no report. Test with a real browser |
| Visits are left out as bots | The `bots` check and its networks | Real visitors behind a cloud network or a company gateway. The person decides whether to count them |
| Personal data was redacted, or ids became pseudonyms | `get_source_health`: `redacted`, `pseudonymizedIds`; `get_rejected_events` for where | An email in a URL, an event name or a property; an email or phone number used as the user id |

A symptom that is about ads, UTM tags or spend (the `spend_join` and `untagged_ads` checks) is
`mirafive-campaign-links`. A connector that fails to sync is `mirafive-configure`.

## 3. Prove the cause before you fix

Reproduce the one case: send the event once, in a real browser or with the real server path, and
watch it at each step (the request, `get_source_health`, the report). A fix for a cause you did
not see is a guess, and tracking bugs often have two causes at once.

A server the person started is theirs. When a fix needs a restart (an env variable, a rebuilt
bundle), say so and let them restart it; a second server on another port sends nobody's visits.

## 4. Fix what is yours, offer the rest

- **Code in this codebase** (a missing call, the wrong key variable, a missing flush, money sent
  from the browser, a missing stable id): fix it. Take the calls from the installed package's
  guide, `node_modules/@mirafive/<package>/AGENT_GUIDE.md` or
  `vendor/mirafive/<package>/AGENT_GUIDE.md`; `mirafive-track` has the rules for ids and money.
- **A setting of the project** (an address of the source, an internal IP range, a referral
  exclusion, counting suspected bots, whether an event starts a visit): say what you found and
  what you would change, then end your turn. Make the change only after the person's yes, with
  the values they gave: `update_source`, `update_traffic_settings`, `set_event_starts_visit`.
  Some of these reach into past numbers or cannot be undone for what arrived meanwhile;
  mirafive-configure has which, and how a confirmation works.
- **Consent** is never fixed by forcing it. If visitors decline, low coverage is the true number.
  Fix only what stops a given choice from arriving.
- **Past numbers.** A double or a test event that already counted is taken back with
  `retract_event`, one event at a time, which the person confirms. A real sale that was refunded
  gets a refund, never a withdrawal.
- **A leaked secret key** (the ingest saw it from a browser) cannot be fixed in code alone: the
  person rotates it in the dashboard now, then you remove it from the client code.

## 5. Check again, then report

Send the case once more and look at the same place that showed the fault. Then `get_data_quality`
again: the check that failed is `ok`, or the person knows why it is not yet.

Tell the person, in this order: what was wrong, in one sentence; the evidence (the tool and the
value); what you changed; what they have to do themselves; what stays as it is and why.

The whole setup, not one symptom ("is everything set up right?"): walk the steps of
[references/setup-check.md](references/setup-check.md) and give the checklist it ends with.
