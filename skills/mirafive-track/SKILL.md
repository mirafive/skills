---
name: mirafive-track
description: Adds tracking calls to a shop's code that already has the MIRA FIVE SDK. Covers custom events and their names, identify with the shop's own customer id, paid orders and refunds sent from the server in minor units with a currency, stable ids so that nothing counts twice (entryId, eventIdFor), passing the visitor's anonymousId to the server so an order joins its visit, events that start no visit, survey answers ("How did you hear about us?"), and withdrawing a test order. Use before writing any code that sends an event, a customer or money to MIRA FIVE (mirafive), for example when the person wants an order, a refund, a checkout step or a newsletter sign-up to show up there, wants to track or measure something shoppers do, or wants customers identified. Use mirafive-install first when the SDK is not in the codebase, mirafive-configure to make an event count as a conversion or to connect Stripe or Shopify, and mirafive-debug-tracking when events that are sent do not arrive or count twice.
license: MIT
---

# Track with MIRA FIVE

Adding events, identify, paid orders and refunds to a shop's codebase that already sends to MIRA
FIVE. The calls
themselves are short. What goes wrong is where a fact is sent from, and whether it counts once.

Answer in the person's language.

## 1. Read what is there

1. Find the installed package and how the codebase calls it: search for `mirafive`. No SDK in the
   codebase: `mirafive-install` first.
2. Read the guide of the installed version: `node_modules/@mirafive/<package>/AGENT_GUIDE.md` or
   `vendor/mirafive/<package>/AGENT_GUIDE.md` (an older version: the `README.md` beside it). Take
   every call, option and variable name from it. This skill decides what to send and from where;
   the guide says how.
3. Use `get_event_schema` for existing event names and `verbose` for a limited sample of
   property names and types. Check `list_sources` for a connected payment provider before
   sending money. Reuse the name for the same action. Without MCP confirm the payment
   source with the person.

## 2. Decide where each fact is sent from

| The fact | Sent from | Why |
| --- | --- | --- |
| A page view, engaged time, an outbound click, a download, a form submit | nowhere: the browser SDK sends them by itself | Code for them would count them twice |
| Something a shopper does in the page that has no result yet (filtered a collection, applied a coupon, started the checkout) | the browser | Only the browser saw it |
| A result (a paid order, a newsletter sign-up) | the server, once, where the record is written | The server knows it happened; a browser can be closed, blocked or replayed |
| Money | the server, or no code at all | A public key can never create revenue |
| Who the customer is | both: the browser on sign-in, the server with each order | The browser links the device, the server's word is the one money follows |

A result sent from the browser and again from the server counts twice. Pick the server.

**Money has a question before any code: does a connector deliver it?** A connected Shopify store
already brings every order and refund; so does a connected Stripe account for an own checkout.
Then the server sends no amounts. For Stripe its job is to say who paid: the Stripe customer id in
`identify`, on the server (the guide shows `externalIds`). Connecting either is
`mirafive-configure`. Send revenue from code only for orders no connector sees, such as a checkout
on a payment provider without a connector, and read
[references/money-and-ids.md](references/money-and-ids.md) before you write it.

## 3. Write the calls

For every event you add:

- **Name it** for what happened, in lowercase with underscores, object first and the verb in the
  past: `checkout_started`, `newsletter_subscribed`, `order_paid`. What varies goes into properties, never
  into the name. Rules and edge cases: [references/naming.md](references/naming.md).
- **Keep personal data out** of names, properties and URLs. An email, a name or a phone number
  goes into the traits of `identify`, which are stored encrypted. MIRA FIVE removes personal data
  it finds elsewhere.
- **Identify with the shop's own customer id**, the one the database uses, never an email. In the
  browser when the customer signs in, and reset on sign-out. On the server, pass that same id with
  every order. A guest checkout has no customer id: send its order with the `anonymousId` alone.
- **Give every result a stable id** from the record it stands for, with the SDK's `eventIdFor`:
  the key `order:8841:paid` gives the same id on every retry and in every SDK. A job that runs
  twice then counts once, and the event can be withdrawn later.
- **Join the result to its visit.** The browser SDK exposes the visitor's anonymous id. Send it
  along with the checkout request and store it on the order, then set it as `anonymousId` on the
  server event, beside the customer id. It is absent without analytics consent: then send the event without it,
  never with an id of your own making.
- **Mark what the person did not cause.** An event from a timer, a background sync, a playing video,
  a section that came into view or a page that is left carries `$non_interaction: true` in its
  properties, so it starts no visit and leaves the bounce rate alone.
- **Let the calls run on their own.** They return nothing, never throw and batch by themselves.
  The guide says where a flush belongs (the end of a script or a serverless function), and nowhere
  else.

Examples for a shop with its own checkout, a checkout on Stripe and an agency with several shops:
[references/examples.md](references/examples.md).

**Asking "How did you hear about us?"** is the business's own form question, sent as a survey
answer: where to ask, the options, and how a later answer names its order are in
[references/survey.md](references/survey.md).

## 4. What code cannot do

- **A conversion is a setting.** An event counts as a conversion once the project says so. Tell
  the person which of the new events are results, and that `mirafive-configure` makes them count.
  A paid order counts through its revenue; a newsletter sign-up is a step on the way to one.
- **A secret key never passes through you.** Server calls read it from the environment, where the
  person put it. If the backend has none yet, the person creates a server source in the dashboard
  (Sources, "Add server").
- **Withdrawing.** A test order or a duplicate event is taken back from the server with the SDK's
  `retract` and the id the event was sent with, which is why results get stable ids. A real order
  that was refunded gets a refund, never a retract. A separate payment recorded by a provider
  remains independent.

## 5. Check each new event

Use a controlled test project. Trigger one action at a time.

1. Check the SDK response and error callback. For `get_source_health` match the
   `ingest` row by `sourceId`. Inspect `accepted`, `duplicates`, `rejected`,
   `revenueDropped` and `droppedPropertyKeys`. Use verbose output for pseudonymized IDs.
   Investigate surprises before sending another batch.
2. Use `get_event_schema` to check the event name after processing. Property names and
   types come from a limited sample in verbose mode. Verify the actual payload locally
   without printing personal data or secrets.
3. Verify the payment in the project's revenue report. In a test environment, retry
   the identical business event with the same event ID, original time and payment entry
   ID. Confirm one counted payment and the expected change in `get_revenue`. Keep
   test-mode provider data separate from live totals.
4. For synthetic SDK data use the server's `retract` with the original ID and reason
   `test`. Check the reports after processing. A real refund needs its own ledger entry.

Without MCP use the dashboard's Events and Sources pages. Report which checks passed,
what remains uncertain and which actions are candidates for conversions.
