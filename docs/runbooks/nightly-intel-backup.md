---
tags:
  - backups
  - operations
  - rsync
  - wake-on-lan
  - intel-backup
---

# Nightly Intel Backup Server

This runbook documents the old desktop PC now used as an automated backup target for the Ninkear mini PC.

## Purpose

Use otherwise unused hardware as a LAN backup server for the main homelab host.

```text
Ninkear mini PC
└── ~/docker/
    └── rsync over SSH every night
        └── Intel backup server: 192.168.0.10:/srv/backups/ninkear/
```

The backup server is powered on only when needed: the Ninkear wakes it with Wake-on-LAN, syncs the Docker folder, then shuts it down.

## Hardware

| Component | Details |
|---|---|
| CPU | Intel Core i3-8100 |
| RAM | 8 GB DDR4 |
| GPU | NVIDIA GT 1030, 2 GB VRAM |
| Storage | 256 GB SSD |
| OS | Ubuntu Server |
| LAN IP | `192.168.0.10` |
| Role | Backup server for Ninkear Docker configuration/data |

## Setup Notes

During setup, the machine initially had network issues:

- Ubuntu Server did not have useful wireless/network tools available after install.
- DHCP reservation/static IP assignment did not work cleanly at first.
- Temporary internet was provided through phone USB tethering.
- Network tools were installed using the tethered connection.
- Wi-Fi was configured successfully.
- SSH access was enabled.
- Ethernet configuration was then adjusted so the machine could be used on the home LAN.

This made the machine reachable as:

```text
192.168.0.10
```

## Cron Job on Ninkear

The Ninkear user crontab runs the backup script daily at 03:00:

```cron
0 3 * * * ~/scripts/nightly-intel-backup.sh
```

Check with:

```bash
crontab -l
```

## Backup Script

Current script path on Ninkear:

```text
~/scripts/nightly-intel-backup.sh
```

Current behavior:

1. Send Wake-on-LAN magic packet to the Intel backup server.
2. Wait until SSH responds on `192.168.0.10`.
3. Dump Nextcloud database: `docker exec nextcloud-db mysqldump --single-transaction --all-databases` → `~/backups/nextcloud-db-YYYYMMDD.sql.gz`
4. Run `rsync` from `~/docker/` to `/srv/backups/ninkear/` on the Intel machine.
5. Shut down the Intel machine after the sync.
6. Write logs to `~/logs/nightly-backup.log`.

Updated 2026-07-24: Added MySQL dump + gzip before rsync.

Relevant variables:

```bash
INTEL_IP="192.168.0.10"
INTEL_MAC="<backup-host-mac>"
LOG="$HOME/logs/nightly-backup.log"
```

Core sync command:

```bash
rsync -avh --delete \
    "$HOME/docker/" \
    <user>@"$INTEL_IP":/srv/backups/ninkear/
```

## Verification

Check the latest log:

```bash
tail -n 100 ~/logs/nightly-backup.log
```

Check whether the Intel machine is reachable while powered on:

```bash
ping -c 2 192.168.0.10
ssh <user>@192.168.0.10 'hostname; df -h /srv/backups/ninkear'
```

Check backup contents on the Intel machine:

```bash
ssh <user>@192.168.0.10 'find /srv/backups/ninkear -maxdepth 2 -type d | sort | head -n 50'
```

## Known Limitations

!!! warning "Current rsync limitations"
    Some Docker volume files may be owned by root or container users. If the backup log shows `Permission denied` and `rsync error code 23`, the backup is partial.

Known examples that may need special handling:

- AdGuard work directory
- Nextcloud data/database files
- MariaDB/MySQL directories
- Postgres data directories
- Redis dump files
- application caches and plugin directories

## Improvement Checklist

- ✅ **Database dump**: MySQL dump via mysqldump now runs before rsync (2026-07-24).
- Memory limits added to all Docker containers via compose and docker update (2026-07-24).
- Docker image prune reclaimed 36GB (2026-07-24).
- Add a timeout while waiting for SSH so the script cannot hang forever if the Intel machine does not wake.
- Check the `rsync` exit code before printing `Backup completed`.
- Avoid shutting down the Intel server if the backup fails and troubleshooting is needed.
- Decide whether to use `sudo rsync`, database dumps, or service-specific backups for root-owned Docker volumes.
- Test restore of at least one small Compose service from `/srv/backups/ninkear/`.
- Consider migrating to `restic` or `borg` later for versioned, deduplicated backups.

## Restore Test Reminder

A backup is not proven until a restore has been tested.

Minimum restore test:

```text
1. Copy one non-critical service directory from the Intel backup server.
2. Start it on a test path or test host.
3. Confirm the compose file, env file, and persistent data are usable.
4. Document any missing permissions or database dump requirements.
```
