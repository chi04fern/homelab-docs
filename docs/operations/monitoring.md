---
tags:
  - monitoring
  - uptime-kuma
  - operations
---

# Monitoring

Monitoring should answer: is the service alive, reachable, and healthy?

## Uptime Kuma

Private URL:

```text
https://kuma.home
```

## Netdata

Private URL:

```text
https://netdata.home
```

Netdata provides real-time metrics for the host and Docker containers:

- CPU, RAM, load average, processes
- disk usage, disk I/O, filesystem pressure
- network traffic and interface activity
- Docker container resource usage
- built-in alerts for common system problems

Deployment location:

```text
~/docker/netdata/docker-compose.yml
```

Access model:

- attached only to the Docker `proxy` network;
- no public `ports:` mapping;
- reachable through Caddy as internal `netdata.home`;
- DNS rewrite handled by AdGuard Home to `192.168.0.11`.

Useful checks:

```bash
docker ps --filter name=netdata
docker logs --tail=80 netdata
curl -k https://netdata.home/api/v1/info
```

## Why this matters

Monitoring is the operational layer that turns a collection of services into something maintainable.
The goal is not only to receive an alert, but to understand:

1. Which service is affected?
2. Is the problem public, private, DNS-related, Docker-related, or host-related?
3. Is there user impact?
4. What evidence can be collected before changing anything?
5. Does the issue need escalation, documentation, or a runbook update?

This is good practice for a junior monitoring/NOC/helpdesk infrastructure role because it trains calm diagnosis, communication, and repeatable checks.

## Basic alert workflow

When an alert appears:

1. Confirm the symptom from another point of view: browser, `curl`, DNS lookup, or container status.
2. Check whether the problem affects one service or multiple services.
3. Inspect the reverse proxy first for public services: Caddy route, TLS, upstream container.
4. Check Docker status and recent logs.
5. Check host resources: disk, memory, CPU load, failed services.
6. Record what happened in an incident note if it was not trivial.

Useful first commands:

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker logs --tail=100 caddy
df -h
free -h
systemctl --failed --no-pager
```

## Recommended Checks

| Check | Type | Why |
|---|---|---|
| `https://docs.chya43.it` | HTTPS | Documentation public availability |
| `https://<study-host>` | HTTPS | Shared study portal availability |
| `https://cloud.<domain>` | HTTPS | Nextcloud availability |
| `https://media.<domain>` | HTTPS | Jellyfin availability |
| `https://adguard.home` | HTTPS/private | DNS admin availability |
| DNS `<domain>` | DNS | Domain resolution |
| Disk usage | System/script | Prevent full disk |
| Backup job | Script/log | Detect failed backups |

## Docker Health Snapshot

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
```

## Alert Priorities

High priority:

- Caddy down
- AdGuard DNS down
- Nextcloud down
- disk over 80–90%
- backup failed
- VPN down when remote access is needed
