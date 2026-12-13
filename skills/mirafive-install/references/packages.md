# Stacks that are not one row of the table

## A storefront and a backend

Two sources, two keys, two packages. The browser package takes the storefront's public key. The
backend package takes a server source's secret key, which the person creates and stores (the
skill's step 3).

- `@mirafive/next`, `@mirafive/nuxt` and `@mirafive/tanstack` are both parts in one package: a
  browser entry and a server entry. Install nothing else beside them.
- `mirafive/sdk-laravel` and `mirafive/sdk-symfony` are both parts too: the server client, and a
  template helper that prints the browser's script tag.
- A single-page app (`@mirafive/react`, `@mirafive/vue`, `@mirafive/web`) with a separate backend:
  the browser package in the app, and `@mirafive/node` or a PHP package in the backend.
- `@mirafive/convex` sends from Convex mutations. The app in front of Convex still gets its
  browser package.

Install the browser part first and verify it. The backend part can follow in the same session or
later with `mirafive-track`: it carries the facts only a server knows, such as a paid order and
its refunds.

## Pages without a build step

For static HTML and shared CMS templates, use the storefront source's script tag from
the dashboard. Add it once in the shared `<head>`. Use the project's own public key.
If a specific version or integrity hash is required, use the published snippet for that
version and plan for manual updates.

A hosted shop builder other than Shopify has no codebase to change. Its settings usually take custom code for the
`<head>`: give the person the tag and where to paste it, then do the check with them.

## A backend in a language without a package

The browser part installs as usual and is a complete first install. For paid orders, tell the
person that MIRA FIVE has no package for this language and ask before you build anything. The
ways:

- A checkout that takes payments with Stripe: the connected Stripe account delivers payments and
  refunds without any server code (`mirafive-configure`).
- A shop system that sends signed webhooks for its orders: a webhook source with its own mapping
  (`mirafive-configure`), set up by an owner or admin.
- The wire format is public. `@mirafive/protocol` describes it: its `README.md` shows one request,
  and its `mirafive-validate` command checks what a sender emits before anything is sent for real.
  A sender of your own must repeat what the SDKs do (stable event ids, batching, retries), so
  build one only when the person wants it.

## A native shop app

MIRA FIVE measures the web storefront, the checkout and the orders. It offers no source for a
native iOS, Android or React Native app. Tell the person so, and install the shop's website and
the backend that accepts its orders with this skill. An order placed in the app still counts when
the backend or the Shopify import delivers it; the visit behind it stays unknown.

## One shop on several addresses, or several shops

Use one storefront source per shop. Add an approved second country domain or a checkout host
of the same shop to that source's additional domains on the Sources page.
An independent store, with its own checkout and its own orders, gets its own project. So does an
agency's next client: ask the person instead of putting two shops into one.
