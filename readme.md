# 🏠 Homelab Docs

Public documentation for my Linux homelab — covering **architecture**, **security decisions**, **daily operations**, **runbooks**, and **incident post-mortems**.

Built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and self-hosted as a static site on Ubuntu 24.04 LTS.

🌐 **Live site**: [docs.chya43.it](https://docs.chya43.it) · 💼 **LinkedIn**: [Chirath Kalutharage](https://www.linkedin.com/in/chirath-kalutharage)

> **Public vs. private split:** this public repository documents the architecture, security reasoning, troubleshooting, and operational procedures. Sensitive details (real service subdomains, host ports, MAC addresses, credentials, and full private inventory) are intentionally kept out and maintained in a separate private repository.

## 📖 Contents

- **Architecture** — hardware, service categories, dual-LAN networking, Docker network isolation, and Cloudflare Tunnel setup
- **Security** — exposure tiering model, firewall & Docker iptables caveats, authentication checklist, and Fail2Ban hardening
- **Operations** — daily 10-minute NOC routine, Uptime Kuma monitoring, automated Wake-on-LAN nightly backups, weekly maintenance, and Discord automation bots
- **Runbooks** — repeatable operational procedures (Docker health checks, Caddy reload, Nextcloud backup, WireGuard client provisioning, disk audits)
- **Incidents** — real problems diagnosed and resolved with symptoms, root cause, fix, and lessons learned

## 🛠️ Stack

| Layer | Tool |
|---|---|
| OS | Ubuntu 24.04 LTS |
| Containers | Docker & Docker Compose |
| Reverse Proxy | Caddy (automatic TLS) |
| DNS | AdGuard Home (`.home` internal rewrites + filtering) |
| Remote Access | WireGuard (`wg-easy`) & Cloudflare Tunnel (`cloudflared`) |
| Security | UFW, Fail2Ban, Docker network segmentation |
| Monitoring | Uptime Kuma |
| Backups | Scheduled `rsync` over SSH + Wake-on-LAN backup host |
| Docs | MkDocs Material (static build) |

## 🚀 Run locally

```bash
git clone https://github.com/chi04fern/homelab-docs
cd homelab-docs
docker compose up
```

Then open [http://localhost:8000](http://localhost:8000).

## 📁 Structure

```text
docs/
├── index.md
├── architecture/   # overview, hardware, services, networking, docker-networks, cloudflare-tunnel
├── security/       # exposure, firewall, authentication, fail2ban
├── operations/     # daily-routine, backups, maintenance, monitoring, updates, discord-bots
├── runbooks/       # repeatable operational guides
├── incidents/      # backlog & published post-mortems
├── changelog/      # infrastructure change log
└── glossary.md
```

---

*Built alongside the IFTS specialization in Network & Cloud Security (Fondazione Aldini Valeriani, Bologna — 2026) and continuous hands-on homelab practice.*
