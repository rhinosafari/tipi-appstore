# Matter.js Server

The [Open Home Foundation Matter Server](https://github.com/matter-js/matterjs-server), built on the
[matter.js](https://github.com/matter-js/matter.js) TypeScript implementation of the Matter standard.
It implements a Matter controller server over WebSockets and provides both a server and a client API.
The current release supports Matter 1.6.1 and is certified by the Connectivity Standards Alliance (CSA).

This is the successor of the Python Matter Server (`matter-js/python-matter-server`), which was
**archived in June 2026 at v8.1.2** and no longer receives updates. The official RunTipi app store
still ships that Python variant; this app ships the maintained replacement instead.

## What you get

- **WebSocket API** at `ws://<host>:5580/ws` — compatible with the Python Matter Server API, so
  Home Assistant and other controllers work unchanged.
- **Web dashboard** at `http://<host>:5580/` — manage nodes, fabrics, credentials and OTA updates,
  and inspect Thread/WiFi network topology.
- Runs as an **unprivileged container** (UID 1000); no privileged mode or host device access needed.

## Requirements

- **Host networking** is used (this app sets `network_mode: host`). Matter discovery relies on
  link-local multicast and IPv6, which do not work across bridge networks or VLANs. The host
  interface must have IPv6 enabled.
- Internet access is recommended for device attestation (CSA DCL) and OTA update checks.

## Connecting Home Assistant

Point the Home Assistant Matter integration at `ws://<runtipi-host>:5580/ws`.
The dashboard is reachable at `http://<runtipi-host>:5580/` (the app is not exposed through
Traefik because it runs on the host network).

## Migrating from the Python Matter Server

The new server is a drop-in replacement and **migrates Python server data automatically on first
start** (`chip.json` and fabric files are converted to the matter.js storage format).

1. Take a backup first — there is no documented downgrade path back to the Python server.
2. Stop the old Python Matter Server. Never run both servers on the same data files at the same
   time: both would act as the same controller on the same fabric.
3. Copy the contents of the old server's data directory into this app's data directory
   (`<app data dir>/data`).
4. Start this app. The first start migrates the data and then re-interviews each node to update
   its information; an initial "no addresses known for the nodes" log line is expected and
   resolves itself as devices are rediscovered.

See the [migration guide](https://github.com/matter-js/matterjs-server/blob/main/docs/migration.md)
for details and troubleshooting.

## Security notes

- The server **binds to all network interfaces by default**. Keep port 5580 firewalled from the
  internet, or restrict binding (e.g. `LISTEN_ADDRESS=127.0.0.1` or a specific interface) by
  editing this app's `docker-compose.yml` in your store.
- The Matter controller holds your fabric credentials; treat the data directory as secret material.

## Bluetooth (BLE) commissioning

Set the **Bluetooth adapter HCI ID** in the app config (e.g. `0` for `hci0`) to commission
Bluetooth-only devices. The container talks to the host BlueZ daemon over D-Bus
(`/run/dbus` is mounted read-only and `NOBLE_BINDINGS=dbus` is preset), so it stays unprivileged.
Leave the field empty to keep BLE disabled.

## Further configuration

Additional options (log level, primary interface for mDNS, OTA, time sync, …) are configured with
environment variables — see the
[Docker documentation](https://github.com/matter-js/matterjs-server/blob/main/docs/docker.md).
Add them to `docker-compose.yml` in this store, e.g. `PRIMARY_INTERFACE=eth0` if mDNS picks the
wrong interface.
