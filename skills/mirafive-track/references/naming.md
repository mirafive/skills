# Naming events and properties

An event name is a column in every report the person reads, and it cannot be renamed for the past.
Spend a minute on it.

## The name

- **What happened, in the past:** `checkout_started`, `coupon_applied`, `order_paid`,
  `shipping_method_changed`. Lowercase, words joined by underscores, the thing first and what happened to it
  second, so events of one thing sort together.
- **One name per kind of fact.** `shipping_method_changed` with a property `to: "express"`,
  never `shipping_method_changed_to_express`. A name that holds an id, a product, a page or a
  date creates a new event with every value.
- **The project's existing convention wins.** If `get_event_schema` shows `CouponApplied` or
  `coupon applied` everywhere, follow it. A Shopify store's checkout events come from the app
  with Shopify's names (`checkout_started`, `checkout_completed`): never send them again. One convention is worth more than the better one.
- **The same fact has the same name everywhere:** browser, server, every storefront of the
  project. An agency keeps one vocabulary across its shops' projects, so its reports compare.
- **`$` is MIRA FIVE's.** Names that start with `$` are built in (`$pageview`, `$revenue`,
  `$identify`); a custom event with such a name is refused.
- **No personal data.** A name with an email or a person's name in it is redacted.

## Start and result

Name both ends of anything a shopper can abandon: `checkout_started` and `order_paid`. The start
comes from the browser, the result from the server. The pair is what a funnel is built from.

## Properties

- **Keys are fixed, values vary.** `{ category: "brakes", quantity: 2 }`. A key with a changing part in it
  (`item_4711: true`, `step_3_done: true`) makes a new key per value. A project has a limit of
  distinct keys, and keys beyond it are dropped.
- **Lowercase keys with underscores,** the same key for the same thing on every event: always
  `category`, never `category` here and `collection` there.
- **Values as what they are:** a number as a number, a boolean as a boolean, a time as an ISO
  string. A nested object arrives flattened to dot keys (`variant.size`).
- **Money is no property.** An amount in a property is a number nobody adds up. Revenue is its own
  call, from the server (the skill's reference on money and ids).
- **No personal data in values either:** no email, phone number, IBAN or card number, and no free
  text a person typed. They are removed on arrival, and the place for them is the traits of
  `identify`.
- **Ids of the business's own records are fine** as values: `order_id: "8841"`.
