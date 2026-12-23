---
tags:
  - runbook
  - docker
  - troubleshooting
---

# Runbook: Docker Health Check

## When to Use

Use this when a service is down, slow, or unreachable.

## Quick Check

```bash
docker ps
docker ps -a
docker compose ls
```

## Check Logs

```bash
docker logs --tail=100 <container_name>
```

## Check Ports

```bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
ss -tulpn
```

## Check Container Details

```bash
docker inspect <container_name>
docker stats --no-stream
```

## Common Symptoms

| Symptom | Possible Cause |
|---|---|
| Restarting container | Bad config, permissions, missing env variable |
| Service unreachable | Wrong port, wrong Docker network, Caddy route issue |
| Database app broken | Database container down or credentials changed |
| DNS problem | AdGuard down or bad rewrite |

## Verification

```bash
curl -I http://127.0.0.1:<port>
docker ps --format "table {{.Names}}\t{{.Status}}"
```
