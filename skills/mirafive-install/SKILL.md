---
name: mirafive-install
description: Installs MIRA FIVE in a codebase, from nothing to the first verified event. Detects the stack, picks the SDK package (Next.js, React, TanStack, Vue, Nuxt, Astro, plain JavaScript or a script tag, Node, Convex, PHP, Laravel, Symfony), gets the project's public key, wires the consent banner and checks that the first event arrived at the right consent tier. Use when the person wants to add, install, set up or integrate MIRA FIVE (mirafive) tracking, analytics or revenue attribution in a website, web app, shop or backend that sends no events yet, or asks how to connect a Shopify store. For new events, identify or revenue in code that already has the SDK, use mirafive-track. For events that are sent but missing, refused or wrong, use mirafive-debug-tracking.
license: MIT
---

# Install MIRA FIVE

MIRA FIVE is revenue attribution and analytics for websites, apps and shops. It is consent-aware:
it follows the site's consent banner and collects what each consent tier allows. Without consent it
stores nothing on the device and still counts the visit.

This skill takes a codebase from nothing to the **first verified event**: MIRA FIVE shows an event
that this codebase sent, at the consent tier the test visit had. The business's own events,
identify and revenue come after that, with `mirafive-track`.

Answer in the person's language.

## 1. Read the codebase before you ask anything

Find, from the files:

- **The app to install into.** Its framework and package manager, from the manifest and the
  lockfile. A monorepo can hold several apps: ask which one when it is not obvious.
- **Whether MIRA FIVE is there already.** Search for `mirafive`, `mira_pk_` and `/sdk/mira`. If it
  is, this is no install: go on with `mirafive-track` (to add events) or
  `mirafive-debug-tracking` (events do not arrive).
- **The consent banner.** A known one (Usercentrics, Cookiebot, consentmanager, CCM19, Borlabs, a
  TCF 2.2 CMP, Google Consent Mode), one the site built itself, or none. Step 5 depends on it.
- **The site's address in production.** Step 3 needs it. Ask when the code does not say.

A store on Shopify (a Liquid theme, or the person says so) is no codebase install: read
[references/shopify.md](references/shopify.md) and follow it instead of steps 2 to 5.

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

A frontend and a backend in different languages, a backend in a language without a package, a
native mobile app, or a site builder: read [references/packages.md](references/packages.md).

## 3. Get the project and the public key

Look for MIRA FIVE's tools in your tool list (the server is usually named `mira-five` or
`MIRA FIVE`) and call `list_projects`.

**It answers:**

1. Pick the project. With several, ask which one; never guess between two businesses. None is
   this business's: ask the person, then `create_project` with its name, the site's production
   address as `domain`, and its currency and time zone. Its `website` is the source to use, with
   the script tag in `website.install`; go on at step 4.
2. `get_source_health` lists the project's sources. A website source that is this site's, or one
   that has no address and no events yet (a new project comes with one), is the one to use: a
   second source for the same site would split its numbers. `update_source` with the site's
   production address as `domain` answers with that source and its `publicKey`.
3. No such source: `create_source` with kind `web`, a name the person would recognise and the
   site's production address as `domain`. Its `install` has the public key in the script tag
   (`install.scriptTag`, for pages without a build step) and in the npm setup (`install.npm`).
4. The host. The SDKs send to MIRA FIVE's own address by default. Set a host only when
   `install` names another one, or the person says their MIRA FIVE runs somewhere else.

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

A server part is needed now only when the codebase is a backend alone. For a website, the browser
part is a complete first install.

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

- **Consent.** A known banner needs no code: keep the default, which follows it. A banner the site
  built itself needs the SDK's consent call in the banner's own accept and decline handlers; the
  guide names the call. No banner at all: keep the default and tell the person that MIRA FIVE then
  counts without storing anything on the device, with one-day journeys. Setting consent to granted
  in code is the person's legal decision, never yours, and never a way to make a check pass.
- **Load it for every visitor.** MIRA FIVE decides by itself what each consent state allows, so
  the SDK sits outside the banner's script blocking. Gated behind consent, it would miss every
  visitor who declines.
- **Other analytics tools stay.** Add MIRA FIVE beside them; removing one is the person's call.
- **Where the key lives.** The variable the guide names, in the local env file and in the example
  env file. The hosting's own settings need it too, and only the person can set it there: say so.
- **Addresses.** The public key works on the address given in step 3 and on `localhost`. A preview
  or staging address is refused until it is one of the source's `otherDomains` (`update_source`).

## 6. Check that the first event arrived

1. Run the app and open a page in a real browser, or ask the person to. A dev server that ran
   through the install still has the old state: restart one you started, and ask the person to
   restart theirs instead of stopping it or starting a second one. A request without a browser
   (curl, a fetch from a script) sends nothing, and a headless browser is marked as a bot: its
   events are stored but appear in no report.
2. In the browser's network panel the batch is a `POST` to `/v1/batch` that answers 202. For a
   backend, run the check the guide names (`checkConnection`, `mirafive:check`) and send one event.
3. `get_source_health`: the source's `status` is `receiving`, and `ingestLast24h.refused` is
   empty. Still `waiting` after a minute, or anything refused: `get_rejected_events` names the
   failing field, and `mirafive-debug-tracking` has the causes.
4. `get_event_schema` with range `{"preset":"7d"}` lists `$pageview` (a backend: the event sent).
5. The consent tier: `get_live` shows the visit with its `consent` level, `none` until the banner
   is answered and after a decline, `analytics` after accepting. Accepting moves the same visit
   up, and `get_event_schema` then lists `$consent_changed`. On a site with a banner, read the
   level once before the person answers it and once after. A level that does not follow the
   choice means the banner's answer does not reach the SDK: go back to step 5.
6. `get_data_quality` once at the end. On a new project it warns about what is not set up yet (no
   conversions, no revenue source). Those are next steps, not faults of the install.

Without MIRA FIVE's tools: steps 1 and 2, then the person looks at Sources in the dashboard, where
the source shows its first event.

Done when step 3 shows `receiving` with nothing refused and step 5 shows the level that matches
the test visit. Until then the install is not finished: say what is missing rather than calling it
done.

## 7. Tell the person

- What you installed and where it is wired, in two or three lines.
- What only they can do: the public key in the hosting's settings, the secret key for a backend,
  the deploy.
- What the check showed, with the tool and the value (for example `get_source_health`: receiving
  since 14:02).
- That visits from local development now count in the project, and that the guide says how to
  keep them out.
- What comes next: `mirafive-track` for sign-ups, leads, orders and revenue, `mirafive-configure`
  for what counts as a conversion and for connecting Stripe, Shopify or ad platforms.
