---
tags:
  - runbook
  - caddy
  - reverse-proxy
---

# Runbook: Caddy Reload

## When to Use

Use this after editing the Caddyfile.

## Backup Caddyfile

```bash
cd ~/docker/proxy
cp Caddyfile Caddyfile.backup-$(date +%F-%H%M%S)
```

## Validate Config

```bash
docker exec caddy caddy validate --config /etc/caddy/Caddyfile
```

## Reload Without Restart

```bash
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

## Check Logs

```bash
docker logs --tail=100 caddy
```

## Verify Route

```bash
curl -I https://docs.chya43.it
curl -I https://cloud.<domain>
```

!!! warning
    Reload only after validation passes. If validation fails, restore the backup or fix the syntax first.
