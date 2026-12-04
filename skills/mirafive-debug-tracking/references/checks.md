# The checks of `get_data_quality`, read for tracking

`get_data_quality` returns one graded list. Each check carries its own `finding`, `fix` and `next`
in words: read those first. This file adds what they do not say: which checks are about the
tracking code, what the fix looks like there, and which belong to another skill.

## Contents

- Grades
- `tracking`: is anything arriving
- `ingest`: what was refused or lost
- Refusal and redaction reasons
- `revenue_source`: can there be revenue
- `attribution`: revenue and conversions without a visit
- `consent`: how many visits can be linked
- `bots`: visits left out
- Checks that belong elsewhere

## Grades

`fail` means numbers are missing or wrong now. `warn` means they are limited: say so with every
number the check touches. `skip` means the check does not apply to this project (no ad spend, no
revenue): no fault. On a project that was installed today, `warn` on revenue and attribution is
the normal state.

## `tracking`: is anything arriving

Per source: `receiving`, `quiet` (nothing for three days) or `waiting` (never an event).

- **No tracking source at all:** nothing is installed. `mirafive-install`.
- **`waiting`:** the key in the code is not this source's, the code is not deployed, or nobody
  opened the site since. Find the key the code uses and compare its start with the source's.
- **`quiet`:** it worked and stopped. Compare `lastEventAt` with the deploys: a release that
  dropped the SDK from the layout, a missing env variable on the new hosting, a rotated key.
- A server source that only reports purchases is quiet on a slow week without any fault. Ask
  whether there were sales before you treat it as broken.

## `ingest`: what was refused or lost

The last 24 hours: accepted and refused events, events waiting to be written, batches that never
arrived, revenue sent with a public key, secret keys seen from a browser.

- **Refused:** `get_source_health` has the count per source and reason, `get_rejected_events` the
  newest samples with the failing field. The reasons are below.
- **Revenue sent with a public key:** the event is kept, the money is not. Move the revenue call
  to the server, or connect the payment provider.
- **A secret key sent by a browser:** the key is public now. The person rotates it at once; then
  remove it from every client bundle and public env variable and put the new one on the server
  only.
- **Lost batches from one source:** requests that never reached MIRA FIVE. In a browser: an ad
  blocker or a page that unloads before the send. On a server: a process that exits without the
  flush its guide asks for.
- **Events waiting to be written** count in no report yet and are written by themselves. Nothing
  to fix.

## Refusal and redaction reasons

| Reason | What happened | Fix in the code |
| --- | --- | --- |
| `invalid` | The event does not fit the wire format. The sample's `detail` names the field | Usually a float or a string as an amount, a missing currency, an id that is too long, or too many properties on one event. An SDK refuses most of these before sending and reports them to its error callback: read that log |
| `reserved` | A custom event with a name that starts with `$` | Rename it. `$` names are MIRA FIVE's own |
| `forbidden` | A public key sent what only a server may send: revenue, a touchpoint other than a survey answer, a withdrawal | Send it from the server with the secret key |
| `too_old` | A public key sent an event dated days before it arrived | A wrong device clock or a very old offline queue. A backfill of past events goes through the server |
| `origin_mismatch` | The public key was used on a page whose address is not one of the source's | A preview, staging or second country domain: add it to the source's `otherDomains` with `update_source`, after the person agrees. An unknown site using the key: nothing to fix, that is what the check is for |
| `secret_key_in_browser` | A browser sent the secret key | Rotate, then remove from client code (above) |
| `rate_limited` | More events than the source may send in a short time | A loop or a per-frame event in the code. Send the fact once |
| redacted: `email`, `phone`, `iban`, `card` | The event is stored; the personal data in it was replaced | Find where it enters: a query string with an email, a property with free text, an event name built from input. Personal data belongs in the traits of `identify` |

Two more counters of `get_source_health` are mistakes in calls, not refusals:

- **`pseudonymizedIds`:** an email or a phone number was sent as `user_id`, `anonymous_id` or
  `group_id` and is stored as a pseudonym. Send the app's own id.
- **`droppedPropertyKeys`:** the project reached its limit of distinct property keys, and new keys
  are dropped. Look for a key with a changing part (`item_4711`) and move that part into the value.

## `revenue_source`: can there be revenue

`ok` when a server source has sent an event or a payment provider is connected live. Otherwise
every revenue number is zero. A provider in test mode is stored and never counted: that is
correct, and the fix is the live connection. A business that counts only leads can leave this
check as it is; say so instead of adding revenue code nobody asked for.

## `attribution`: revenue and conversions without a visit

The share of revenue and conversions that was credited to a visit, and the largest gap by reason.
`get_attribution` lists every reason with its amount. What each one means in code:

| Reason | Fix |
| --- | --- |
| The payment names nobody | The revenue call or the provider's customer carries no person. Pass the app's user id with the payment, or link the provider's customer id to the user with `identify` on the server |
| No visit of the payer on record | The person paid, but their visits are not theirs: the site never identified them. Call `identify` in the browser on sign-in or at checkout with the same id the server uses, and pass the visitor's `anonymousId` with the server event |
| The visits were before the lookback | A setting, not code: `mirafive-configure` |
| It came before tracking began, or is too old | Nothing to fix |
| Not credited yet | Wait a few minutes |

A visitor who gave no consent that links visits stays in "no visit on record". That part is the
true number, not a fault.

## `consent`: how many visits can be linked

The share of sessions with consent. A low share is a fault only when it does not match what
visitors choose. Test it: make a visit, accept the banner, and read your visit's `consent` in
`get_live`. `none` after accepting means the choice does not arrive:

- **A banner the site built itself:** its accept and decline handlers must call the SDK's consent
  call. The guide of the installed package names it.
- **A known banner (CMP):** the SDK follows it by default. Look for a consent option set to a
  fixed value in the SDK's setup, and for MIRA FIVE listed in the CMP under a category visitors
  rarely accept.
- **A server event** carries the consent the code passes. A fact only the server knows keeps the
  default; an event that describes what a visitor did passes what the banner recorded.

`get_consent_coverage` shows the share by week and lists the days that fell clearly under it in `lowDays` (`days: true` for every day): a drop on one day points at a release.

## `bots`: visits left out

Visits without consent, from a hosting network, that show no sign of a person are left out of
every report. The check warns when the same networks also send engaged visits, because people may
be among those left out (a company gateway, a remote desktop in the cloud). Counting them again is
`update_traffic_settings` with `countSuspectedBots`, it changes past numbers, and it is the
person's decision. Uptime monitors and crawlers are meant to stay out.

## Checks that belong elsewhere

- **`connectors`, `spend_drift`:** a connector's sync and its stored spend. `mirafive-configure`.
- **`spend_join`, `untagged_ads`:** ad spend that joins no visit because links carry no ids.
  `mirafive-campaign-links`.
- **`currency`:** an amount without an exchange rate yet. It resolves by itself.
