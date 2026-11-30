# Starting points by kind of business

What businesses of a kind usually choose, to propose and to check with the person. None of it is a default to apply: every project has its own conversions, currency and time zone, and the person knows how their business gets paid.

The values a project already has are in `list_conversions` (`lookbackDays`, `acquisition`, `revenueDate`, `defaultModel`, `renewalGraceDays`, `churnGapDays`, and per conversion `revenueInherits`). Leave a value alone when it already fits.

## Subscription software and apps

The question: which channel brings subscribers who stay and pay back?

- Goal `saas`. Revenue counts on the payment day.
- Conversions: the sign-up, the trial start, the subscription. An activation step inside the product is a funnel step unless the business steers by it.
- Acquisition: the first conversion acquires a customer unless the person says otherwise. When a trial is what the business counts as winning a customer, the first trial start (`acquisition` with mode `event`). When only paying customers count, `first_purchase`. Every renewal inherits the credit of that journey, so this choice decides which channel a customer's lifetime revenue goes to.
- Churn gap: how long a subscription may stay unpaid before the customer counts as churned and a return counts as a new acquisition. App stores retry a failed renewal for up to 60 days, so subscriptions sold through them fit 60 better than the default.
- `revenueInherits` stays off: subscription revenue follows the acquisition.
- Money: Stripe through `connect_connector`. App store or other billing arrives as server events (mirafive-track).
- Next: a funnel from sign-up to paid (mirafive-funnels), lifetime value per channel (mirafive-analyze).

## Shops

The question: which campaign and ad sold what, after refunds?

- Goal `shop`. Revenue counts on the payment day.
- Conversion: the order. Product view, cart and checkout are steps of the checkout funnel (mirafive-funnels).
- `revenueInherits` stays off: an order is credited to the journey that led to it.
- Model: keep the project's model unless the person has a reason from their own numbers. When buying takes several visits (`get_journeys` has the touchpoints and the days to convert), show the comparison (`get_attribution` with `models: true`) and let the person decide whether a model that also credits earlier visits describes the shop better.
- Money: the shop system (Shopify through `connect_connector`) or the payment provider (Stripe). The ad platforms for spend, so campaigns show their return.
- Visits to leave out: a payment page of the shop's own that shows up as a referrer. Product or variant ids in the query string (`sku`, `variant_id`) are kept only when added to the URL parameters; without them such pages count as one.

## Leads and services

The question: which marketing brings leads that become paying customers weeks later?

- Goal `leads`. The main number is conversions, revenue counts on the conversion's day, and later one-time payments inherit the lead's credit unless set otherwise.
- Conversions: the lead (a request, a form, a call) and the booking. What happens to a lead afterwards (qualified, won, lost) is a pipeline (mirafive-funnels), fed by the CRM's events (mirafive-track).
- `revenueInherits` on for every result that is paid later. Check that it is on for the conversion the invoice follows.
- Lookback: lengthen it when the sale takes longer than the lookback covers. It reaches up to a year.
- Model: when the first visit lies well before the lead (`get_journeys` has the days to convert), show the comparison (`get_attribution` with `models: true`) and let the person decide whether a model that also credits the visit that opened the journey (first touch, W-shaped) describes their sales better than the project's model.
- A recent period's revenue is still being paid (the note `paid-later`): steer alerts by conversions and the cost per conversion, not by revenue.
- A lead that turned out to be spam, a duplicate or a test: `retract_event` withdraws it, after the person confirms.

## Agencies

The question: what did we earn each client, and where should the budget go?

- Each client is a project of its own with its own goal, currency, time zone and conversions. Set each one up by the client's kind of business, with the sections above.
- `list_projects` shows every project the connection may see. Name the project in every proposal and check it in every confirmation summary before you pass it on: a change in the wrong client's project is the mistake to avoid.
- Never carry one client's settings over to another without asking: the same event name can mean different things.
- Visits to leave out: the agency's own office or VPN in each client project, next to the client's.
- Notes: record each campaign launch and each change to a client's site on its day, so a later review can explain a change.
- Mails: the weekly report is per project and per member.
