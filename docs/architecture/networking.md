---
tags:
  - networking
  - caddy
  - dns
  - wireguard
  - docker
---

# Networking

The homelab network is built around four pieces:

- **Router** — forwards selected traffic to the server.
- **Caddy** — reverse proxy and TLS termination.
- **AdGuard Home** — LAN DNS and `.home` rewrites.
- **WireGuard / wg-easy** — secure remote access.

## General Diagram

```mermaid
graph TD
    Internet --> Cloudflare
    Cloudflare -->|"*.<domain>"| Router
    Router -->|"80/443 + VPN"| Ninkear["Ninkear M6\n192.168.0.11"]

    Ninkear --> Caddy
    Ninkear --> AdGuard["AdGuard Home"]
    Ninkear --> WireGuard["WireGuard / wg-easy"]
    Ninkear --> Docker["Docker Services"]

    Caddy --> Public["Public HTTPS services"]
    Caddy --> Private["Private .home services"]
    AdGuard --> HomeDNS[".home DNS rewrites"]
    WireGuard --> Remote["Remote clients"]
```

## Dual LAN Uplinks (2026-09)

Both wired NICs on the Ninkear are connected to the router:

| Interface | Chip / speed | IP | Role |
|---|---|---|---|
| `eno1` | RTL8125 **2.5 GbE** | `192.168.0.11` | Primary uplink (default route) |
| `enp3s0` | RTL8111 1 GbE | `192.168.0.4` | Failover uplink (higher route metric) |
| `wlp2s0` | RTL8852BE WiFi | `192.168.0.2` | WiFi (rarely used) |

- Link LED on `eno1` is **orange when the 2.5 GbE link is up** (green = 1 GbE) — orange is expected, not a fault.
- Verify with: `cat /sys/class/net/eno1/speed` → `2500` when linked.
- Router **port forwarding targets `192.168.0.11`** (see [Firewall](../security/firewall.md)).

!!! warning "Failover is outbound-only"
    With two NICs on the same L2 subnet, the backup uplink only takes over **outbound** traffic if `eno1` drops. Inbound port-forwards point to `192.168.0.11`, so if the 2.5 GbE cable/port goes down, publicly forwarded services stay down until `eno1` is back. Real link aggregation would need switch-side LACP support.

!!! tip "Stability checklist"
    - Reserve `192.168.0.11` in the router DHCP for the `eno1` MAC (`<eno1-mac>`) so the server keeps its identity.
    - Fix route metrics so `eno1` always wins after reboot (requires sudo):

    ```bash
    sudo nmcli connection modify "Wired connection 1" ipv4.route-metric 100   # eno1
    sudo nmcli connection modify "Wired connection 2" ipv4.route-metric 200   # enp3s0
    ```

## Public HTTPS Request Flow

```mermaid
sequenceDiagram
    participant User
    participant Cloudflare
    participant Router
    participant Caddy
    participant Service

    User->>Cloudflare: https://docs.chya43.it
    Cloudflare->>Router: DNS/proxy route
    Router->>Caddy: TCP 443
    Caddy->>Service: Static /srv/docs or internal container
    Service-->>Caddy: HTTP response
    Caddy-->>User: HTTPS response
```

## Internal `.home` Request Flow

```mermaid
sequenceDiagram
    participant Laptop
    participant AdGuard
    participant Caddy
    participant Service

    Laptop->>AdGuard: adguard.home?
    AdGuard-->>Laptop: 192.168.0.11
    Laptop->>Caddy: https://adguard.home
    Caddy->>Service: reverse_proxy adguardhome:80
    Service-->>Caddy: Response
    Caddy-->>Laptop: Internal HTTPS response
```

## Reverse Proxy — Caddy

Caddy handles HTTP/HTTPS routing.

Public routes use normal Let's Encrypt certificates. Internal `.home` routes use:

```caddyfile
tls internal
```

!!! warning "Important"
    Do not mix `tls internal` with public domains. Public domains should use public certificates; `.home` domains can use Caddy internal CA.

Useful commands:

```bash
docker logs --tail=100 caddy
docker exec caddy caddy validate --config /etc/caddy/Caddyfile
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

## DNS — AdGuard Home

AdGuard Home provides:

- ad-blocking DNS filtering;
- `.home` domain rewrites to the homelab server;
- LAN DNS control.

Private UI:

```text
https://adguard.home
```

!!! note
    If AdGuard goes down and the LAN depends on it, DNS resolution can fail for clients. Monitor it.

## VPN — WireGuard / wg-easy

WireGuard gives secure remote access to internal services without exposing every admin panel publicly.

- VPN port: usually `51820/udp`
- Admin UI: `https://wg.home`

## Ports Exposed on Host

Use this to review real exposure:

```bash
ss -tulpn
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

Standard infrastructure ports exposed on the host / router:

| Port | Service | Scope |
|---:|---|---|
| 80/443 | Caddy | Public reverse proxy (only public HTTP/HTTPS entry point) |
| 51820/udp | WireGuard | Public VPN endpoint for remote administration |
| 53 | AdGuard Home | LAN/VPN DNS only (never forwarded on router) |

Application containers stay on internal Docker networks behind Caddy (`.home` or gated HTTPS) rather than exposing individual management ports to the internet. See [Service Exposure Review](../security/exposure.md).
