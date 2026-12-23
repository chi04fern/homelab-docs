---
tags:
  - runbook
  - disk
  - maintenance
---

# Runbook: Check Disk Usage

## Quick Check

```bash
df -h
```

## Check Docker Usage

```bash
docker system df
```

## Find Large Directories

```bash
sudo du -h --max-depth=1 ~/docker | sort -h
```

## Clean Unused Docker Images

```bash
docker image prune
```

## Warning Thresholds

| Disk Usage | Action |
|---:|---|
| 70% | Watch trend |
| 80% | Clean/cache review |
| 90% | Urgent cleanup/expand storage |
| 95%+ | Risk of service failure |

!!! danger
    Do not delete Docker volumes unless you know which service owns them. Volumes may contain databases or app data.
