# Development

[Back to the front page](../README.md)

```bash
./build.sh 2026.11.13    # assemble cloudflare.usage.plg from src/ (add a ###version entry to CHANGES.md first)
./test/run-tests.sh      # poller and plugin tests against saved sample API responses (bash, jq, python3)
./test/run-tile-test.sh  # tile and settings page tests; needs php-cli. Pass a path to also write an HTML preview
```

GitHub Actions runs both on every push, so PHP doesn't need to be installed locally.
The poller honours `CF_USAGE_*` environment overrides (paths, curl, notify, clock) so
the tests run without Unraid or network access. Cron never sets them.
