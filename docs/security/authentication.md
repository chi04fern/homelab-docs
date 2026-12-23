---
tags:
  - security
  - authentication
---

# Authentication

Every service exposed publicly or used for administration needs strong authentication.

## High-Priority Services

Review these first:

- Nextcloud
- Jellyfin
- Jellyseerr
- Navidrome
- n8n
- Open WebUI
- AdGuard Home
- wg-easy

## Checklist

For each service:

- [ ] Strong unique password
- [ ] 2FA enabled if available
- [ ] Public exposure is intentional
- [ ] Admin panels are private/VPN-only where possible
- [ ] Default credentials changed
- [ ] Recovery email/token stored safely
- [ ] Backups include config and user data

## Rule of Thumb

If a service can control containers, DNS, VPN, automations, or personal files, treat it as an admin service.
