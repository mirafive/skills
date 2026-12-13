# Examples for shops

Three shops, each with the decision that matters most for it. The code is the shape of
`@mirafive/web` in the browser and `@mirafive/node` on the server; the framework packages and the
PHP packages take the same fields under the names their own guide shows. `mira` is the client the
codebase already has. A Shopify store needs none of this: the store is connected
(`mirafive-install`, Shopify), and its orders, refunds and checkout steps arrive through the app.

## Contents

- A shop with its own checkout: the order from the server, with its visit
- A checkout on Stripe: identity, and no amounts
- An agency: the same vocabulary in every shop's project

## A shop with its own checkout: the order from the server, with its visit

A shop for bicycle parts with its own checkout and a payment provider that MIRA FIVE has no
connector for. The browser sends the steps before the order, the server sends the money.

```ts
// Browser, a step only the page sees: the shopper applies a coupon.
mira.track("coupon_applied", { code: "SPRING10" });

// Browser, when the checkout request goes out: the visitor's id travels with it.
await fetch("/api/checkout", {
  method: "POST",
  body: JSON.stringify({ cart, anonymousId: mira.anonymousId }),
});
```

```ts
// Server, when the payment provider confirms the payment (a webhook: it can arrive twice).
mira.revenue({
  userId: order.customerId, // absent for a guest order: then anonymousId alone
  anonymousId: order.anonymousId, // stored on the order when the checkout started
  amount: order.totalCents, // 12980 is 129.80 EUR, tax and shipping included
  currency: order.currency,
  entryId: `order:${order.id}`,
  eventId: await eventIdFor(`order:${order.id}:paid`),
  tax: order.taxCents,
  shipping: order.shippingCents,
  items: order.lines.map((line) => ({
    product: line.sku,
    quantity: line.quantity,
    price: line.unitPriceCents,
  })),
});

// Server, when part of the order is refunded: a new entry that points at the sale.
mira.revenue({
  userId: order.customerId,
  amount: -refund.amountCents,
  currency: order.currency,
  entryKind: "refund",
  entryId: `order:${order.id}:refund:${refund.id}`,
  refundOf: `order:${order.id}`,
});
```

The webhook can be delivered twice and the order still counts once, because `entryId` and
`eventId` come from the order. The refund lowers the day it was paid back and takes back the
credit of the campaigns that earned the sale.

## A checkout on Stripe: identity, and no amounts

A shop for coffee beans whose checkout takes payments with Stripe. Stripe is connected to MIRA
FIVE, so every payment and refund arrives without code. What is left is who each customer is.

```ts
// Browser, once the customer is signed in: links this device to the shop's own customer id.
mira.identify(customer.id, { email: customer.email });
```

```ts
// Server, where the Stripe customer is created: Stripe's money now belongs to this customer.
mira.identify({ userId: customer.id, externalIds: { stripe_customer: stripeCustomer.id } });

// Server, when the order is confirmed: the order's visit, without an amount.
mira.track({
  event: "order_confirmed",
  userId: customer.id,
  anonymousId: order.anonymousId,
  properties: { order_id: order.id },
  eventId: await eventIdFor(`order:${order.id}:confirmed`),
});
```

No revenue call anywhere: a server revenue call beside Stripe's would count the order twice. A
coffee subscription that ships every month is one Stripe payment, and one order, per delivery.

## An agency: the same vocabulary in every shop's project

An agency runs the stores of a furniture maker, a tea shop and a bicycle shop.

- **One project per shop, with its own keys.** A key in the wrong storefront puts one client's
  visits into another client's numbers. Read the key from each shop's own environment, never from
  a shared default.
- **One vocabulary.** Every shop sends `coupon_applied` or `newsletter_subscribed` with the same
  property keys, so one report template fits them all. Keep the list of names in the agency's own
  starter or shared library, and take the names from there.
- **A shared tracking module, a client's own key.** The module holds the event names and the
  helper that builds `eventIdFor` keys. The key, the currency and the domain stay per shop.
- **The client's secret key is the client's.** It goes into that shop's hosting environment by
  the hand of whoever runs it, and never into the agency's shared repository.
