# What it watches

[Back to the front page](../README.md)

An Unraid 7 plugin. It adds a **Cloudflare** tile to the Dashboard showing today's
usage against the Workers Free plan daily caps, and raises Unraid notifications:

- at **75%** (warning) and **90%** (alert) of any cap, once per threshold per UTC day
- **30 days** before the API token expires (warning), then at **7 days** and **1 day** (alerts)
- when **Worker errors** are high: at least 50 failed requests and 5% of requests in a day (warning)

Notifications go wherever your Unraid notifications already go (browser, email, agents).

| Tracked today (UTC)      | Free-plan daily cap | GraphQL dataset → field                                      | On the tile |
| ------------------------ | ------------------- | ------------------------------------------------------------ | ----------- |
| Workers requests         | 100,000 (account)   | `workersInvocationsAdaptive` → `sum.requests` (and `sum.errors`) | always |
| + Pages Functions        | same cap            | `pagesFunctionsInvocationsAdaptiveGroups` → `sum.requests`   | added to Workers |
| Durable Objects requests | 100,000             | `durableObjectsInvocationsAdaptiveGroups` → `sum.requests`   | always |
| DO storage rows written  | 100,000             | `durableObjectsPeriodicGroups` → `sum.rowsWritten`           | always |
| DO storage rows read     | 5,000,000           | `durableObjectsPeriodicGroups` → `sum.rowsRead`              | always |
| DO duration              | 13,000 GB-s         | `durableObjectsPeriodicGroups` → `sum.duration`              | always |
| D1 rows written          | 100,000             | `d1AnalyticsAdaptiveGroups` → `sum.rowsWritten`              | always |
| D1 rows read             | 5,000,000           | `d1AnalyticsAdaptiveGroups` → `sum.rowsRead`                 | always |
| KV reads                 | 100,000             | `kvOperationsAdaptiveGroups` → `sum.requests` by `actionType` | once used this week |
| KV writes / deletes / lists | 1,000 each       | same                                                         | once used this week |
| Workers AI neurons       | 10,000              | `aiInferenceAdaptiveGroups` → `sum.totalNeurons`             | once used this week |

KV and Workers AI are always checked and always alert; they only get a bar once they've
been used in the last 7 days, so the tile stays short for accounts that don't use them.

Durable Objects on Workers Free must use SQLite storage, which has its own rows read and
written caps, separate from D1's. They matter for designs like an API gateway with a
Durable Object per user: one that records usage writes rows on every request, and every
RPC call to a Durable Object counts as a request, so a gateway that calls its limiter
twice per request reaches the DO requests cap at half the Workers cap. `put()`,
`delete()` and `setAlarm()` each count as a row written.

All caps reset at 00:00 UTC. Past the Workers cap, Cloudflare answers with Error 1027
(or skips the Worker on routes set to fail open) until the reset.
