# Alerts

[Back to the front page](../README.md)

- **Caps:** 75% of a cap: one **warning**. 90%: one **alert**. Per cap, per UTC day. If
  usage jumps straight past 90% between checks, only the 90% alert is sent.
- **Token expiry:** a **warning** 30 days before, **alerts** at 7 days and 1 day. Sent once
  per token; saving a new token starts over.
- **Worker errors:** one **warning** a day when at least 50 Worker requests failed and they
  were at least 5% of the day's requests (an uncaught exception, or going over the Free
  plan's 10 ms CPU limit). Change `ERROR_ALERT_MIN` and `ERROR_ALERT_PERCENT` in the config.
- **Checks failing:** if every query fails for about an hour (bad or expired token,
  Cloudflare or network down), one warning a day says the usage check is failing, since
  cap alerts can't fire while it is. Errors go to the syslog under the tag
  `cloudflare.usage`, once per change rather than every run.
- **If the checker stops** (for example the cron entry went missing), nothing can send a
  notification; the tile says "No fresh data for over 30 minutes". An outside check, such
  as a free healthchecks.io ping, would close that gap; it isn't built in.
- **How soon an alert arrives:** from 85% checks run every 5 minutes, so the 90% alert
  comes within about 5 minutes plus Cloudflare's few minutes of lag. Below 75% checks
  are 15 minutes apart. Steady growth pulls the next check forward to when the
  threshold should be crossed, but a sudden jump right after a check can still take up
  to 15 minutes (plus lag) to show.
