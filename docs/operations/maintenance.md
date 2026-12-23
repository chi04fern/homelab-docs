---
tags:
  - maintenance
  - operations
  - docker
---

# Maintenance Checklist

> **Have 10 minutes a day?** Start with the [Daily Routine](./daily-routine.md) —
> the daily version of this checklist built for quick operational checks.

## Weekly Cleanup (Automatic)

The server runs an automatic cleanup every Sunday at 04:00:

```cron
0 4 * * 0 ~/cleanup.sh
```

What `cleanup.sh` does:

```bash
apt update && apt upgrade -y          # System package updates
apt autoremove && apt autoclean       # Remove unused packages
docker system prune -f                # Unused containers/networks
docker builder prune -f               # Build cache cleanup
journalctl --vacuum-time=7d           # Keep last 7 days of journal logs
```

## Weekly Checks

```bash
# System health
df -h
free -h
uptime
systemctl --failed --no-pager

# Docker health
docker ps
docker ps -a
docker system df
```

Look for:

- disk above 80%;
- containers restarting repeatedly;
- failed systemd units;
- unusual RAM/CPU usage;
- monitoring alerts.

## Monthly Checks

```bash
sudo apt update
apt list --upgradable

docker compose ls
docker images
```

Before updates:

1. Confirm backups exist.
2. Read release notes for critical services if needed.
3. Update one stack at a time.
4. Verify after each change.

## Useful Cleanup

```bash
# Show Docker disk usage
docker system df

# Remove unused images
docker image prune

# Remove build cache
docker builder prune
```
