---
tags:
  - security
  - exposure
  - caddy
  - docker
---

# Service Exposure Review

How this homelab decides what is allowed to be reachable from the internet, and
what deliberately is not.

!!! note "What this page does not contain"
    No real public service hostnames, credentials, or MAC addresses.
    The complete inventory — exact vhosts, host ports, and internal notes — is
    maintained in the private copy of these docs, so this public portfolio does
    not turn into a ready-made target list. The reasoning is public; the map is
    not. See
    [Not documenting the WAN IP](../architecture/cloudflare-tunnel.md#not-documenting-the-wan-ip).

## The model

Everything public enters through a single reverse proxy on `80/443`. Nothing is
published by pointing DNS at a container. The proxy is the only process that
faces the public internet, which makes it the only thing worth attacking first —
one host to reason about instead of thirty.

Traffic is then sorted into four tiers:

| Tier | Reachability | Examples of what belongs here |
|---|---|---|
| **Public** | Anyone, no credentials | Static documentation and portfolio sites — static builds with no dynamic backend and nothing to abuse |
| **Gated** | Public URL, credentials required | Self-hosted apps where the service runs its own login |
| **Shared** | Public URL, shared credentials | Material that belongs to other people (see below) |
| **Internal** | LAN or VPN only, self-signed TLS | Admin panels, monitoring, container management, dev servers |

Two decisions worth calling out:

**Admin interfaces are never publicly proxied.** DNS admin, VPN management,
monitoring dashboards, workflow editors, and infrastructure tooling — all
internal. An admin UI on the public internet is a password-only wall in front of
full host control, and passwords leak. The only public exception is an admin UI
that is genuinely needed off-site; it goes through a Cloudflare Tunnel rather
than an open port, so no firewall hole is required at all.

**Material that belongs to other people is never public.** One service on this
homelab hosts study material produced by a class group: lecture calendars, past
papers, classmates' own pages. None of that is mine to publish. It sits behind a
shared credential and the group decides who has it. This is a different
constraint from "is it convenient to keep public" — it is about whose data it is.

## Host ports that bypass the proxy

Publishing a container port on `0.0.0.0` puts it on the LAN without passing
through the proxy or its authentication. Several tools did this, and it is a
real weakness: the admin UI is reachable by anything that gets onto the network.

The fix is the same each time — bind to `127.0.0.1` when a proxy route already
exists, or drop the published port entirely:

```yaml
# Before: reachable from the whole LAN
ports:
  - "8080:8080"

# After: loopback only, reachable through the proxy
ports:
  - "127.0.0.1:8080:8080"
```

Docker complicates this in a way that surprises people: Docker writes its own
iptables rules, so **a published port can stay reachable even when the host
firewall looks restrictive.** A firewall that reads as closed is not evidence
that something is closed. Verify from the outside.

## Admin tools that stay private

Ad-blocking DNS admin · VPN management · workflow editors · availability
monitoring · game server managers · system metrics · internal dashboards ·
self-hosted AI interfaces.

## Resource limits

Every container on this host has an explicit memory limit, so one runaway
service cannot starve the rest. This matters more than it looks on a single
always-on machine: no limit means one process can exhaust the host and take
down monitoring and backups along with it.

Tiers, roughly:

| Workload | Limit |
|---|---|
| Game server manager | 4 GB |
| Media transcoding | 2 GB |
| Single-service apps (automation, LLM interface) | 1 GB |
| Monitoring, dashboards, helper services | 512 MB |
| Databases, reverse proxy, small services | 256 MB |

## Verifying exposure

Exposure is a property of the running system, not of the documentation. Check it
directly:

```bash
# What the host is actually listening on
ss -tulpn

# What Docker has published, and on which interfaces
docker ps --format "table {{.Names}}\t{{.Ports}}"

# What the proxy actually routes, as parsed config rather than as written text
docker exec caddy caddy adapt --config /etc/caddy/Caddyfile --pretty
```

!!! warning "Docker and firewalls"
    Docker-published ports bypass a simple firewall mental model. Verify
    exposure with `ss`, `docker ps`, and an external scan — a configuration that
    reads correctly is not proof of a state that is correct.

## Standing goal

Public users reach services through `80/443` via the proxy. Admin tools stay on
LAN/VPN or bind to loopback. Every time a route is added to the proxy, the
matching host port is removed from the compose file, so there is exactly one way
in and it is the way that is logged and authenticated.