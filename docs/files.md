# Files

[Back to the front page](../README.md)

| On the server | Purpose |
| --- | --- |
| `/usr/local/emhttp/plugins/cloudflare.usage/CloudflareUsageTile.page` | Registers the tile (`Menu="Dashboard:0"`, `$mytiles`), following `DashboardCustomTileExample.page` |
| `/usr/local/emhttp/plugins/cloudflare.usage/CloudflareUsage.page` | Settings page (Settings → User Utilities); the plugin icon links here |
| `/usr/local/emhttp/plugins/cloudflare.usage/include/tile.php` | Renders the tile from the cache; also serves the body refresh |
| `/usr/local/emhttp/plugins/cloudflare.usage/include/save.php`, `settings_lib.php` | Settings endpoint (POST, Unraid's CSRF check) and its helpers |
| `/usr/local/emhttp/plugins/cloudflare.usage/tile.css`, `tile.js` | Tile styles (Unraid theme colours) and the time and refresh updater |
| `/usr/local/emhttp/plugins/cloudflare.usage/scripts/poll` | The poller |
| `/usr/local/emhttp/plugins/cloudflare.usage/README.md` | The description on the Plugins page |
| `/boot/config/plugins/cloudflare.usage/cloudflare.usage.cfg` | Account ID, token path, optional cap and error-alert overrides |
| `/boot/config/plugins/cloudflare.usage/cf-api-token` | The token (mode 600) |
| `/boot/config/plugins/cloudflare.usage/cloudflare.usage.cron` | Cron entry: wakes `poll --cron` at minutes 2, 7, 12 … 57 |
| `/boot/config/plugins/cloudflare.usage/history.json` | Completed days, so history survives a reboot |
| `/boot/config/plugins/cloudflare.usage/alerts.sent` | Which alerts went out (today's, and the current token's) |
| `/var/local/cloudflare.usage/usage.json`, `token.json` | The cache the tile reads, and the token's status and expiry (RAM) |

Plugin code runs from RAM: Unraid reinstalls it from the flash drive at each boot. Writes
to the flash drive are kept rare: the history file when a day completes (or at most every
6 hours if Cloudflare revises a past day), the alert record only when an alert fires, and
the config and token only when you save settings. Nothing goes on the cache pool.

## How the cron entry gets loaded

`/usr/local/sbin/update_cron` concatenates `/boot/config/plugins/dynamix/*.cron` and
`/boot/config/plugins/<name>/*.cron` for every plugin listed as
`/var/log/plugins/<name>.plg`, and installs the result as root's crontab. The plugin
manager adds that listing only after the install script succeeds, so the install
script waits for it in the background and then runs `update_cron` (and a first poll).
This happens on first install, on upgrade and at every boot. Removing the plugin runs
`update_cron` again, which drops the entry.
