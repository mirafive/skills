# Examples by kind of business

Four businesses, each with the decision that matters most for it. The code is the shape of
`@mirafive/web` in the browser and `@mirafive/node` on the server; the framework packages and the
PHP packages take the same fields under the names their own guide shows. `mira` is the client the
codebase already has.

## Contents

- A subscription product: identity, and no amounts
- A shop: the order from the server, with its visit
- A lead business: the lead once, and taking it back
- An agency: the same vocabulary in every client's project

## A subscription product: identity, and no amounts

A scheduling tool with a free trial and Stripe subscriptions. Stripe is connected to MIRA FIVE, so
every payment, renewal and refund arrives without code. What is left is who each customer is, and
the steps before money.

```ts
// Browser, when the sign-up form opens: a start, seen only here.
mira.track("signup_started", { plan: "team" });

// Browser, once the person is signed in: links this device to the app's own user id.
mira.identify(user.id, { email: user.email, plan: user.plan });
```

```ts
// Server, where the account is created: the result, once.
mira.track({
  event: "signup_completed",
  userId: user.id,
  anonymousId, // sent along by the browser with the sign-up request
  properties: { plan: "team" },
  eventId: await eventIdFor(`user:${user.id}:signup`),
});

// Server, where the Stripe customer is created: Stripe's money now belongs to this user.
mira.identify({ userId: user.id, externalIds: { stripe_customer: stripeCustomer.id } });

// Server: the company the user belongs to, for a product sold to teams.
mira.group({ groupId: account.id, userId: user.id, traits: { name: account.name, seats: 12 } });
```

No revenue call anywhere. `trial_started` and `signup_completed` are the events to make
conversions.

## A shop: the order from the server, with its visit

A shop for bicycle parts with its own checkout and a payment provider that MIRA FIVE has no
connector for. The server sends the money.

```ts
// Browser, when the checkout request goes out: the visitor's id travels with it.
await fetch("/api/checkout", {
  method: "POST",
  body: JSON.stringify({ cart, anonymousId: mira.anonymousId }),
});
```

```ts
// Server, when the payment provider confirms the payment (a webhook: it can arrive twice).
mira.revenue({
  userId: order.customerId,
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
`eventId` come from the order. A shop on Shopify needs none of this: the store is connected
(`mirafive-install`, Shopify), and its orders and refunds arrive through the connection.

## A lead business: the lead once, and taking it back

A roofing company. A visitor asks for a quote; weeks later the job is won and invoiced from the
company's own software.

```ts
// Server, where the quote request is stored. The form's page sent anonymousId along.
mira.track({
  event: "quote_requested",
  userId: lead.id, // the business's own id for this person, never the email
  anonymousId,
  properties: { service: "roof_repair", postal_area: "80" },
  eventId: await eventIdFor(`lead:${lead.id}:created`),
});
mira.identify({ userId: lead.id, traits: { email: lead.email, name: lead.name } });

// Server, when the sales team marks the lead as qualified: the next step of the same person.
mira.track({
  event: "lead_qualified",
  userId: lead.id,
  eventId: await eventIdFor(`lead:${lead.id}:qualified`),
});

// Server, when the invoice is paid: money that no connector sees.
mira.revenue({
  userId: lead.id,
  amount: invoice.totalCents,
  currency: "EUR",
  entryId: `invoice:${invoice.number}`,
  eventId: await eventIdFor(`invoice:${invoice.number}:paid`),
});

// Server, when the lead turns out to be spam or a duplicate: it never counted.
mira.retract(await eventIdFor(`lead:${lead.id}:created`), "spam");
```

The automatic `$form_submit` from the browser is no lead: it fires for every form, and it knows
nothing about what the server accepted. `quote_requested` is the conversion. The payment, weeks
later, joins the visit that brought the lead because both carry the same `userId`.

A lead that came in by phone or at a trade fair left no visit. The server can say where it came
from with a touchpoint (`mira.touchpoint`, kinds `offline`, `survey`, `code`, `custom`); the guide
of the installed package has its fields.

## An agency: the same vocabulary in every client's project

An agency runs the sites of a dental practice, a language school and a furniture shop.

- **One project per client, with its own keys.** A key in the wrong site puts one client's visits
  into another client's numbers. Read the key from each site's own environment, never from a
  shared default.
- **One vocabulary.** Every lead business among the clients sends `quote_requested` or
  `booking_requested` with the same property keys, so one report template fits them all. Keep the
  list of names in the agency's own starter or shared library, and take the names from there.
- **A shared tracking module, a client's own key.** The module holds the event names and the
  helper that builds `eventIdFor` keys. The key, the currency and the domain stay per client.
- **The client's secret key is the client's.** It goes into that client's hosting environment by
  the hand of whoever runs it, and never into the agency's shared repository.
