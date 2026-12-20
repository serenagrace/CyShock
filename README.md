# CyShock

Cynthia integration for PiShock's unified HTTP and WebSocket v2 APIs.

## Getting started

Use Python 3.11 and compatible Cynthia 2.x. Merge into `plugins.toml` and
restart through the non-root environment:

```toml
plugins = ["serenagrace/cyshock"]
```

Set `cyshock.username` in `config.yaml`. Keep `PISHOCK_API_KEY` and
`PISHOCK_SHARE_CODE` in Cynthia's private working-directory `.env`, never
Discord, Git, or the drive. WebSocket access needs an API key generated after
2024-10-15. Commands require Cynthia's `cyshock` permission.

## FAQ

**Does loading activate anything?** No. It starts disabled after every restart
or reload. Explicit enable validates the share without activating the device.

**Are device/share restrictions respected?** Yes. Pause and permission limits
remain in force; requests are finite and serialized, not automatically retried.

**What does an acknowledgment mean?** Broker acceptance, not confirmed physical
response. Unconfirmed delivery disables the plugin; inspect the device before
retrying. Disable cannot interrupt a request already in flight.

[Setup and limitations](https://serenegrace.io/docs/cynthia/plugins/cyshock/).
Licensed under [GPL-3.0-or-later](LICENSE).
