---
tags:
  - cloudflare
  - tunnel
  - networking
  - architecture
---

# :material-cloud: Cloudflare Tunnel

Cloudflare Tunnel (cloudflared) creates an encrypted tunnel between the homelab server and the Cloudflare network, allowing services to be exposed without opening any ports on the router. In this homelab it is used exclusively for **<game-server-host>**.

## What is Cloudflare Tunnel

Cloudflare Tunnel is a service that establishes an **outbound connection from inside the local network to Cloudflare**. A lightweight daemon (`cloudflared`) runs on the server, opens connections to the nearest Cloudflare Points of Presence (POPs), and Cloudflare routes the domain's traffic through these connections.

```
Internet (user)
    │
    ▼
Cloudflare edge network  ◄──── tunnel outbound ────  cloudflared
    │                                                    │
    │  (DNS resolved at Cloudflare nameservers)           │
    │                                                    ▼
    └──► router ──► Caddy ──► Services (port forwarding)
```

The result is that **no public ports need to be opened on the router**: the tunnel is initiated by the server, not by Cloudflare.

## Tunnel vs Orange Cloud (CDN Proxy)

| Aspect | Cloudflare Tunnel | Orange Cloud (CDN Proxy) |
|---|---|---|
| **Router ports** | None — outbound connection only | 80/443 must be open |
| **Origin IP visibility** | Only `cloudflared` via tunnel | Cloudflare IPs (known ranges) |
| **Supported services** | Any TCP/HTTP | HTTP/HTTPS only (port 80/443) |
| **Complexity** | Requires cloudflared container | Only CNAME/A record with proxy |
| **Encryption** | End-to-end tunnel | Cloudflare → origin only |
| **Used for** | <game-server-host> | docs, reti, media, cloud, … |

In the current setup:

- **<game-server-host>** → Cloudflare Tunnel. No ports exposed.
- **All other subdomains** (docs, reti, media, cloud, …) → Classic port forwarding with orange cloud (A records on Cloudflare, ports 80/443 open on the router, Caddy as reverse proxy).

### Historical Context

!!! info "How the tunnel came to be"

    The tunnel was originally set up when the ISP used **CGNAT (Carrier-Grade NAT)**, making it impossible to open public ports on the router. After switching to a static public IP (kept private — see [Not documenting the WAN IP](#not-documenting-the-wan-ip)), most services were migrated to A records with orange cloud proxy + port forwarding. Only **crafty** stays on the tunnel because its web UI doesn't need to be exposed on a public port — there's no reason to open a firewall hole for an admin interface that only a few people use.

## Not documenting the WAN IP

!!! warning "Deliberate omission"

    The static public IP of this network is **intentionally not documented here**, even though this site is public.

    A home-lab write-up that publishes its own WAN address hands an attacker the exact target to scan: every forwarded port, every Caddy vhost, and the knowledge that this is a residential line rather than a datacentre. It also ties a person's home address to a set of live services in a way that is trivially reversible.

    What is safe — and more useful — is documenting the *reasoning*: which ports are forwarded, why each one is justified, and why the address itself stays private. The full map lives in the private instance of these docs, reachable over WireGuard.

    Same rule applies to credentials: this site names secrets and says where they live. It never contains their values.

## How the Tunnel is Configured

The tunnel runs in a dedicated Docker container:

```yaml title="docker-compose.yml (cloudflared)"
services:
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: unless-stopped
    command: tunnel run
    environment:
      - TUNNEL_TOKEN=...  # token generated from the Cloudflare Dashboard
```

The token uniquely identifies the tunnel on the Cloudflare Dashboard and is the only configuration needed. Cloudflare exposes `<game-server-host>` and routes traffic through the tunnel.

Inside the local network, crafty listens on a fixed port (configured in the Cloudflare dashboard under Zero Trust → Tunnels → route). There is no Caddy reverse proxy in front of crafty because the tunnel connects Cloudflare directly to the Minecraft container.

### Topology

```mermaid
graph TD
    User["User"] -->|"<game-server-host>"| CF["Cloudflare Edge"]
    CF -->|"Tunnel outbound"| CFT["cloudflared container"]
    CFT -->|"localhost:XXXX"| Crafty["crafty container"]

    style CF fill:#f5a623,color:#000
    style CFT fill:#f5a623,color:#000
    style Crafty fill:#8e44ad,color:#fff
```

Unlike the standard architecture (router → Caddy → service), the tunnel completely bypasses Caddy. Cloudflare routes traffic directly to the cloudflared container, which forwards it to the crafty service.

## Useful Commands

### Check tunnel status

```bash
# Container status
docker ps --filter name=cloudflared --format "{{.Names}}  {{.Status}}"

# Recent logs
docker logs --tail=50 cloudflared

# Live logs (Ctrl+C to exit)
docker logs -f --tail=20 cloudflared
```

### Check metrics and connectivity

```bash
# Active connection statistics (inside the container)
docker exec cloudflared cloudflared tunnel info

# Ping the tunnel
docker exec cloudflared cloudflared tunnel diag
```

### Remote verification

```bash
# DNS resolution
dig +short <game-server-host>

# HTTP/HTTPS test (should return crafty's page)
curl -I https://<game-server-host>
```

!!! tip "Tunnel health check"
    If `dig` returns a Cloudflare IP (104.x.x.x or 172.x.x.x) and the service responds, the tunnel is working. If DNS resolves but the service doesn't respond, check the cloudflared logs.

## Pros and Cons vs Port Forwarding

### Advantages of the Tunnel

- :material-shield-check: **No open ports** on the router — no direct attacks on the public IP.
- :material-ip-network: **No exposed IP** — the origin is not scannable.
- :material-tunnel: **Bypasses NAT/CGNAT** — works anywhere with outbound connectivity.
- :material-lock: **Automatic TLS** — certificate managed by Cloudflare.
- :material-speed: **Cloudflare latency** — connects to the nearest POP.
- :material-console: **Centralized dashboard** — manage routes from the Zero Trust panel.

### Disadvantages

- :material-connection: **Extra hop** — slightly higher latency than a direct connection.
- :material-cloud-outline: **Cloudflare dependency** — if Cloudflare has issues, the service is unreachable.
- :material-wrench: **Additional complexity** — one more service to monitor.
- :material-tune: **Rate limiting** — Cloudflare may throttle traffic.
- :material-speedometer: **Bandwidth cap** — free tier has implicit limits (fine for admin UIs, less suited for streaming).

!!! warning "Single point of failure"
    If the `cloudflared` container goes down, **<game-server-host> becomes unreachable even if the crafty service itself is running fine**. The tunnel is the only path to reach it. Always check both the cloudflared container and the crafty container when troubleshooting.

## Security Notes

- The tunnel **does not replace service-level authentication**. crafty has its own login page; make sure it is protected by a strong password.
- The tunnel token is a critical secret — **do not commit it to public repositories**. Use environment variables or Docker secrets.
- Cloudflare Tunnel **does not provide end-to-end encryption beyond the Cloudflare POP** — traffic between the user and Cloudflare is HTTPS, and the tunnel between Cloudflare and cloudflared is encrypted. However, inside the local network, crafty sees traffic in cleartext unless you also configure TLS on the backend.
- For sensitive services, consider adding **Cloudflare Access** (additional authentication before reaching the tunnel).
- Monitor cloudflared logs: connection errors (such as `connection closed` or `handshake failed`) can indicate local network issues or firewall blocks.
- The tunnel is more secure than port forwarding but is not invulnerable. Keep both the `cloudflared` image and crafty up to date.
