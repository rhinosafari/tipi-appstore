# DockFlare

DockFlare is a self-hosted ingress and access-control plane for Cloudflare Tunnel environments. It continuously reconciles Docker labels, manual rules from the web UI and optional remote agents into Cloudflare Tunnel ingress rules, DNS records and Zero Trust Access policies — so exposing a service is a label, not a dashboard session.

## How it works

- Add `dockflare.*` labels to a container (for example `dockflare.enable=true`, `dockflare.hostname=app.example.com`, `dockflare.service=http://app:8080`) and DockFlare creates the tunnel ingress rule, DNS record and Access policy.
- The web UI on port 5000 lets you manage rules, policies and agents manually.
- This app includes the Docker socket proxy DockFlare needs to watch containers and a bundled Redis for shared state. The Docker socket is never mounted directly — only the restricted socket proxy can reach it.

## Setup

1. In Cloudflare, create an API token with Tunnel, DNS and Access permissions and enter it in the DockFlare web UI.
2. Expose containers with `dockflare.*` labels, or create rules in the UI.
3. For hosts without Docker on the same machine, install the companion **DockFlare Agent** app there and register it from the master.

## Notes

- The mail manager and webmail companion services from the upstream compose file are intentionally not included.
- `cloudflared` connectors are managed by DockFlare itself on the `dockflare-cloudflare-net` network.
