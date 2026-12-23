---
tags:
  - incident
  - wireguard
  - vpn
  - networking
  - nat
---

# Incident: WireGuard Client Connected but No Internet

## Summary

A WireGuard client showed as connected, but internet or LAN access did not work correctly through the tunnel.

## Impact

Remote access was unreliable. The client could establish a VPN handshake but could not use the tunnel as expected.

## Symptoms

Possible symptoms:

- WireGuard app shows connected.
- No internet when VPN is enabled.
- Internal services do not load.
- DNS resolution fails while connected.
- Handshake exists but traffic does not pass.

Useful checks:

```bash
# On server
docker logs --tail=100 wg-easy
sudo sysctl net.ipv4.ip_forward
sudo iptables -t nat -S

# On client
ping 192.168.0.11
nslookup docs.home
```

## Root Cause

Common causes:

1. IP forwarding disabled on the server.
2. Missing NAT/masquerade rule for VPN clients.
3. Incorrect `AllowedIPs` on the client.
4. DNS server pushed to the client is unreachable.
5. Router/firewall blocking UDP WireGuard traffic.

For full-tunnel VPN, the client usually needs:

```text
AllowedIPs = 0.0.0.0/0, ::/0
```

For split-tunnel LAN-only access, it may use only LAN/VPN ranges.

## Diagnosis

Check IP forwarding:

```bash
sudo sysctl net.ipv4.ip_forward
```

Expected:

```text
net.ipv4.ip_forward = 1
```

Check WireGuard container status:

```bash
docker ps | grep wg-easy
docker logs --tail=100 wg-easy
```

Check UDP port listening/forwarding:

```bash
ss -ulpn | grep 51820
```

Check client config:

```text
AllowedIPs
DNS
Endpoint
```

## Resolution

Enable IPv4 forwarding if missing:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Persist it:

```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-wireguard.conf
sudo sysctl --system
```

Ensure NAT/masquerade is configured by wg-easy or host firewall rules.

Then restart wg-easy if needed:

```bash
docker restart wg-easy
```

## Verification

From the client while VPN is connected:

```bash
ping 192.168.0.11
curl -I https://docs.home
curl -I https://docs.chya43.it
```

Also verify DNS:

```bash
nslookup adguard.home
```

## Prevention

- Document whether clients are full-tunnel or split-tunnel.
- Monitor wg-easy availability.
- Keep the WireGuard UDP port documented in router/firewall notes.
- Keep client naming clear in wg-easy.

## Lessons Learned

A WireGuard handshake only proves that the encrypted tunnel starts. Internet/LAN access also depends on routing, NAT, forwarding, firewall rules, and DNS.
