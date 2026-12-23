---
tags:
  - incident
  - caddy
  - apache
  - ports
  - docker
---

# Incident: Caddy Blocked by Apache on Port 80

## Summary

Caddy could not bind to port `80` because Apache was already running on the host and occupying the same port.

## Impact

Public HTTP/HTTPS routing through Caddy was affected. If Caddy cannot bind to ports `80` and `443`, public services may become unreachable and certificate automation can fail.

## Symptoms

Possible symptoms:

```bash
docker logs caddy
ss -tulpn | grep ':80'
sudo systemctl status apache2
```

Expected clue:

```text
address already in use
```

## Root Cause

Only one process can listen on the same host IP/port combination. Apache was listening on port `80`, which should belong to Caddy on this server.

## Diagnosis

```bash
# Check who owns port 80
sudo ss -tulpn | grep ':80'

# Check Apache
sudo systemctl status apache2

# Check Caddy container logs
docker logs --tail=100 caddy
```

## Resolution

If Apache is not needed:

```bash
sudo systemctl stop apache2
sudo systemctl disable apache2
```

Then restart or reload Caddy:

```bash
docker restart caddy
```

## Verification

```bash
ss -tulpn | grep ':80'
docker ps | grep caddy
curl -I http://localhost
curl -I https://docs.chya43.it
```

## Prevention

- Caddy should be the only service binding public `80/443`.
- After installing packages, check whether they enabled background services.
- Document port ownership in the networking page.

## Lessons Learned

Ports are exclusive resources. Reverse proxy architecture works best when one edge service owns public HTTP/HTTPS and routes internally to containers.
