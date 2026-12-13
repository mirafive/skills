---
name: mirafive-segments
description: Previews, saves and applies a shop's MIRA FIVE segments using event, visit, revenue, acquisition, trait and funnel conditions. Use to compare a group of visitors, find repeat buyers, measure who reached the checkout and did not order, or compare customers by their first source.
license: MIT
---

# Measuring a group of people

Answer in the person's language. A segment stores a definition. Membership is evaluated for the
report's dates. A segment is useful for comparisons and does not provide a contact list.

## Choose the definition

1. Use `list_projects` and `get_project`. Check the organization, project currency and existing
   segment names. An ID in one project cannot identify a group in another. Inspect an existing
   definition in the dashboard before assuming its name describes all its rules.
2. Restate the group precisely. “A first paid visit followed by no purchase” differs from
   “any paid visit in this period and no purchase during this period”. Decide whether all
   conditions must hold or one is enough. Put alternatives together in a nested group if needed.
3. Verify names in `get_event_schema` and dimension values in `query_breakdown`. A detailed
   event schema samples keys and types over 90 days. It does not disclose example values.
   Get the exact value from the integration or from the person. Keep emails, phone numbers
   and other personal fields out of conditions.
4. Choose a window for each rule. A report period changes when the report changes. A rolling
   window uses recent days. An “ever” condition reaches only as far as the project's stored
   history. Visit and event conditions can use a person's first days. A first visit condition
   needs linkable history. Daily cookieless identities limit what the report can establish.

## Combine useful conditions

| Need | Evidence |
| --- | --- |
| Repeat buyers | A verified order event with a minimum count. Confirm that a refund cannot satisfy it. The history reaches only as far back as the order import. |
| Reached the checkout, did not order | The checkout event and a negated order over the same window. Distinguish a missing identity link, such as a guest on another device, from a buyer who left. |
| A customer's first source | An acquisition condition on first touch. For traffic during a period, use a visit condition instead. |
| Customer characteristics | A nonpersonal customer trait, with its exact key. |
| A value threshold | A revenue measure using minor units in the project's currency. Confirm the relevant time window and identification coverage. |

Use up to ten conditions including those inside a single nesting level. Avoid broadening a refused
condition to make the request pass. Check the tool's message and correct the definition first.

## Preview and save

Use `preview_segment` with a rules object containing `match` and `conditions`, and a range suited
to the decision. For example, a comparison between visitors with a visit from Germany or Spain
uses `any` with a country condition for each. Read the matching people, total active people,
share and excluded cookieless count. If a number surprises the person, preview the conditions
individually to identify which one narrows the group.

Explain the proposed rules, preview dates, counts and proposed name. A preview alone saves
nothing. After the person confirms and the connection has write and setup access, call
`create_segment`. Put the preview's conditions array in `rules` and keep the same `match` at the
top level. The default is `all`. A pending approval requires the returned link and the identical
call after approval. Keep the saved ID. Its automatic preview covers 28 days and may differ from
the requested preview. A missing automatic preview is no reason to create a second segment.

## Use the result

On a tool with filters such as `query_metrics`, use dimension `segment` and the saved ID as its
only value. To compare with the rest of the same population, repeat with that filter negated.
Keep the dates, other filters and model the same. A segment and the whole project overlap.
Describe an observed difference without inferring causation. The dashboard handles suggested
groups, changes, archiving, funnel filters and alert configuration. Respect plan and role limits.
