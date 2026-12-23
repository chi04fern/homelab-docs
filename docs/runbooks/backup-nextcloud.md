---
tags:
  - runbook
  - nextcloud
  - backups
---

# Runbook: Backup Nextcloud

## What Must Be Backed Up

- Nextcloud files/data directory
- Nextcloud config
- MariaDB database
- Docker Compose and `.env` files

## Put Nextcloud in Maintenance Mode

```bash
docker exec -u www-data nextcloud php occ maintenance:mode --on
```

## Dump Database

Adjust credentials based on the real environment file.

```bash
docker exec nextcloud-db mariadb-dump -u root -p nextcloud > nextcloud-$(date +%F).sql
```

## Copy Config/Data

```bash
mkdir -p ~/backups/nextcloud-$(date +%F)
cp -a ~/docker/nextcloud ~/backups/nextcloud-$(date +%F)/
```

## Disable Maintenance Mode

```bash
docker exec -u www-data nextcloud php occ maintenance:mode --off
```

## Verify

```bash
ls -lh ~/backups/nextcloud-$(date +%F)
curl -I https://cloud.<domain>
```

!!! warning
    Database dumps are essential. Copying only files is not a full Nextcloud backup.
