# "How did you hear about us?"

A survey answer is a touchpoint: the attribution models credit it like a visit, and it reaches
what tracking misses (a podcast, a friend, a video someone watched). MIRA FIVE shows no question
of its own. You build it into the business's own form with the codebase's own components, and
send the answer with the SDK.

## Where to ask

- **In the form that converts** (the sign-up, the lead form, the checkout): best. The answer goes
  out with the result, and an answer up to 5 seconds after its conversion counts for it.
- **On the page after** (the order confirmation, the first onboarding step): when the form must
  stay short. The answer then comes later and has to name what it follows (below).

Keep the question optional. A forced answer is a guess, and a guess credits the wrong channel.

## The options

- A short fixed list in the person's language, plus "Other" with a text field.
- Each option sends a stable value as `source`, the same in every language: `search_engine`,
  `social_media`, `ai_assistant`, `friend`, `podcast`, `newsletter`, `other`. MIRA FIVE reads
  `friend` as word of mouth, `other` as no source, and a known site's name (`instagram`, `google`,
  `chatgpt`) as that site.
- What the person typed under "Other" goes in `answer`. A `source` is a row that everyone with
  access to the project sees; `answer` passes the personal data guard, and Said and tracked never
  reads it.
- Send `channel` only when the option says it outright: "an ad on Instagram" is `paid_social`.
  Otherwise leave it out and let `source` decide.

## Sending it

- **With the result:** from where the result is sent, in the same request. On the server, the
  form posts the answer with its other fields, and `touchpoint` sends it with the kind `survey`,
  the same `userId` and `anonymousId` as the result, and an `eventId` from `eventIdFor`
  (`survey:<record id>`), so a retry counts once. Only where the result itself is a browser event:
  `mira.survey()` right beside that call.
- **Later, naming what it follows:** from the server, for the same person as the order or the
  result, with `externalRef` set to the order's ledger entry (the `entryId` its revenue was sent
  with, or `shopify:order-<id>` for a Shopify order) or to the result's `eventId`. The answer then
  counts for that order or result although it came minutes later. The browser SDK takes
  `externalRef` in `mira.survey()` from version 2.7.0; check the installed guide before using it
  there.

## Checking it

Answer once yourself, then call `get_attribution`: its `said` part lists the source you picked
once the attribution job has run (its `freshness` says when). Withdraw the test answer as you
withdraw every test event. Tell the person the answers now show in Said and tracked on the
Revenue page, beside what tracking credits to each channel.
