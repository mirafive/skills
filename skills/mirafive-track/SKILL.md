---
name: mirafive-track
description: Adds tracking calls to code that already has the MIRA FIVE SDK. Covers custom events and their names, identify with the app's own user id, groups for B2B accounts, revenue sent from the server in minor units with a currency, stable ids so that nothing counts twice (entryId, eventIdFor), passing the visitor's anonymousId to the server so a purchase joins its visit, events that start no visit, survey answers ("How did you hear about us?"), and withdrawing an event. Use before writing any code that sends an event, a user or money to MIRA FIVE (mirafive), for example when the person wants a sign-up, lead, booking, order, purchase, subscription payment or refund to show up there, wants to track or measure something people do, or wants users identified. Use mirafive-install first when the SDK is not in the codebase, mirafive-configure to make an event count as a conversion or to connect Stripe or Shopify, and mirafive-debug-tracking when events that are sent do not arrive or count twice.
license: MIT
---

# Track with MIRA FIVE

Adding events, identify and revenue to a codebase that already sends to MIRA FIVE. The calls
themselves are short. What goes wrong is where a fact is sent from, and whether it counts once.

Answer in the person's language.

## 1. Read what is there

1. Find the installed package and how the codebase calls it: search for `mirafive`. No SDK in the
   codebase: `mirafive-install` first.
2. Read the guide of the installed version: `node_modules/@mirafive/<package>/AGENT_GUIDE.md` or
   `vendor/mirafive/<package>/AGENT_GUIDE.md` (an older version: the `README.md` beside it). Take
   every call, option and variable name from it. This skill decides what to send and from where;
   the guide says how.
3. With MIRA FIVE's tools: `get_event_schema` shows the events that arrive already, with their
   properties, and `get_source_health` shows the sources and, under `connectors`, a connected
   payment provider. Reuse an existing event name instead of adding a second one for the same
   thing. Without the tools, ask the person which payment provider the business uses.

## 2. Decide where each fact is sent from

| The fact | Sent from | Why |
| --- | --- | --- |
| A page view, engaged time, an outbound click, a download, a form submit | nowhere: the browser SDK sends them by itself | Code for them would count them twice |
| Something a person does in the page that has no result yet (opened the pricing page, started the sign-up) | the browser | Only the browser saw it |
| A result (a sign-up, a lead, a booking, an order) | the server, once, where the record is written | The server knows it happened; a browser can be closed, blocked or replayed |
| Money | the server, or no code at all | A public key can never create revenue |
| Who the person is | both: the browser on sign-in, the server with each result | The browser links the device, the server's word is the one money follows |

A result sent from the browser and again from the server counts twice. Pick the server.

**Money has a question before any code: does a connector deliver it?** A connected payment
provider (Stripe, a Shopify store) already brings every payment, refund and renewal. Then the
server sends no amounts. Its job is to say who paid: the provider's customer id in `identify`, on
the server (the guide shows `externalIds`). Connecting a provider is `mirafive-configure`. Send
revenue from code only for money no connector sees, such as invoices from the business's own
billing, and read [references/money-and-ids.md](references/money-and-ids.md) before you write it.

## 3. Write the calls

For every event you add:

- **Name it** for what happened, in lowercase with underscores, object first and the verb in the
  past: `trial_started`, `quote_requested`, `order_paid`. What varies goes into properties, never
  into the name. Rules and edge cases: [references/naming.md](references/naming.md).
- **Keep personal data out** of names, properties and URLs. An email, a name or a phone number
  goes into the traits of `identify`, which are stored encrypted. MIRA FIVE removes personal data
  it finds elsewhere.
- **Identify with the app's own user id**, the one the database uses, never an email. In the
  browser when the person signs in, and reset on sign-out. On the server, pass that same id with
  every result.
- **Give every result a stable id** from the record it stands for, with the SDK's `eventIdFor`:
  the key `lead:8841:created` gives the same id on every retry and in every SDK. A job that runs
  twice then counts once, and the event can be withdrawn later.
- **Join the result to its visit.** The browser SDK exposes the visitor's anonymous id. Send it
  along with the request that creates the result and set it as `anonymousId` on the server event,
  beside the user id. It is absent without analytics consent: then send the event without it,
  never with an id of your own making.
- **Mark what the person did not cause.** An event from a timer, a background sync or a playing
  video carries `$non_interaction: true` in its properties, so it starts no visit.
- **Let the calls run on their own.** They return nothing, never throw and batch by themselves.
  The guide says where a flush belongs (the end of a script or a serverless function), and nowhere
  else.

Examples for a SaaS product, a shop, a lead business and an agency:
[references/examples.md](references/examples.md).

**Asking "How did you hear about us?"** is the business's own form question, sent as a survey
answer: where to ask, the options, and how a later answer names its order are in
[references/survey.md](references/survey.md).

## 4. What code cannot do

- **A conversion is a setting.** An event counts as a conversion once the project says so. Tell
  the person which of the new events are results, and that `mirafive-configure` makes them count.
- **A secret key never passes through you.** Server calls read it from the environment, where the
  person put it. If the backend has none yet, the person creates a server source in the dashboard
  (Sources, "Add server").
- **Withdrawing.** A lead that turned out to be spam or a duplicate, or a test order, is taken
  back from the server with the SDK's `retract` and the id the event was sent with, which is why
  results get stable ids. One event by hand: `retract_event`, which the person confirms.

## 5. Check each new event

Trigger each one once, the way a person would, then:

1. `get_event_schema` with range `{"preset":"7d"}`: the name is there, with the properties and
   value types you meant.
2. `get_source_health`: for the source, `ingestLast24h.refused` is empty, and `redacted`,
   `revenueDropped`, `droppedPropertyKeys` and `pseudonymizedIds` did not rise. Each of them names
   a mistake in the call: `get_rejected_events` shows the failing field, and
   `mirafive-debug-tracking` has the causes.
3. For money, `get_revenue` with view `ledger`: the payment is there once, with the right amount
   and currency. Trigger the same payment a second time: it must still be there once.
4. Withdraw what the test created (`retract` with the reason `test`, or `retract_event`), so test
   leads and orders stay out of the person's numbers.

Without MIRA FIVE's tools, ask the person to look at Events and Sources in the dashboard.

Done when every new event passed 1 and 2, money passed 3, and the test data is withdrawn. Then
tell the person what each event is called, where it is sent from, and which ones they should make
conversions.
