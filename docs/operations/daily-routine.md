---
tags:
  - maintenance
  - operations
  - daily
  - docker
---

# Daily Routine

> Goal: **10 minutes a day** to keep the homelab healthy and — most importantly —
> **learn to understand it** without depending on anyone.
> Every check includes the command, the *why*, and the alarm threshold.
> If a threshold is exceeded → see the relevant [runbook](./../runbooks/index.md).

## 1. Basic system health (2 min)

```bash
uptime
free -h
df -h /
```

| What I check | Meaning | I worry when |
|---|---|---|
| `load average` | CPU queue backlog | > 4.0 for more than 5 min |
| `used`/`available` RAM | memory in use/available | available < 1 GiB |
| `Use%` on `/` | disk space | > 80% (currently ~67%) |

**Why:** high load + low RAM + full disk = 90% of homelab problems.
Catching them before they become critical is the "home NOC" job.

## 2. Docker containers (2 min)

```bash
docker ps
docker ps -a --format '{{.Names}}: {{.Status}}' | grep -v Up
```

- The first command shows what is **running** right now.
- The second shows only containers that are **not Up** (exited, restarting, errored).

**I worry when:** a container keeps counting `Restarting (…)` — it means it's crash-looping.
Check its logs: `docker logs --tail 50 <container-name>`.

## 3. Dashboard and monitoring (1 min)

- Open **Homepage** (`https://home.home`) and glance at the status widgets: anything offline?
- Open **Uptime Kuma** (`https://kuma.home`) and check there are no red alerts.

**Rule:** if a service is down, first check whether it's a *global* issue (e.g. internet down, disk full) or an *isolated* one. Then follow the runbook, not the panic.

## 4. DNS and AdGuard (1 min)

```bash
docker exec adguardhome tail -n 20 /opt/adguardhome/conf/AdGuardHome.yaml 2>/dev/null | head -20
```

Or, simpler, open the AdGuard UI (`https://adguard.home`):

- Are DNS queries responding?
- How many queries blocked today? (if zero, something may be broken)
- The usual block rate is **20–30%** of queries.

**Why:** if AdGuard falls, all home DNS traffic stops. It's the service you notice first when it breaks.

## 5. Media services (1 min)

```bash
docker logs --tail 30 jellyfin 2>&1 | grep -iE 'error|warn' | tail -10
docker logs --tail 30 navidrome 2>&1 | grep -iE 'error|warn' | tail -10
```

- Are Jellyfin, Jellyseerr, and Navidrome healthy and responding through Caddy?
- Any transcoding errors, permission issues, or high CPU spikes?

## 6. Minecraft server (1 min)

```bash
docker logs --tail 20 crafty-controller 2>&1 | grep -iE 'error|warn' | tail -5
```

- Is the server reachable? (`<game-server-host>`)
- Players connected? (Crafty dashboard via Cloudflare Tunnel)
- Did the Discord bot report any RCON issues?

## 7. Last night's backup (1 min)

```bash
ls -lh ~/backups/ 2>/dev/null | tail -5
```

- Does last night's backup exist and have a plausible size (> a few MB)?
- If missing → check the job logs (see nightly-intel-backup runbook).

**Why:** a backup you never verified **is not a backup**. Verifying is 50% of the job.

## 8. System logs and security (1 min)

```bash
journalctl -p err -b --no-pager | tail -15
sudo fail2ban-client status 2>/dev/null | grep -A2 'Jail list' || echo 'fail2ban not installed or not active'
last -10 | head -10
```

| What I check | Meaning | I worry when |
|---|---|---|
| `journalctl` errors | kernel/systemd problems | errors repeating every boot |
| fail2ban jails | banned IPs | a jail with many bans today |
| `last` | who logged in | logins from suspicious IPs/times |

## 9. Homelab journal (30 sec)

Write **one line** about what you noticed, in a simple file:

```bash
echo "$(date '+%F %R') — container X restarted on its own, keeping an eye on it" >> ~/homelab-journal.log
```

**Why:** this is the part that turns you from "user who asks for help" into "operator".
Today's incidents will be tomorrow's runbooks.

---

## At a glance (first week)

| Day | Extra focus |
|---|---|
| Mon | Media services (Jellyfin, Navidrome) |
| Tue | Backups + disk |
| Wed | Security (fail2ban, logs) |
| Thu | Minecraft + Discord bot |
| Fri | DNS/AdGuard + network |
| Sat | Manual docker prune if needed |
| Sun | **Rest** — or update a container |

## Independence in 3 levels

1. **Level 1 (now):** run the checks, write down what you don't understand.
2. **Level 2 (in 2 weeks):** when a check triggers an alarm, open the runbook and try to fix it yourself.
3. **Level 3 (in 2 months):** you know by heart what every command checks and can explain it to someone else.

> 💡 When a problem wasted your time, open an issue in the
> [Incidents/Backlog](./../incidents/backlog.md) section: it's how you turn every
> error into knowledge.
