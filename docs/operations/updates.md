---
tags:
  - updates
  - docker
  - operations
---

# Updates

Updates should be controlled, reversible, and verified.

## System Packages

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
```

## Docker Compose Stack Update

Run inside the stack directory:

```bash
docker compose pull
docker compose up -d
docker compose ps
```

## After Updating

Verify:

```bash
docker ps
docker logs --tail=100 <container>
curl -I https://docs.chya43.it
```

## Safe Update Rule

Update one logical stack at a time, not the whole homelab blindly.

Recommended order:

1. Backup configs/databases.
2. Update non-critical services first.
3. Update critical services during low-use time.
4. Verify monitoring.
5. Document any incident.
