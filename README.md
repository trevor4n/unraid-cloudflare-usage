# Cloudflare Usage for Unraid

See how close your Cloudflare free plan is to its daily caps, on the Unraid Dashboard, and
get a notification before a cap stops your Workers.

![The Dashboard tile on a normal day and near the caps](docs/tile.png)

*The tile on a normal day and near the caps, rendered by the test suite from sample data.*

- **Tracks** Workers, Durable Objects, D1, KV and Workers AI usage against the Workers Free daily caps.
- **Alerts** through Unraid notifications at 75% and 90% of a cap, before the API token expires, and when Worker errors are high.
- **Installs** from one URL. It needs only bash, curl, jq and PHP, which all ship with Unraid.

## Install

In the Unraid web UI: Plugins → Install Plugin → paste

```
https://raw.githubusercontent.com/trevor4n/unraid-cloudflare-usage/main/cloudflare.usage.plg
```

→ Install. Then open **Settings → Cloudflare Usage**, create a token with **Account Analytics: Read**
as its only permission, enter your account ID, and click **Save and test**.

The full steps, including where to send alerts and how to set it up from the terminal, are in
[docs/install.md](docs/install.md).

## Documentation

| | |
| --- | --- |
| [Install, upgrade and remove](docs/install.md) | The four setup steps, the terminal route, upgrading and removing |
| [What it watches](docs/what-it-watches.md) | Every cap, the Cloudflare dataset behind it, and when it shows on the tile |
| [How it works](docs/how-it-works.md) | The poller, how often it checks, and where the token goes |
| [Alerts](docs/alerts.md) | What triggers each notification and how soon it arrives |
| [Files](docs/files.md) | What is installed where, and how the cron entry gets loaded |
| [What it doesn't cover](docs/limits.md) | R2, WebSocket messages, sampling and other gaps |
| [Development](docs/development.md) | Building the plugin and running the tests |

Changes by version are in [CHANGES.md](CHANGES.md).

## License

[MIT](LICENSE). Cloudflare is a trademark of Cloudflare, Inc.; the name is used here only
to say what the plugin monitors.

Plugin name: `cloudflare.usage`. An independent project, not affiliated with or endorsed by
Cloudflare, Inc.
