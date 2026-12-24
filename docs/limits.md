# What it doesn't cover

[Back to the front page](../README.md)

- **R2:** its free allowance is monthly, and going over is billed rather than blocked, so
  it doesn't fit a daily-cap tile.
- **Durable Objects WebSocket messages:** billing counts incoming messages at 20:1
  toward the requests cap. Messages on non-hibernating WebSockets are reported in
  `durableObjectsPeriodicGroups.inboundWebsocketMsgCount`, which isn't added to the
  requests bar. With the Hibernation API they're already in it.
- **Pages Functions:** added to the Workers bar because they share the cap. If
  `workersInvocationsAdaptive` turns out to include them as well, the bar would
  over-count (which errs toward alerting early); compare with the Cloudflare dashboard
  once you use them.
- Queues, Workers Logs and others aren't tracked.
- Cloudflare's adaptive datasets can be sampled at high volume, so totals are close
  estimates rather than exact billing counts.
- The token sits on the flash drive, which only root can read on the server. If the
  `flash` SMB share is exported, anyone with access to that share can read it too;
  keep the share unexported or private.
