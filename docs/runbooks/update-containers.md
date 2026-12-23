---
tags:
  - runbook
  - docker
  - updates
---

# Runbook: Update Containers

## Before Updating

```bash
docker ps
cd ~/docker/<stack>
docker compose ps
```

Confirm backups exist for critical stacks.

## Pull New Images

```bash
docker compose pull
```

## Recreate Containers

```bash
docker compose up -d
```

## Verify

```bash
docker compose ps
docker logs --tail=100 <container>
```

## Cleanup

```bash
docker image prune
```

!!! tip
    Update one stack at a time. If something breaks, rollback/debugging is much easier.
