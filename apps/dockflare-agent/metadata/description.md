# DockFlare Agent

The DockFlare Agent runs on remote Docker hosts in a multi-server deployment. It streams host-local container events to a central DockFlare master — which owns policy and all Cloudflare configuration — and executes tunnel commands on the host. The agent has no web UI: the configured port exposes only its `/health` endpoint.

## Setup

1. Install and configure the **DockFlare** master app first.
2. In the master web UI, create an agent and copy its API key.
3. Install this app on the remote host, enter the master URL and API key, and optionally a display name.
4. If the master is behind Cloudflare Access, also set the Access service-token client ID and secret.

## How it works

- The agent talks to Docker only through a restricted Docker socket proxy (no container deletion); the socket itself is never mounted into the agent.
- It registers with the master at `DOCKFLARE_MASTER_URL` using the API key, then polls for commands and reports container events. Its assigned agent ID is persisted in the app data directory.
- Managed `cloudflared` connectors are placed on the shared `dockflare-cloudflare-net` network.
