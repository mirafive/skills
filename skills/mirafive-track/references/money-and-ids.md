# Money and ids

Read this before you write a revenue call. The installed package's guide has the call's exact
shape; these are the rules that decide whether the number is right.

## Contents

- Who sends the money
- The amount
- `entryId`: one payment, one entry
- `eventIdFor`: one fact, one event
- Refunds and subscriptions
- Who paid
- Withdrawing

## Who sends the money

One sender per stream of money. Decide it with the person before any code.

| The money comes through | Sender | The server's part |
| --- | --- | --- |
| A connected payment provider (Stripe, a Shopify store) | the connector | Say who paid: `identify` on the server with the provider's customer id |
| The same provider, and the server reports the sale too | the connector; the server's event adds the person and the visit | Send the provider's own object as `entryId`, so both are one entry |
| The business's own billing, bank transfers, invoices | the server | A revenue call per payment, with the rules below |
| The browser | nobody | Revenue sent with a public key is not stored as money |

The second row is the one that doubles revenue when it goes wrong. A server revenue event without
the provider's `entryId` is money of its own beside the connector's entry: MIRA FIVE does not
detect that the two are the same payment.

## The amount

- **Integer minor units plus an ISO 4217 currency, always together:** `1999` and `EUR` are 19.99
  EUR. Never a float, never a formatted string. Read the amount from where the payment is stored,
  in the unit it is stored in, and convert once, deliberately: a value already in cents that is
  multiplied by 100 again is the classic mistake.
- **What the customer paid,** tax included. Tax, shipping and discount are optional details of the
  same call, not separate events.
- **The currency of the payment,** not the project's. MIRA FIVE converts to the reporting
  currency.
- **When it was paid.** Send it when the payment succeeds, not when the checkout starts. For a
  backfill, pass the time it happened.

## `entryId`: one payment, one entry

Every revenue call is one entry in the project's revenue ledger, keyed by `entryId`. The same
`entryId` twice counts once.

- Use the id of the payment where it lives, prefixed by where that is: `stripe:in_123` for a
  Stripe invoice, `order:8841` for an order in the business's own shop.
- With a connected provider, the prefix and id must be the provider's own object
  (`stripe:` plus the charge, payment intent or invoice id), so the server's entry and the
  connector's are one.
- Never a random id, a timestamp or a per-request id: a retry would then be a second payment.

## `eventIdFor`: one fact, one event

`eventIdFor(key)` turns the business's own key into a stable event id. The same key gives the same
id in every MIRA FIVE SDK and on every retry.

- Build the key from the record and the fact: `order:8841:paid`, `lead:311:created`,
  `subscription:77:renewed:2026-03`. A fact that can happen again for the same record needs what
  tells the occurrences apart in the key.
- Use it for every result and every revenue call. A webhook that is delivered twice, a job that
  is retried and a deploy that replays a queue all send the same id, and the event counts once.
- It is also the handle for withdrawing the event later, from any process that knows the record.

`entryId` keeps the money single, `eventId` keeps the event single. A revenue call gets both.

## Refunds and subscriptions

- **A refund** is its own revenue call with a negative amount, its own `entryId` and a reference
  to the entry it takes back (`refundOf`). It lowers the day it happened and takes back the credit
  of the channels that earned the sale. Deleting or withdrawing the sale is wrong for a refund:
  the sale happened.
- **A subscription payment** names its subscription and the period it pays for, on the first
  payment and on every renewal. Recurring revenue is computed from those periods, so a renewal
  sent as a plain one-time payment is missing from it.
- With a connected provider, refunds and renewals arrive through the connector like the payments.

## Who paid

Revenue that names nobody cannot be credited to a visit.

- Pass the app's own user id with every revenue call, and the visitor's `anonymousId` when the
  request that led to the payment carried it.
- For connector money, link the provider's customer to the user from the server, with `identify`
  and the provider's customer id. A link sent from the browser is only a claim; money follows the
  server's word.
- A payment that arrives through a webhook has no browser: keep the user id on the record when
  the checkout starts, and read it from there.

## Withdrawing

A test order, a duplicate or a spam lead is taken back with the SDK's `retract`, from the server,
by the event id it was sent with and a reason (`duplicate`, `spam`, `test` or `other`). Every
report then reads as if it was never sent, and its money counts nowhere. It works in either order:
an id that has not arrived yet is withdrawn when it comes.

Withdraw what should never have counted. A sale that was real and then refunded gets a refund.
