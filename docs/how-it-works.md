# How it works

[Back to the front page](../README.md)

```
cron, every 5 min ──> scripts/poll --cron ──(when due)──HTTPS──> api.cloudflare.com/client/v4
                            │                  (token from the flash drive, via curl's stdin)
                            ├─> /var/local/cloudflare.usage/usage.json  (cache, RAM, no token)
                            └─> Unraid notify (caps, token expiry, errors)
Dashboard ──> CloudflareUsageTile.page ──> include/tile.php ──reads──> usage.json
Settings → Cloudflare Usage ──> include/save.php ──> config + token on the flash drive
```

- **Check frequency follows usage.** Cron wakes the poller every 5 minutes, but it only
  queries Cloudflare when a check is due, based on the busiest cap:

  | Busiest cap | Check every |
  | --- | --- |
  | below 75% | 15 min |
  | 75% and up | 10 min |
  | 85% and up (approaching the 90% alert, and past it) | 5 min |

  A check also comes sooner when the growth since the previous check would reach the
  next threshold (75%, 90% or the cap) before the scheduled one. So a bot spike that
  starts from low usage is caught within about 5 minutes of the threshold rather than
  up to 15. Five minutes is the floor: Cloudflare's analytics lag a few minutes, so
  checking more often mostly re-reads the same numbers. The tile shows when the next
  check is due. Running `poll` by hand, or saving the settings, always checks immediately.
- **Token expiry** comes from Cloudflare's token verify endpoint, checked once a day and
  whenever the token changes.
- Opening the Dashboard never calls Cloudflare: the tile only reads the cache. A small
  script reloads the tile body from the cache every 5 minutes while the page is open
  and keeps "updated 3 min ago" and "resets in 5 h" current.
- The token never appears in the process list (it reaches curl on stdin with
  `curl -K -`), in the cache, in any page, or in the logs. The settings page accepts a
  token but never shows one back.
- One HTTPS request per dataset per check (seven datasets): 28 an hour normally, 84 an
  hour at most, plus one token check a day. Cloudflare's GraphQL limit is 300 queries
  per 5 minutes.
- Bars turn yellow at 50%, orange at 75% and red at 90%. Small ticks mark 75% and 90%.
- History: the poller asks for the last 7 UTC days, grouped by day. If the plan rejects
  a 7-day range it falls back to today only, and earlier days come from its own history file.
- Only bash, curl, jq and PHP, which all ship with Unraid. No third-party PHP libraries.
  The `.plg` inlines every file, so installing it downloads nothing.
