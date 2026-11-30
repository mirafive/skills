# A Shopify store

A store on Shopify is connected, not installed: the storefront and the checkout are Shopify's, and
most of the steps happen in Shopify's admin and in MIRA FIVE's dashboard, by the person's hand.
Your part is to lead through them in order and to check each piece as it arrives.

A headless storefront (the shop's own Next.js, Nuxt or Hydrogen app in front of Shopify) is a
codebase: install it with the skill's steps 2 to 6, and connect the store as below for its orders.

## With MIRA FIVE's tools

1. `list_projects` for the project. Ask for the store's address when you do not know it.
2. The steps come from MIRA FIVE, written for this project. If your client offers MCP prompts,
   start the `connect_shopify` prompt with the project's id and follow it. Otherwise call
   `connect_connector` with the project and provider `shopify`: its `steps` are the current ones
   and `connectUrl` is the link the person opens.
3. The person installs MIRA FIVE's Shopify app from that dialog. Installing an app is their
   decision: tell them what Shopify's page asks for and wait.
4. Check, in this order:
   - `get_source_health`: under `connectors` the Shopify connection is in `backfill` (the first
     import of past orders) or `healthy`, and the store's website source is `receiving`.
   - `get_source_setup` for that website source: `arrival.storefrontVisit` turns true after a
     visit to the storefront, `arrival.checkoutStep` after a checkout was started. Ask the person
     to open the store in a private window, accept the banner if there is one and start a
     checkout. No order is needed.

## When the app cannot be installed

Shopify refuses it, the person may not install apps, or they decline. Then the setup is by hand,
and `get_source_setup` has it: `platformSteps.steps` in order, with the theme snippet and the
checkout pixel in `platformSteps.snippets`, the project's public key already in them.

Two of its steps need the person before you act:

- Turning on the checkout pixel (`update_source` with `sandboxedPixel`) lets other websites send
  visits and checkout steps in the shop's name. Say what it means first; the tool asks them to
  confirm.
- The webhook secret is a secret: only the person copies it, into MIRA FIVE's own field, never
  into the conversation.

## Without MIRA FIVE's tools

The dashboard has the same walk: the project's Sources page, Connect Shopify. The person can copy
a ready prompt from that dialog ("With your AI assistant") into the conversation; it holds the
project's own links and steps. Follow it, and say how to connect MIRA FIVE's tools (the skill's
step 3 leads to the line for each client), so the check can be read instead of asked for.

## What to tell the person

- A test order is stored and never counted as revenue. That is correct.
- The store's cookie banner and Shopify's customer privacy settings must be set up for the regions
  the store sells to. Where Shopify's settings ask for no consent, MIRA FIVE counts visitors as
  having given it.
- Goal, currency and conversions of the project are `mirafive-configure`.
