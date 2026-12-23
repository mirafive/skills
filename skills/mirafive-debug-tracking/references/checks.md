# Read the relevant data quality check

Read the reported grade and facts. `ok` applies to the tested condition, `warn` calls for
a closer look, `fail` can block a conclusion and `skip` means the check had insufficient
evidence or did not apply. Check a specific condition before relying on the overall grade.

## Tracking and ingest

- `waiting` means no event has arrived yet. `quiet` means the last one was over 72 hours
  ago. `receiving` says an event arrived recently. Ask about expected volume before
  diagnosing a low-frequency server source.
- `get_source_health` covers 24 hourly buckets including the current hour. Its verbose
  result adds a seven-day baseline, property keys and pseudonymized IDs. `reportDelayMinutes`
  concerns pending processing. Check it before asking for a resend.
- `incidents` in a report's answer are what MIRA's monitor finds broken now: a source that
  stopped, a sign-in to renew, a sync that fails. Start there.
- Compare `accepted` with `duplicates` and `rejected` by source. Duplicates are normal: a browser
  sends what a closing page handed over once more, and each event counts once. MIRA cannot count
  events that never reached it. If some are missing, check unloads, connectivity and the server's
  flush lifecycle. Look in the dashboard for the source's recent rejection samples when available.
  Keep values private.

| Observation | Next check |
| --- | --- |
| `invalid` | SDK version, required fields, integer minor amounts, currency and length limits |
| `reserved` | Custom event using a reserved `$` name |
| `forbidden` | Operation allowed only from an authorized server |
| `too_old` | Client clock, an offline queue or a backfill sent through the wrong source |
| `origin_mismatch` | Compare the actual page and origin with the approved domains in Sources. Add a domain only if it belongs to this project and the owner approves. |
| `secret_key_in_browser` or `exposedKeys` | Alert the owner. Rotate the key, remove it from public configuration and deploy the replacement only to the server. |
| `rate_limited` | A repeated handler, overly frequent tracking or unexpected traffic |
| `revenueDropped` | A public source tried to send money. Verify the trusted server or provider source. |
| `redacted` or `pseudonymized` | Look for personal data in free text or IDs. Send stable internal identifiers. |
| `droppedPropertyKeys` | Replace dynamic property names with fixed keys and separate values. |

## Financial records

`revenue_source` and `connectors` tell you whether the expected source can supply money.
Check live versus test data and successful imports. `currency` flags amounts waiting for a
rate. Keep original currencies separate.

For `attribution` read `coverage` in unfiltered `get_attribution`. Use its
`revenueShare` and `conversionShare` directly. A missing first computation or a
nonpositive tracked denominator has no share. Pre-tracking outcomes are outside those
shares. Review these groups separately.

- `uncredited` entries are in totals. Look at `no_person`, `no_visit`,
  `outside_lookback` and `ambiguous` for missing or conflicting links. Also check
  `before_tracking`, `too_old` and `not_credited_yet`. A payment awaiting its first
  computation can appear before it gets any credit.
- `uncounted` entries include missing rates, another source covering the same payment,
  internal or bot traffic, retractions and failed records. The amounts use their own
  currencies. Avoid adding them to net revenue.
- `consent` measures visits with a higher tier than zero. Compare `get_consent_coverage`
  by day around a release. A lower share cannot tell you the cause of any single payment
  gap. Do not bypass a visitor's choice to repair a metric.

## Traffic and costs

For `bots` compare the excluded traffic with expected customers before an owner adjusts
traffic settings. For `spend_join` and `untagged_ads` follow the ad ID through a real
destination and its redirects. For `spend_drift` compare the provider account, dates,
time zone, currency and latest complete day before interpreting ROAS.
