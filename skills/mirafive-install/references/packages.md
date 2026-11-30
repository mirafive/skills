# Stacks that are not one row of the table

## A frontend and a backend

Two sources, two keys, two packages. The browser package takes the website's public key. The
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
later with `mirafive-track`: it carries the facts only a server knows, such as a paid order.

## Pages without a build step

Static HTML, a CMS theme, a template of a server framework without a package: the script tag from
`create_source` (`install.scriptTag`) goes into the `<head>` of every page, once, in the shared
layout or header template. `install.scriptTagPinned` is the same tag fixed to one exact version
with an integrity hash, for a site whose policy requires it; it then gets updates only by hand.

A hosted site builder has no codebase to change. Its settings usually take custom code for the
`<head>`: give the person the tag and where to paste it, then do the check with them.

## A backend in a language without a package

The browser part installs as usual and is a complete first install. For server events, tell the
person that MIRA FIVE has no package for this language and ask before you build anything. The two
ways:

- A payment provider connected to MIRA FIVE (Stripe, Shopify) delivers the money without any
  server code: `mirafive-configure`.
- The wire format is public. `@mirafive/protocol` describes it: its `README.md` shows one request,
  and its `mirafive-validate` command checks what a sender emits before anything is sent for real.
  A sender of your own must repeat what the SDKs do (stable event ids, batching, retries), so
  build one only when the person wants it.

## A native mobile app

This skill covers websites, web apps and backends. For an iOS, Android or React Native app, tell
the person that its setup is on the Sources page of the dashboard, and install the app's backend
or website with this skill if it has one.

## Several sites in one project, or one site on several addresses

One website source per site. A second country domain or a separate checkout host of the same site
is no second source: it goes into the source's `otherDomains` (`update_source`, the whole list).
A different site of the same business gets its own source in the same project, with its own key.
A different business, such as an agency's next client, gets its own project: ask the person
instead of putting two businesses into one.
