# Set up a shop's project with its owner

Use these as prompts. Match existing terminology and measured events before proposing a change.

## The store and its orders

Confirm the store, its currency, time zone and sales channels. A Shopify store's order import is
the financial reference; an own checkout uses its connected Stripe account, a signed webhook or
the server SDK, never two of them for the same orders. If the storefront and a provider describe
the same order, verify the shared reference and one counted payment before marking either as a
conversion. Include a cancellation, a partial refund and a guest order in testing. A test order
stays out of live revenue.

## What the shop wants to decide

Ask which decision the numbers should support: shifting ad budget between campaigns, finding
where the checkout loses buyers, or seeing which products bring customers who order again. The
paid order is the outcome. A newsletter sign-up or a wish list can be a secondary step on the
way. Read the project's revenue date in `get_project`: by payment date or by the date of the
conversion a payment belongs to. Name it beside every campaign result.

## Ad accounts and searches

Connect the ad accounts that spend money: Meta, Google Ads, TikTok. Check the account choice,
currency and the latest complete day after the first sync. A platform's own purchase count is
the platform's claim, separate from the orders MIRA credits. Search Console adds searches and
clicks, which are a separate observation from tracked visits.

## The checkout

Choose a checkout sequence that matches the shop's actual steps, redirects and later payment
notifications. An express checkout can skip steps: a skipped step is no loss. In a Shopify
store the app's pixel sends the checkout steps; an own checkout sends its own.

## Agency

List the projects and confirm a single shop before each write. Check the shop's reporting
currency, time zone, campaign naming, conversions and connected ad accounts. Compare only
compatible metrics and periods. A source from another client is never an acceptable substitute
for a missing connection.

## Finish

Read `get_project` and `list_sources` again. Verify a representative order through
`query_metrics` and `get_revenue`. Check `get_data_quality` for independent warnings and name
any delay. Leave unconfirmed configuration as a proposal.
