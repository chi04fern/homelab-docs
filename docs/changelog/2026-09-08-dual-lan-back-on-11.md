---
date: 2026-09-08
categories:
  - network
  - ops
tags:
  - networking
  - lan
  - ip
  - dhcp
---

# Dual LAN on 2.5 GbE — back on 192.168.0.11

After a cable move on 2026-09-05 the server was running on the **1 GbE** NIC (`enp3s0`) as `192.168.0.4`, and several service configs were repointed from `.11` to `.4`. On 2026-09-08 both Ethernet ports were cabled to the router for redundancy, which brought the **2.5 GbE** port (`eno1`) back up at `192.168.0.11` — the original server identity.

## What changed

- `eno1` (Realtek RTL8125, 2.5 GbE) is the **primary uplink**: `192.168.0.11`, link at **2500 Mbps**, default route via `eno1` (lowest metric).
- `enp3s0` (Realtek RTL8111, 1 GbE) is the **failover uplink**: `192.168.0.4`, higher route metric.
- The **orange LED** on the 2.5 GbE port is normal — it indicates a 2.5 GbE link (green = 1 GbE).
- Router **port forwarding target restored to `192.168.0.11`**: 80/443 TCP + 51820 UDP.
- Service configs repointed from `.4` back to `.11` (backups with suffix `-ripasso-11`):
  - Vikunja `VIKUNJA_SERVICE_PUBLICURL`
  - Homepage `services.yaml` (8 hrefs)
  - Jellyseerr Jellyfin connection self-healed once `.11` was reachable again.

## Verified

```bash
cat /sys/class/net/eno1/speed        # 2500
ip route | grep default              # via 192.168.0.1 dev eno1
curl -s -o /dev/null -w '%{http_code}' http://192.168.0.11:3456/   # 200
```

## Pending (host route metrics)

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.route-metric 100   # eno1 = primary
sudo nmcli connection modify "Wired connection 2" ipv4.route-metric 200   # enp3s0 = backup
```

Plus a DHCP reservation on the router: `192.168.0.11` → MAC `<eno1-mac>` (`eno1`), so the identity survives lease expiry/reboots.

## Lessons learned

- Two NICs on the same subnet give **outbound failover only** — inbound forwards point to a single IP (`.11`), so a downed `eno1` takes public services with it.
- A "dead" NIC port is often just **no physical link** (NO-CARRIER): the OS side was already up and auto-connecting; plugging in the cable was the fix.
- The DHCP-assigned default route is not guaranteed stable across reboots — fix metrics explicitly if the primary link matters.
