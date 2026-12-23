---
tags:
  - homelab
  - portfolio
  - docker
  - caddy
  - networking
---

# :material-server: Chirath's Homelab

Documentation for my personal homelab: :material-sitemap-outline: architecture, :material-shield-lock: security decisions, :material-wrench-cog: operations, :material-alert-circle-outline: incidents, and :material-book-open-variant: practical runbooks.

The goal is not only to list what is running, but to explain **how the system works**, **how it is maintained**, and **how incidents are diagnosed and solved**.

## :material-link-variant: Quick Links

- :material-view-dashboard-outline: [Architecture overview](architecture/index.md) — diagrams and infrastructure map
- :material-docker: [Service inventory](architecture/services.md) — containers, URLs, ports, dependencies, and backup priority
- :material-lan: [Networking](architecture/networking.md) — Caddy, AdGuard, WireGuard, DNS, and request flows
- :material-earth: [Service exposure review](security/exposure.md) — public vs private/admin services
- :material-backup-restore: [Backup strategy](operations/backups.md) — critical data and restore thinking
- :material-clipboard-check-outline: [Maintenance checklist](operations/maintenance.md) — weekly/monthly admin routine
- :material-book-open-variant: [Runbooks](runbooks/index.md) — copy-paste operational procedures
- :material-alert-circle-outline: [Incident case studies](incidents/index.md) — real problems, root causes, fixes, and lessons learned
- :material-bookmark: [Glossary](glossary.md) — acronyms and terms

## :material-chart-box-outline: Current Infrastructure Summary

| Area | Technology |
|---|---|
| Main server | Ninkear M6 mini PC |
| Operating system | Ubuntu 24.04 LTS |
| Orchestration | Docker Compose |
| Reverse proxy | Caddy |
| Public docs | `https://docs.chya43.it` |
| Internal DNS | AdGuard Home with `.home` domains |
| Remote access | WireGuard via `wg-easy` |
| Monitoring | Uptime Kuma + Netdata |
| Dashboard | Homepage |

## :material-bullseye: Main Goals

- **Learning** — hands-on practice with Linux, Docker, networking, DNS, TLS, VPNs, and troubleshooting.
- **Self-hosting** — personal cloud, media, automation, documentation, and internal tools.
- **Monitoring mindset** — check service availability, understand alerts, read logs, and isolate failures calmly.
- **Security practice** — understand exposure, authentication, firewalls, and safe remote access.
- **Portfolio** — demonstrate real operational experience for internships and junior IT roles.
- **Reliability** — make the system easier to maintain, recover, and improve.

## :material-monitor-dashboard: Portfolio Focus: Monitoring and Operations

This homelab is also a practical portfolio for monitoring-oriented IT work.

Concrete examples:

- Public services are routed through Caddy and checked with HTTPS monitoring.
- Internal services are separated behind `.home` DNS and VPN/LAN access.
- Uptime Kuma is used to track service availability and spot outages quickly.
- Runbooks document repeatable checks for Docker, Caddy, backups, WireGuard, and disk usage.
- Incident notes explain symptoms, root cause, fix, and lessons learned.

This connects well with a junior monitoring/NOC-style role: notice problems, verify impact, inspect logs, escalate clearly, and document what happened.

## :material-earth: Exposure at a glance

This documentation is public, so it describes the **model** rather than the
inventory. No endpoint list, no container names, no host ports, no addresses.

| Tier | Reachability | What belongs here |
|---|---|---|
| Public | Anyone, no credentials | Static documentation and portfolio sites — static builds, no dynamic backend |
| Gated | Public URL, service login | Self-hosted apps (cloud, media, music) |
| Shared | Public URL, shared credentials | Study material owned by a class group — not mine to publish |
| Internal | LAN/VPN, self-signed TLS | Admin panels, monitoring, container management, dev servers |

Every public service enters through a single reverse proxy on `80/443`, so there
is exactly one place to reason about and one place to log. Admin interfaces are
never proxied publicly: they are reachable over VPN or LAN only.

The full service inventory — hostnames, container names, host ports, exposure
per service — lives in the **private** copy of these docs, reachable over
WireGuard. That split is deliberate: the reasoning is public, the map is not.

Why: [Not documenting the WAN IP](architecture/cloudflare-tunnel.md#not-documenting-the-wan-ip) ·
Exposure review: [Service Exposure Review](security/exposure.md)

## :material-home-lock: Internal services

Internal tooling is reached over LAN or VPN via `.home` names, resolvable only
on the local network. Categories rather than hostnames:

- Dashboards and internal home/start pages
- Availability monitoring and host/container metrics
- Container management
- DNS and ad-blocking admin
- VPN management
- AI chat interfaces and workflow automation
- Internal documentation preview and reference material

!!! warning "Administrator rule"
    Admin panels should not be exposed publicly unless there is a clear reason,
    HTTPS, strong authentication, and ideally an extra access layer such as VPN
    or SSO. On this setup the default answer is: they stay internal.

## :material-compass: How to Use This Documentation

When changing something:

1. Read the related [architecture](architecture/index.md) page.
2. Check the current running state.
3. Make a backup before editing config.
4. Apply one small change.
5. Verify with logs, HTTP checks, and monitoring.
6. Document the change or incident.

```bash
# Quick health snapshot
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
df -h
free -h
systemctl --failed --no-pager
```
