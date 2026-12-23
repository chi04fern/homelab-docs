# Overview

The homelab runs entirely on a **Ninkear M6** mini PC, with Ubuntu 24.04 and Docker Compose as the orchestrator.

## Network Flow

```mermaid
graph TD
    Internet -->|"*.<domain>"| Cloudflare
    Cloudflare -->|"A record (proxied)"| Router
    Cloudflare -->|"Tunnel (cloudflared)"| Ninkear

    Router -->|"192.168.0.11:80/443"| Caddy

    Ninkear --> Caddy
    Ninkear --> AdGuard
    Ninkear --> WireGuard

    Caddy -->|"reverse proxy"| Jellyfin
    Caddy -->|"reverse proxy"| Navidrome
    Caddy -->|"reverse proxy"| Nextcloud
    Caddy -->|"reverse proxy"| Jellyseerr
    Caddy -->|"internal .home"| OpenWebUI["Open WebUI"]
    Caddy -->|"internal .home"| n8n
    Caddy -->|"internal .home"| Homepage
    Caddy -->|"internal .home"| UptimeKuma["Uptime Kuma"]
    Caddy -->|"static /srv/docs"| MkDocs["MkDocs Docs"]

    Ninkear --> Crafty["Crafty Controller"]
    Crafty -->|"Paper 1.21.11"| Minecraft["Minecraft Server"]
    Crafty -->|"web UI via tunnel"| Cloudflare

    WireGuard -->|"remote clients"| Ninkear
    AdGuard -->|".home domains"| Caddy
```

## Services by Category

```mermaid
graph LR
    subgraph Ninkear M6
        subgraph Media & Music
            Jellyfin
            Jellyseerr
            Navidrome
            AudioMuse["AudioMuse AI"]
        end

        subgraph Cloud
            Nextcloud
            MariaDB
        end

        subgraph AI & Automation
            OpenWebUI["Open WebUI"]
            n8n
            Postgres["Postgres\n(AudioMuse)"]
            Redis["Redis\n(AudioMuse)"]
        end

        subgraph Gaming
            Crafty["Crafty Controller"]
            Minecraft["Paper 1.21.11"]
        end

        subgraph Networking & Proxy
            Caddy
            AdGuard["AdGuard Home"]
            WireGuard["WireGuard\n(wg-easy)"]
            Cloudflared["Cloudflare Tunnel"]
        end

        subgraph Management
            Homepage
            UptimeKuma["Uptime Kuma"]
            MkDocs["MkDocs Docs"]
            DiscordBots["Discord Bots"]
        end
    end
```

## Docker Network Layout

```mermaid
graph TD
    subgraph proxy network
        Caddy
        Jellyfin
        Navidrome
        Nextcloud
        Jellyseerr
        OpenWebUI["Open WebUI"]
        n8n
        Homepage
        UptimeKuma["Uptime Kuma"]
        AdGuard["AdGuard Home"]
        MkDocs["MkDocs Docs"]
    end

    subgraph audiomuse network
        AudioMuse["AudioMuse AI"]
        Postgres
        Redis
    end

    subgraph crafty network
        Crafty["Crafty Controller"]
        Minecraft["Paper 1.21.11"]
    end

    Caddy -->|"reverse proxy"| Jellyfin
    Caddy -->|"reverse proxy"| Navidrome
    Caddy -->|"reverse proxy"| Nextcloud
    Caddy -->|"reverse proxy"| MkDocs
    Jellyseerr -->|"API"| Jellyfin
```

## Sections

- :material-desktop-classic: [Hardware](hardware.md) — server and workstation specs
- :material-docker: [Services](services.md) — full list of all containers with ports and descriptions
- :material-lan: [Networking](networking.md) — Caddy, AdGuard, WireGuard, Docker networks
- :material-cloud: [Cloudflare Tunnel](cloudflare-tunnel.md) — tunnel setup for Crafty
