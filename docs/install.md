# Install, upgrade and remove

[Back to the front page](../README.md)

## Install

1. **Install the plugin.** In the Unraid web UI: Plugins → Install Plugin → paste

   ```
   https://raw.githubusercontent.com/trevor4n/unraid-cloudflare-usage/main/cloudflare.usage.plg
   ```

   → Install. The plugin manager copies it to `/boot/config/plugins/` so it reinstalls at
   boot, and Plugins → Check for updates picks up new versions. Plugin auto-update can
   stay off.

2. **Create the token.** Open **Settings → Cloudflare Usage** (or click the plugin's icon
   on the Plugins page) and use **Create a token**. It opens Cloudflare's "Create account
   API token" form with **Account Analytics: Read** and a name already filled in
   (Cloudflare's [token template URL](https://developers.cloudflare.com/fundamentals/api/how-to/account-owned-token-template/)).
   Check that Account Analytics: Read is the only permission, pick an expiry (a year is
   reasonable: you'll be warned before it runs out), and create it.

   An account-owned token belongs to the account rather than your login, so it keeps
   working if your user changes. A user token works too: My Profile → API Tokens →
   Custom token, **Account → Account Analytics → Read**, limited to your one account.

3. **Save it.** Back on the settings page, enter your **account ID** (32 characters, from
   the dashboard URL `dash.cloudflare.com/<account-id>/...`), paste the token, and click
   **Save and test**. The page shows what the token can see and today's totals, then the
   Dashboard tile fills in.

4. **Route alerts somewhere you'll see them.** In Settings → Notification Settings, add an
   agent that reaches your phone (Discord, ntfy, Pushover, Telegram…) and tick it for
   **Alerts** only. Then a cap at 90% or a token 7 days from expiry reaches your phone,
   while warnings stay in email. Every notification from this plugin uses the event name
   "Cloudflare usage", so an email filter can label them too.

### From the terminal instead

The settings page writes two files; you can write them yourself:

```bash
sed -i 's/^ACCOUNT_ID=.*/ACCOUNT_ID="<your account id>"/' /boot/config/plugins/cloudflare.usage/cloudflare.usage.cfg
```

```bash
read -rsp 'Cloudflare token: ' t && printf '%s\n' "$t" > /boot/config/plugins/cloudflare.usage/cf-api-token && unset t; echo
```

Check what the token can see (writes nothing, never prints the token), then take a reading:

```bash
/usr/local/emhttp/plugins/cloudflare.usage/scripts/poll --check
```

```bash
/usr/local/emhttp/plugins/cloudflare.usage/scripts/poll
```

Confirm the schedule is loaded, and that notifications reach you:

```bash
crontab -l | grep cloudflare.usage
```

```bash
/usr/local/emhttp/webGui/scripts/notify -e "Cloudflare usage" -s "Cloudflare Usage test" -d "Test notification" -i alert
```

## Upgrade and remove

Upgrade: Plugins → Check for updates, then update Cloudflare Usage. The install step
clears the old plugin files first; settings, token and history are kept.

Remove: Plugins → Cloudflare Usage → Remove, or `plugin remove cloudflare.usage.plg`.
Settings, token and history stay in `/boot/config/plugins/cloudflare.usage`; delete that
folder to remove them.
