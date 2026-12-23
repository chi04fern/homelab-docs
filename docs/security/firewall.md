---
tags:
  - security
  - firewall
  - ufw
  - docker
---

# Firewall

The firewall policy should be simple and intentional. On a residential
connection the goal is not to keep everything out — it is to make sure that what
is reachable is reachable **on purpose**, and that everything else is not
reachable by accident.

## The port-forwarding rule

Public traffic reaches this homelab through exactly three forwarded ports, all
terminated by the reverse proxy except the VPN one:

| Port | Protocol | Purpose |
|---:|---|---|
| 80 | TCP | HTTP — redirected to HTTPS by the proxy, certificate issuance |
| 443 | TCP/UDP | HTTPS — the only path for public services, HTTP/3 enabled |
| 51820 | UDP | WireGuard — remote administrative access |

Anything else — media servers, automation tools, dashboards, game servers — is
reached over that VPN or from the local network. That is the single most useful
decision on this page: the number of things a scanner can touch from the
internet is three, and none of them is an application.

!!! danger "Never forward"
    Do NOT forward DNS (`53` — turns a home connection into an open resolver,
    abusable by others for amplification attacks, and gets the IP blocklisted
    by upstream resolvers), admin UIs (monitoring, DNS admin, VPN management,
    workflow editors) or SSH. Admin access goes through LAN or VPN only.

!!! tip "Forwarding nothing is a valid option"
    Where a service only needs to be reachable by a few people, a tunnel is
    usually the better answer than a forwarded port: it requires no firewall
    change at all, and the service stays unlisted from the public internet.

## Check Current State

```bash
sudo ufw status verbose
ss -tulpn
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

## Conservative UFW Baseline

!!! warning
    Apply firewall changes only when you have console access or a confirmed
    SSH fallback. Enabling a firewall from a remote session over that same
    session is how people lose their own server. Docker may also require
    additional rules.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 51820/udp
sudo ufw enable
```

## Docker Caveat, which matters more than the rules above

Docker creates `iptables` rules when it publishes a port. The practical
consequence: **a port published by Docker can still be reachable even if UFW
appears restrictive.** Reading `ufw status` and concluding "closed" is a
mistake — the rule that matters is not the one UFW knows about.

This is why the check is empirical rather than declarative:

```bash
ss -tulpn                                           # host sockets
docker ps --format "table {{.Names}}\t{{.Ports}}"  # what Docker published
curl -I http://<host>:<port>                        # from another machine, ideally off-LAN
```

The last one is the only test that actually answers the question. Everything
else reports intent; only an off-LAN request reports reality.

## Design intent

- Public traffic enters through one reverse proxy, so there is a single choke
  point to reason about and to log.
- Administrative access uses the VPN, so authentication happens once, in one
  place, with a strong key — instead of scattering login forms across every
  admin interface on the LAN.
- Anything that does not need to be internet-reachable does not get a forwarded
  port. The default answer is no.