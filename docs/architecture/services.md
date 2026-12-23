---
tags:
  - docker
  - services
  - architecture
  - backup
---

# Services

This page documents the main Docker service categories, their architectural role, exposure tier, dependencies, and backup priority.

Exposure tiers:

- **Public**: reachable through public HTTPS with no credentials (static docs only).
- **Gated / Shared**: reachable through Caddy over HTTPS with service login or shared credentials.
- **Private**: intended for LAN/VPN/internal `.home` access only.
- **Internal**: container-to-container only (no host port published).

## Reverse Proxy and Documentation

### Caddy

| Field | Value |
|---|---|
| Container | `caddy` |
| Ports | `80/tcp`, `443/tcp`, `443/udp` |
| Exposure | Public edge service |
| Config | `~/docker/proxy/Caddyfile` |
| Backup priority | High |

**Purpose:** reverse proxy and automatic TLS for public and internal domains.

**Exposure model.** Everything public enters through this single reverse proxy on `80/443`. Nothing is exposed by pointing a DNS record straight at a container: the proxy is the only thing that touches the public internet, and it is the only host worth attacking first.

**Public surface shape** — HTTPS vhosts under one apex domain, split by intent:

| Category | Access | Notes |
|---|---|---|
| Documentation | Public, no auth | This site (`https://docs.chya43.it`). Static build, no dynamic backend. |
| Study material | Shared, auth-gated | Shared with a study group; contains other people's course material, so it is never public. |
| Self-hosted apps (cloud, media, music) | Gated (auth at the app) | Each service runs its own login. |
| Admin/management UIs | VPN or LAN only | Never proxied publicly. |

!!! note "Why real hostnames and host ports are redacted"
    Naming every public vhost and host port turns a portfolio page into a ready-made target list. Placeholders such as `cloud.<domain>` and `<study-host>` are used throughout this public site; the exact inventory lives in the separate private documentation repository.

**Useful commands:**

```bash
docker logs --tail=100 caddy
docker exec caddy caddy validate --config /etc/caddy/Caddyfile
docker compose restart caddy
```

### MkDocs

| Field | Value |
|---|---|
| Image | `squidfunk/mkdocs-material` |
| Public URL | `https://docs.chya43.it` (static build served by Caddy) |
| Private URL | `https://docs.home` (private operational copy, LAN/VPN only) |
| Exposure | Public (sanitized) + Private (internal) |
| Data | `~/docker/mkdocs/homelab-docs` |
| Backup priority | High |

**Purpose:** this homelab documentation site, built statically and served directly by Caddy.

### Study Portal (Class Wiki)

| Field | Value |
|---|---|
| Image | `nginx:alpine` |
| URL | `https://<study-host>` |
| Exposure | Shared (auth-gated) |
| Backup priority | High |

**Purpose:** IFTS networking and cloud study site shared with classmates behind authentication.

## Personal Cloud

### Nextcloud

| Field | Value |
|---|---|
| Container | `nextcloud` |
| Image | `nextcloud:apache` |
| Public URL | `https://cloud.<domain>` |
| Private URL | `https://nextcloud.home` |
| Exposure | Gated through Caddy |
| Dependencies | `nextcloud-db`, Caddy |
| Backup priority | Critical |

**Purpose:** personal cloud for files and data.

**Important:** Nextcloud backups need both the file data and the MariaDB database.

### Nextcloud Database

| Field | Value |
|---|---|
| Container | `nextcloud-db` |
| Image | `mariadb:11` |
| Exposure | Internal (container network only) |
| Backup priority | Critical |

**Purpose:** database backend for Nextcloud.

## Media & Music Services

### Jellyfin

| Field | Value |
|---|---|
| Container | `jellyfin` |
| Image | `jellyfin/jellyfin:latest` |
| Public URL | `https://media.<domain>` |
| Private URL | `https://jellyfin.home` |
| Exposure | Gated through Caddy |
| Dependencies | Media folders, optional GPU/VA-API |
| Backup priority | Medium for config, variable for media |

**Purpose:** personal video media streaming.

### Jellyseerr

| Field | Value |
|---|---|
| Container | `jellyseerr` |
| Image | `fallenbagel/jellyseerr:latest` |
| Public URL | `https://requests.<domain>` |
| Exposure | Gated through Caddy |
| Dependencies | Jellyfin API |
| Backup priority | Medium |

**Purpose:** user media request and library discovery portal integrated with Jellyfin.

### Music Services

| Service | Container | URL | Purpose | Exposure | Backup Priority |
|---|---|---|---|---|---|
| Navidrome | `navidrome` | `https://music.<domain>`, `https://navidrome.home` | Personal music streaming | Gated + private | Medium |
| AudioMuse Flask | `audiomuse-ai-flask` | Internal | AI playlist companion for Navidrome | Private | Medium |
| AudioMuse Worker | `audiomuse-ai-worker` | Internal | Background audio analysis worker | Internal | Medium |
| AudioMuse Postgres | `audiomuse-postgres` | Internal | Database backend | Internal | High |
| AudioMuse Redis | `audiomuse-redis` | Internal | Task queue / cache | Internal | Low |

## AI and Automation

| Service | Container | URL | Purpose | Exposure | Backup Priority |
|---|---|---|---|---|---|
| Open WebUI | `open-webui` | `https://ai.home` | Self-hosted AI web interface | Private | Medium |
| n8n | `n8n` | `https://n8n.home` | Workflow automation | Private | High |

## DNS, VPN, Monitoring & Backups

| Service | Container / Host | URL / Role | Purpose | Exposure | Backup Priority |
|---|---|---|---|---|---|
| AdGuard Home | `adguardhome` | `https://adguard.home`, LAN DNS `53` | LAN DNS + `.home` rewrites + ad blocking | LAN / VPN only | High |
| wg-easy | `wg-easy` | `https://wg.home`, WireGuard `51820/udp` | Remote VPN access & client management | VPN public; UI private | Critical |
| Homepage | `homepage` | `https://home.home` | Internal homelab dashboard | Private | Medium |
| Uptime Kuma | `uptime-kuma` | `https://kuma.home` | Service availability monitoring | Private | High |
| Netdata | `netdata` | `https://netdata.home` | Host and Docker metrics | Private | Medium |
| Intel backup server | `192.168.0.10` | SSH only (Wake-on-LAN) | Nightly `rsync` target for `~/docker/` | Private LAN | Critical |

## Administrator Notes

- Public services enter exclusively through Caddy on ports `80/443`.
- Admin services stay behind VPN/LAN and private `.home` domains.
- Databases and config volumes are more important than Docker images.
- Any container publishing `0.0.0.0:<port>` is audited with `ss -tulpn` and `docker ps`.
