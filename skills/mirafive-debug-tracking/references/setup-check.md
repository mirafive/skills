# Review a shop's project end to end

1. **The shop.** Use `get_project`. Check the reporting currency, time zone and revenue
   date. For each primary conversion confirm that the event or the goal's underlying
   event, page and property match what the customer considers a success.
2. **Collection.** Compare the expected storefront, Shopify, Stripe, server, webhook and ad
   sources with `list_sources`. One leading source per shop delivers its orders. Use
   `get_source_health` for activity, refused events, dropped money and report lag. A connected account can be waiting on its first import.
3. **Event shape.** Check `get_event_schema` for the chosen period. It lists up to 500
   names. Its optional property sample covers up to 5,000 recent events over a separate
   90-day window. An absent property in a sample is inconclusive.
4. **Consent.** In a controlled test, compare the state before and after consent and
   withdrawal. Check `get_live_now` for recent visit tiers. Review the SDK and the
   dashboard recording settings separately. A visit with consent does not prove a
   recording exists.
5. **Money and identity.** Compare one known order against the shop's admin,
   `get_revenue` and `get_attribution`. Check the order ID, trusted customer link,
   exchange rate, refund and timing. Look for a second revenue call for an order the
   Shopify import or Stripe already delivers. Include a partial refund and a guest order.
6. **Acquisition.** Follow one tagged link through redirects and verify its recorded
   channel with `query_breakdown`. Compare the ordered rules from `get_project`. Check
   `get_ad_spend` for paid campaigns and the corresponding data quality checks.
7. **Cross-check.** Compare `query_metrics` with the customer's report using the same
   range, model and scope. State any pending work. For an agency repeat the checks
   independently per client.

Report verified items, issues with evidence and items that need access or a fresh test.
Prioritize problems that change billing, revenue or the ability to honor visitor choices.
