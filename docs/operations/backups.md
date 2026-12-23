---
tags:
  - backups
  - operations
  - nextcloud
  - docker
---

# Backup Strategy

Backups protect the data that cannot be easily rebuilt.

## Critical Data

| Data | Why it matters | Priority |
|---|---|---|
| Docker Compose files | Defines the infrastructure | Critical |
| `.env` files | Secrets and service settings | Critical |
| Caddyfile | Public/private routing | High |
| Nextcloud files | Personal data | Critical |
| Nextcloud MariaDB database | Nextcloud metadata/users/config | Critical |
| n8n data | Workflows and credentials | High |
| AdGuard config | DNS rewrites/filtering | High |
| wg-easy config | VPN clients/keys | Critical |
| MkDocs and study portal content | Documentation/study material | High |

## Rebuildable Data

- Docker images
- Package caches
- Temporary containers
- Build cache

## Manual Config Backup

```bash
mkdir -p ~/backups/manual-$(date +%F)
cp -a ~/docker ~/backups/manual-$(date +%F)/
```

## Automated Intel Backup Server

An unused Intel desktop has been repurposed as a LAN backup server for the Ninkear mini PC.

| Field | Value |
|---|---|
| Backup server | Intel desktop |
| IP address | `192.168.0.10` |
| Source | `~/docker/` on Ninkear |
| Destination | `/srv/backups/ninkear/` on Intel |
| Schedule | daily at `03:00` |
| Script | `~/scripts/nightly-intel-backup.sh` |
| Log | `~/logs/nightly-backup.log` |

The Ninkear sends a Wake-on-LAN packet, waits for SSH, runs `rsync`, then shuts down the Intel machine after the backup.

!!! warning "Partial backup risk"
    The current `rsync` backup can miss root-owned/container-owned Docker volume files. Check the log for `Permission denied` and `rsync error code 23`. Database-backed services may need dumps or service-specific backup steps.

Operational details are documented in [Nightly Intel Backup](../runbooks/nightly-intel-backup.md).

## Nextcloud Database Dump

Adjust database/user names according to the real `.env` values.

```bash
docker exec nextcloud-db mariadb-dump -u root -p nextcloud > nextcloud-$(date +%F).sql
```

## Restore Thinking

A restore plan should answer:

1. Can Docker be reinstalled on a fresh server?
2. Can `~/docker` be restored?
3. Are `.env` files present?
4. Are databases dumped and restorable?
5. Are DNS/Caddy routes documented?
6. Can critical services be verified after restore?

## Verification

```bash
# Check backup exists
ls -lh ~/backups/

# Check recent backup files
find ~/backups -type f -mtime -7 -ls
```

!!! warning
    A backup that has never been restored is only a hope. Test restore of at least one small service or config directory.
