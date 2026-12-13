# Connect a Shopify store

Confirm the project and the store with the person. The MIRA FIVE app brings three things: the
store's orders and refunds, the storefront's visits through a theme app embed, and the checkout
steps through an app pixel. A headless storefront can have its own browser SDK integration. Check
for an existing installation or pixel before adding code that could send the same visit twice.

One store, one leading source for its orders. With the store connected, the shop's server sends
no revenue calls for the same orders: they would count twice.

## With MIRA FIVE's tools

1. Use `list_projects` and `list_sources` to find the project and its Shopify source.
   Inspect `list_connectors` for the Shopify offer and plan. An agency must keep each
   store in the intended client's project.
2. Reuse an existing source. For a new store with permission, an owner or admin can use
   `create_source` with kind `shopify` and a recognizable name. If dashboard approval is
   required, provide the returned link and wait for approval before repeating the same call.
3. Call `connect_connector` with the project ID and the Shopify source ID. Give the
   person the returned `connectUrl`. An owner or admin opens it while signed in and
   chooses the correct store. Installing the app, its permissions and any subscription are
   the person's decision. Never collect an access token or webhook secret in chat.
4. Back in MIRA FIVE, the Shopify source imports the orders of the last 60 days by itself. A
   store without orders imports none, which is fine. Check `list_sources` for status,
   connected account and sync time. If installation fails or the store already belongs to
   another project, stop and explain the reported conflict. Avoid creating more sources or
   moving the store.
5. The storefront script is a theme app embed. The person switches it on from the Shopify
   card on MIRA's Sources page, which opens Shopify's theme editor at App embeds, and saves
   the theme. Without it MIRA receives orders but no visits. The checkout pixel installs
   with the app: never add a custom pixel beside it.
6. Check `get_source_health` for activity. Test the storefront with the store's actual
   consent setup: view a product and put it in the cart, then inspect `get_event_schema`
   for `product_viewed`, `product_added_to_cart` and the checkout events. Review Shopify's
   customer privacy settings with the owner. Never change a visitor's choice to complete
   the test.
7. Verify the order import separately. A test order is stored and never counted as revenue.
   Confirm the amount and currency of an existing live order with the owner when available.
   Do not place a real order to verify tracking.

## What the person sees first

The imported orders appear before any visit does. Their visits from before the install are
not known, so they stay unassigned in attribution. Say so, and say from which day visits are
measured. A customer's first order since the import is not proof of a new customer: earlier
orders are possible.

## From the dashboard

Open Sources for the intended project. Use the Shopify connection details and setup
instructions shown there. If the person cannot install the app, check which alternative
connection methods the deployment offers. Only use a manual setup supported by the
project. State what could be confirmed about the storefront, checkout, order import and
attribution independently.
