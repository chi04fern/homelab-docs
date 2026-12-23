---
tags:
  - security
  - homelab
---

# :material-shield-lock: Security

Security notes for the homelab: public exposure, firewall thinking, authentication, and safe remote access.

## Pages

- :material-earth: [Service Exposure](exposure.md) — public vs private/admin services
- :material-firewall: [Firewall](firewall.md) — host firewall checks and Docker caveats
- :material-account-lock: [Authentication](authentication.md) — account and admin panel hardening
- :material-alert-outline: [Fail2Ban](fail2ban.md) — brute-force protection

## Security Philosophy

The safest default is:

1. Public traffic enters only through Caddy on `80/443`.
2. Admin panels stay private behind LAN/VPN.
3. Every public service has HTTPS and strong authentication.
4. Backups exist before risky changes.
5. Logs and monitoring confirm what is actually happening.
