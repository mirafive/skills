# Money and ids

Read this before you write a revenue call. The installed package's guide has the call's exact
shape; these are the rules that decide whether the number is right.

## Contents

- Who sends the money
- The amount
- `entryId`: one payment, one entry
- `eventIdFor`: one fact, one event
- Refunds and repeat deliveries
- Who paid
- Withdrawing

## Who sends the money

One sender per stream of money. Decide it with the person before any code.

| The money comes through | Sender | The server's part |
| --- | --- | --- |
| A connected Shopify store | the connector | Nothing: the import brings orders and refunds. Never send revenue calls for the same orders |
| A connected Stripe account behind an own checkout | the connector | Say who paid: `identify` on the server with the Stripe customer id |
| Stripe, and the server reports the order too | the connector; the server's event adds the customer and the visit | Send Stripe's own object as `entryId`, so both are one entry |
| A payment provider without a connector, invoices, bank transfers | the server | A revenue call per paid order, with the rules below |
| The browser | nobody | Revenue sent with a public key is not stored as money |

The third row is the one that doubles revenue when it goes wrong. A server revenue event without
the provider's `entryId` is money of its own beside the connector's entry: MIRA FIVE does not
detect that the two are the same payment.

## The amount

- **Integer minor units plus an ISO 4217 currency, always together:** `1999` and `EUR` are 19.99
  EUR. Never a float, never a formatted string. Read the amount from where the payment is stored,
  in the unit it is stored in, and convert once, deliberately: a value already in cents that is
  multiplied by 100 again is the classic mistake.
- **What the customer paid,** tax and shipping included. Tax, shipping and discount are optional
  details of the same call, not separate events.
- **The currency of the payment,** not the project's. MIRA FIVE converts to the reporting
  currency.
- **When it was paid.** Send it when the payment is confirmed, not when the checkout starts or a
  payment is only authorized. For a backfill, pass the time it happened.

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

- Build the key from the record and the fact: `order:8841:paid`, `order:8841:refund:r2`,
  `newsletter:5521:subscribed`. A fact that can happen again for the same record needs what
  tells the occurrences apart in the key, such as the refund's own id.
- Preserve the original timestamp and ID across retries. The server looks for event
  copies within a 72-hour window around the supplied occurrence time. Replacing the
  timestamp on a later retry can count an event twice. Keep a durable delivery record
  for results that can be replayed.
- It is also the handle for withdrawing the event later, from any process that knows the record.

`entryId` keeps the money single, `eventId` keeps the event single. A revenue call gets both.

## Refunds and repeat deliveries

- **A refund** is its own revenue call with a negative amount, its own `entryId` and a reference
  to the entry it takes back (`refundOf`). It lowers the day it happened and takes back the credit
  of the channels that earned the sale. Deleting or withdrawing the sale is wrong for a refund:
  the sale happened.
- **A partial refund** is the same: its own entry for the refunded amount. A returned parcel
  without a confirmed refund changes no money yet.
- **A repeat delivery** (a subscription box, a refill) is an order like any other: one revenue
  call per paid order, with that order's own `entryId`.
- With a connected store or Stripe account, refunds arrive through the connector like the
  payments.

## Who paid

Revenue that names nobody cannot be credited to a visit.

- Pass the shop's own customer id with every revenue call, and the visitor's `anonymousId` when
  the checkout request carried it. A guest order has no customer id: send the `anonymousId`
  alone, never an email or an id made up for the guest.
- For Stripe money, link the Stripe customer to the shop's customer from the server, with `identify`
  and the provider's customer id. A link sent from the browser is only a claim; money follows the
  server's word.
- A payment that arrives through a webhook has no browser: keep the customer id and the
  `anonymousId` on the order when the checkout starts, and read them from there.

## Withdrawing

A test order or a duplicate is taken back with the SDK's `retract`, from the server,
by the event ID it was sent with and a reason (`duplicate`, `spam`, `test` or `other`).
Once processed, the event and its own derived revenue are excluded. This does not cancel
a separate payment from a provider. Verify both the traffic and financial reports.

Withdraw what should never have counted. A sale that was real and then refunded gets a refund.
