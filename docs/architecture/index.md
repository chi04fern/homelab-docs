# :material-sitemap-outline: Architecture

High-level map of the homelab: hardware, services, networking, Docker boundaries, and reverse proxy flow.

## Start here

- :material-view-dashboard-outline: [Overview](overview.md) — visual diagrams and general infrastructure flow
- :material-desktop-classic: [Hardware](hardware.md) — server and workstation specifications
- :material-docker: [Services](services.md) — container list, ports, roles, and notes
- :material-lan: [Networking](networking.md) — Caddy, DNS, VPN, Docker networks, and exposed ports
- :material-graph: [Docker Networks](docker-networks.md) — internal container connectivity

## What this section is for

Use this area to understand **how the system is built** before changing it.

Good administrator habit:

1. Check the architecture overview.
2. Identify which service/network/port is involved.
3. Verify the current running state with Docker.
4. Apply the smallest safe change.
5. Document what changed.

```bash
# Quick architecture reality check
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker network ls
```
