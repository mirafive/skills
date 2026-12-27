---
name: mirafive-install
description: Installs MIRA FIVE on a website, shop or app, from nothing to the first verified event and a saved setup. Connects a Shopify store through the MIRA FIVE app, or, for any other codebase, detects the stack, picks the SDK package (Next.js, React, TanStack, Vue, Nuxt, Astro, plain JavaScript or a script tag, Node, Convex, PHP, Laravel, Symfony), gets the project's public key, wires the consent banner and checks that the first event arrived at the right consent tier. Use when the person wants tracking, analytics, conversion tracking or to know which marketing works and the codebase sends no events yet, when they name MIRA FIVE (mirafive), or ask how to connect a Shopify store. For paid orders, refunds or new events in code that already has the SDK, use mirafive-track. For events that are sent but missing, refused or wrong, use mirafive-debug-tracking.
license: MIT
---

# Install MIRA FIVE

MIRA FIVE is analytics and marketing attribution for any business that markets something: a shop, a
service that lives on requests, a subscription, an app or a site without revenue. It is
consent-aware: it follows the site's consent banner and collects what each consent tier allows. Without consent it stores
nothing on the device and still counts the visit.

This skill takes a codebase from nothing to the **first verified event**: MIRA FIVE shows an event
that this codebase sent, at the consent tier the test visit had. Paid orders, refunds, identify
and the shop's own events come after that, with `mirafive-track`.

Answer in the person's language.

## 1. Read the codebase before you ask anything

A store on Shopify (a Liquid theme with `layout/theme.liquid`, or the person says so) is no codebase
install: read [references/shopify.md](references/shopify.md) and follow it instead of steps 2 to 5.
A headless storefront on Shopify follows that reference too, and installs a browser package only
where the reference says so.

For every other codebase, find from the files:

- **The storefront and the backend to install into.** Their framework and package manager, from
  the manifest and the lockfile. A monorepo can hold several apps: ask which one when it is not
  obvious.
- **What a visit is for.** An order, a request, a booking, a trial, a subscription, a sign-up. Find the
  code where it happens, and where money is paid if it is. Step 7 saves it as the goal;
  `mirafive-track` sends it, or `mirafive-configure` connects Stripe.
- **Whether MIRA FIVE is there already.** Search for `mirafive`, `mira_pk_` and `/sdk/mira`. If it
  is, this is no install: go on with `mirafive-track` (to add events) or
  `mirafive-debug-tracking` (events do not arrive).
- **The consent banner.** A known one (Usercentrics, Cookiebot, consentmanager, CCM19, Borlabs, a
  TCF 2.2 CMP, Google Consent Mode), one the site built itself, or none. Step 5 depends on it.
- **The site's address in production.** Step 3 needs it. Ask when the code does not say.

## 2. Pick the package

| The codebase has | Install | Its guide, once installed |
| --- | --- | --- |
| `next` | `@mirafive/next` | `node_modules/@mirafive/next/AGENT_GUIDE.md` |
| `nuxt` | `@mirafive/nuxt` | `node_modules/@mirafive/nuxt/AGENT_GUIDE.md` |
| `astro` | `@mirafive/astro` | `node_modules/@mirafive/astro/AGENT_GUIDE.md` |
| TanStack Start or TanStack Router | `@mirafive/tanstack` | `node_modules/@mirafive/tanstack/AGENT_GUIDE.md` |
| `react` without one of those | `@mirafive/react` | `node_modules/@mirafive/react/AGENT_GUIDE.md` |
| `vue` without Nuxt | `@mirafive/vue` | `node_modules/@mirafive/vue/AGENT_GUIDE.md` |
| another browser app with a bundler | `@mirafive/web` | `node_modules/@mirafive/web/AGENT_GUIDE.md` |
| pages without a build step | no package: the script tag of step 3 | |
| a backend on Node, Bun, Deno or an edge runtime | `@mirafive/node` | `node_modules/@mirafive/node/AGENT_GUIDE.md` |
| `convex` | `@mirafive/convex` | `node_modules/@mirafive/convex/AGENT_GUIDE.md` |
| `laravel/framework` | `mirafive/sdk-laravel` | `vendor/mirafive/sdk-laravel/AGENT_GUIDE.md` |
| `symfony/framework-bundle` | `mirafive/sdk-symfony` | `vendor/mirafive/sdk-symfony/AGENT_GUIDE.md` |
| other PHP | `mirafive/sdk-php` | `vendor/mirafive/sdk-php/AGENT_GUIDE.md` |

A storefront and a backend in different languages, a backend in a language without a package, a
native shop app, or a hosted shop builder: read [references/packages.md](references/packages.md).

## 3. Get the project and the public key

Look for MIRA FIVE's tools in your tool list (the server is usually named `mira-five` or
`MIRA FIVE`) and call `list_projects`.

When connected, first check for existing setup.

1. Choose the correct project. A new account has one with the company's name. If none fits, take the
   organization from `list_organizations`, agree on name, currency and time zone, and call
   `create_project`. Then `get_setup`: its `waiting` names the next step.
2. Use `list_sources` to find the website. Reuse an existing source: a website's row holds its
   `publicKey`. Check its production address with the person.
3. For a new storefront source, explain the project, name and approved production domain.
   With permission, call `create_source` with kind `web`. If the result is
   `waiting_for_approval`, give the dashboard link and repeat the same arguments after approval.
   A successful creation returns `publicKey` and the source. Use the installed guide or
   the source's dashboard instructions for the snippet.
4. Use the SDK's default host unless the deployment has an explicitly configured alternative.

**It does not answer, or `create_source` is not listed or refuses:** read
[references/connect.md](references/connect.md). It has the line or link that connects each client,
what a refusal means, and the way by hand, where the person copies the public key from the
dashboard.

Two keys, two rules:

- The **public key** (`mira_pk_…`) is public. It may be pasted into the conversation and committed
  where the guide puts it.
- The **secret key** (`mira_sk_…`) never passes through you. The person creates a server source in
  the dashboard (Sources, "Add server"), where the key is shown once, and puts it into the
  server's environment with their own hands. You write the code that reads the variable, add the
  variable's name without a value to the example env file, and check that the real env file is
  ignored by git. If a secret key appears in the conversation anyway, say that it should be
  rotated in the dashboard.

A server part is needed now only when the codebase is a backend alone. For a storefront, the
browser part is a complete first install; the paid orders follow with `mirafive-track`.

## 4. Install, then read the guide inside the package

Install with the project's own package manager. Then read the guide from the table in the
installed package. It matches the installed version exactly, so where it differs from anything
here or from what you remember of the SDK, the guide is right.

An older version has no `AGENT_GUIDE.md`: read the `README.md` beside it, its install section and
its last section, "For AI coding assistants".

## 5. Wire it

Follow the guide's setup steps for install, keys, the browser part and consent. Leave identify,
events and revenue to `mirafive-track`, unless the person asked for them now.

The decisions the guide cannot make for you:

- **Consent.** Follow the site's consent policy and the installed SDK's guide. Verify how
  the existing banner communicates both acceptance and withdrawal. Connect a custom banner
  through its own choice handlers. Keep the project's blocking rules in place. Never force
  consent to make a test pass.
- **Other analytics tools stay.** Add MIRA FIVE beside them; removing one is the person's call.
- **Where the key lives.** The variable the guide names, in the local env file and in the example
  env file. The hosting's own settings need it too, and only the person can set it there: say so.
- **Addresses.** Verify the site's production domain in Sources. Add a preview or staging
  origin only with permission and only when this project should receive its events.

## 6. Check that the first event arrived

1. Run the app and exercise one page in a browser. Use an isolated test project where
   possible. For a backend run the guide's connection check and send one test event.
2. Inspect the batch response. A `202` can contain rejected events. Check `accepted`,
   `duplicates` and `rejected` for the specific send. A bot or internal visit can be
   accepted and excluded from reports.
3. Use `get_source_health`. Check the source's status and last activity and the matching
   `ingest` row by `sourceId`. Inspect the reasons and counts in `rejected` and check
   the report delay. If there are failures, use `mirafive-debug-tracking`.
4. Check `get_event_schema` for the recent `$pageview` or the server event you sent.
   Reports may need processing time. Verify the project's date range and traffic exclusions.
5. For browser tracking compare the current visit's `consentTier` in `get_live_now` with
   the actual choices in a controlled test. Tier zero means no analytics consent. If collection
   is blocked until consent, verify that no request is sent before it. Verify withdrawal
   separately. Avoid inferring success from a different visitor's activity.
6. Read `get_data_quality` for any remaining issue. When MCP is unavailable use the SDK
   response and the dashboard's Sources, Live and Events pages.

Report the evidence for receipt and consent independently. If either is still pending, say
which step remains unverified.

## 7. Save the setup

`get_setup` names what is `waiting`. Prepare one change for `save_setup`: a `brief` of two or three
sentences, one primary goal, the steps before it as secondary goals. Ask only what the code and the
pages do not say. Call `preview_setup`, show the person its `changes`, and save the same arguments
after their yes. `undo` in the answer is the version that brings the state before back.

Then ask what the person wants to know every morning and set up their dashboard with `save_dashboard`:
six to ten cards from the figures of `get_dashboards`, the most important first, without sizes.

## 8. Tell the person

- What you installed and where it is wired, in two or three lines.
- What only they can do: the public key in the hosting's settings, the secret key for a backend,
  the deploy.
- What the check showed, with the tool and the value (for example `get_source_health`: receiving
  since 14:02).
- Whether local traffic is collected or excluded and how the team can verify this in its setup.
- What comes next: `mirafive-track` for paid orders, refunds and the shop's own events from the
  server, or `mirafive-configure` to connect the Stripe account of an own checkout instead.
  `mirafive-configure` also connects Meta, Google Ads, TikTok and Search Console and sets what
  counts as a conversion. One shop, one leading source for its orders: never both.
