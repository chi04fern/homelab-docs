---
tags:
  - runbook
  - wireguard
  - vpn
---

# Runbook: Create WireGuard Client

## When to Use

Use this when adding a phone, laptop, or remote device to the VPN.

## Access wg-easy

Private URL:

```text
https://wg.home
```

## Steps

1. Open wg-easy.
2. Create a new client with a clear name, for example `acer-nitro` or `phone-chirath`.
3. Download or scan the generated config/QR code.
4. Import it into the WireGuard app.
5. Connect from outside the LAN if possible.

## Verify on Client

```bash
ping 192.168.0.11
```

Try internal services:

```text
https://home.home
https://docs.home
https://adguard.home
```

## Troubleshooting

If connected but no internet/LAN access:

- Check AllowedIPs on the client.
- Check IP forwarding on the server.
- Check NAT/masquerade rules.
- Check router port forwarding for WireGuard UDP.
- Check DNS settings pushed to the client.
