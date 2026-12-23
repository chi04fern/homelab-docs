---
tags:
  - security
  - fail2ban
  - ssh
  - nextcloud
---

# Fail2Ban Configuration

Fail2Ban protects against brute-force attacks on SSH and Nextcloud login.

## Active Jails

| Jail | Service | Max Retry | Ban Time | Find Time | Log Source |
|------|---------|-----------|----------|-----------|------------|
| sshd | SSH | 5 attempts | 10 min | 10 min | systemd journal |
| nextcloud | Nextcloud login | 3 attempts | 24 h | 12 h | `/srv/nextcloud/data/nextcloud.log` |

!!! warning "sshd-ddos jail does not exist"
    Earlier versions of this doc listed an `sshd-ddos` jail. This jail is **not configured** on this system. Only `sshd` and `nextcloud` are active.

## How It's Actually Configured

There is **no** `jail.local` file. The configuration is split across two files:

1. **`/etc/fail2ban/jail.d/defaults-debian.conf`** — enables `sshd` with all defaults.
2. **`/etc/fail2ban/jail.d/nextcloud.local`** — enables the Nextcloud jail with custom parameters.

### Defaults (from `/etc/fail2ban/jail.conf`)

```
bantime  = 10m
findtime = 10m
maxretry = 5
```

### SSH Jail (`sshd`)

Enabled in `defaults-debian.conf`. Uses **all default values** — there is no per-jail override:

- `maxretry = 5`
- `bantime = 10m`
- `findtime = 10m`
- `banaction = nftables`
- `backend = systemd` (journald)

### Nextcloud Jail (`nextcloud`)

Defined in `nextcloud.local`:

```ini
[nextcloud]
backend     = auto
enabled     = true
port        = 80,443
protocol    = tcp
filter      = nextcloud
maxretry    = 3
bantime     = 86400     # 24 hours
findtime    = 43200     # 12 hours
logpath     = /srv/nextcloud/data/nextcloud.log
```

The filter (`/etc/fail2ban/filter.d/nextcloud.conf`) matches two patterns in Nextcloud's JSON-format logs:

- `Login failed:` — failed authentication attempts.
- `Trusted domain error.` — requests from untrusted domain headers.

## Firewall Backend

!!! tip "nftables, not UFW"
    Fail2Ban is configured to use **nftables** as its ban action:

    - `banaction = nftables`
    - `banaction_allports = nftables[type=allports]`

    UFW is installed but **not active**. Bans applied by fail2ban are **invisible** to `ufw status`. To inspect active bans:

    ```bash
    sudo nft list ruleset
    ```

## System Status

| Property | Value |
|----------|-------|
| fail2ban service | `active` since 2026-07-22 |
| Running since | 4 days |
| Memory usage | ~98 MB |
| Banned IPs (sshd) | 0 |
| Banned IPs (nextcloud) | 0 |

The service has been running for 4 days with no banned IPs recorded. The ban log (`/var/log/fail2ban.log`) shows only a log rotation entry — no ban events so far.

## Verification Commands

```bash
# Check fail2ban is running
systemctl status fail2ban

# List active jails
sudo fail2ban-client status

# Check SSH jail details
sudo fail2ban-client status sshd

# Check Nextcloud jail details
sudo fail2ban-client status nextcloud

# View live fail2ban log
sudo tail -f /var/log/fail2ban.log

# View nftables rules (includes fail2ban bans)
sudo nft list ruleset
```

## Lessons Learned

### Always Verify Config Files Before Documenting

The previous version of this documentation referenced a `custom.local` config file that **did not exist** on this system. Always check the actual files:

```bash
ls /etc/fail2ban/jail.d/
# Example output:
# defaults-debian.conf  nextcloud.local
```

### Docker Containers Don't Log to Syslog

Nextcloud runs **inside Docker**. By default, container logs go to stdout/stderr (visible via `docker logs`), not to a host file. The configured log path `/srv/nextcloud/data/nextcloud.log` **may not exist** on the host unless a bind mount is set up inside the container.

This means:

- The `nextcloud` jail is **configured** but may not actually **match** any traffic unless log forwarding is wired up.
- To make it work, you need to either:
    - Bind-mount Nextcloud's `data/nextcloud.log` out of the container to the host path.
    - Or use `docker logs` + a log shipper to pipe container logs to a file fail2ban can read.

### nftables Rules Are Invisible to UFW

Fail2Ban uses `nftables` as the ban action. Even though UFW is installed, bans applied by fail2ban won't show up in `ufw status`. Always use `sudo nft list ruleset` to see fail2ban's firewall rules.

### SSH Jail Uses journald Backend

The `sshd` jail uses `backend = systemd`, which reads SSH authentication events directly from the systemd journal. This works **without any log file configuration** — no need to point it at `/var/log/auth.log` or similar.
