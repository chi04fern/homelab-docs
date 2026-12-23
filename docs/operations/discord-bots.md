---
tags:
  - discord
  - bots
  - automation
  - operations
---

# :material-discord: Discord Bots

Two Discord bots automate homelab management: one for controlling Docker services, the other for monitoring the Minecraft server.

---

## Overview

| Bot | Directory | Purpose |
|-----|-----------|---------|
| **Homelab Control Bot** | `~/homelab-control-bot/` | Start/stop Docker services, system diagnostics, health checks |
| **MC Discord Bot** | `~/mc-discord-bot/` | Minecraft server status (read-only) |

---

## Homelab Control Bot

A full-featured bot for daily homelab operations. It lets you start and stop services on demand via interactive buttons or slash commands, check server status, logs, and container ports.

### Managed Services

| Service | Description | Auto-stop after |
|---------|-------------|-----------------|
| :gear: **n8n** | Workflow automation | 4 hours |
| :musical_note: **Audiomuse** | AI music generator | 2 hours |
| :books: **Kavita** | Manga / eBook reader | Never |
| :globe_with_meridians: **WebVM Preview** | WebVM demo | 1 hour |
| :computer: **Linux Lab** | Educational Linux terminal | 1 hour |

!!! info "Auto-stop"
    Services with auto-stop are automatically shut down after the specified time if nobody restarts them. This prevents leaving containers running unnecessarily.

### Slash Commands

| Command | Description |
|---------|-------------|
| `/panel` | Opens the interactive panel with select menus and START / STOP / STATUS buttons |
| `/svc <service> <action>` | Quick command: start, stop, restart, or check the status of a service |
| `/sys` | Shows CPU, RAM, disk, uptime, temperature, system load |
| `/health` | HTTP health check for Caddy, Nextcloud, AdGuard, Uptime Kuma, Homepage |
| `/container` | Lists all Docker containers with status and ports |
| `/logs <service> [lines]` | Last lines of logs for a service (default 20, max 100) |
| `/disk` | Disk usage for `/` and `/home`, plus Docker summary (`docker system df`) |
| `/ports <service>` | Mapped ports for a Docker service |

### Interactive Panel (`/panel`)

The `/panel` command opens an embed with:

1. **Select menu** — pick the service to manage
2. **START button** — starts the service (only when stopped, disabled if already running)
3. **STOP button** — stops the service (owner only, disabled if already stopped)
4. **STATUS button** — refreshes the embed with the current state

The panel has a 10-minute timeout; after that it expires and the buttons stop responding.

### How it works

```
Discord → Python Bot → docker compose -f <path> up/down/restart → Docker Container
                    → curl → HTTP health check
                    → df / free / uptime / ps → System info
```

- Uses `docker compose` to start and stop services via their respective `docker-compose.yml` files
- The `/sys`, `/disk`, and `/container` commands execute real-time shell commands on the server
- `/health` curls each URL and measures response time in milliseconds
- **STOP** and **RESTART** actions are restricted to the owner (`<owner-discord-id>`, configured via `.env`)
- Logs are truncated to 1900 characters to stay within Discord's message limit

### `/sys` command — included info

- CPU model and core count
- Load average (1/5/15 minutes)
- CPU temperature (if available)
- RAM: total, used, free, percentage with progress bar
- Disk `/`: total, used, free, percentage with progress bar
- Server uptime
- Number of active processes

### `/health` command — tested services

| Service | URL |
|---------|-----|
| Caddy | `https://<domain>` |
| Nextcloud | `https://cloud.<domain>` |
| AdGuard | `https://adguard.home` |
| Uptime Kuma | `https://<status-host>` |
| Homepage | `https://home.home` |

---

## MC Discord Bot

A minimal status-only bot that responds to the `/mc` command to report whether the **CrazyComeback** Minecraft server is online and how many players are connected.

!!! warning "Status-only — no server control"
    This bot is strictly read-only. It **does not** start or stop the Minecraft server. The server runs 24/7 via Crafty Controller and is never manually toggled.

### `/mc` Command

Displays an embed with:

- :green_circle: **Status** — ✅ Online / 🔴 Offline
- **Players** — number of connected players (queried via RCON using the `list` command)
- **Address** — `<game-server-host>:<game-port>`

If the server is offline, the embed suggests checking Crafty Controller. If RCON is unreachable, it shows "❌ RCON".

### How it works

```
Discord → /mc → RCON (127.0.0.1:<rcon-port>) → /list → Player count
```

- Connects via local RCON on `<rcon-port>` using the `mcrcon` library
- Queries the `list` command to get online player count
- The server is Paper 1.21.11, running 24/7 via Crafty Controller
- The embed footer reads "Premium Vanilla SMP"

### What this bot does NOT do

- It does **not** start or stop the Minecraft server — the server is always-on
- It does **not** send console commands or RCON write operations
- It does **not** manage backups, whitelist, or server configuration

---

## Status verification

Both bots run as systemd services and restart automatically on crash.

```bash
# Homelab Control Bot
sudo systemctl status homelab-control-bot

# MC Discord Bot
sudo systemctl status mc-discord-bot
```

To view real-time logs:

```bash
# Homelab Control Bot
journalctl -u homelab-control-bot -n 30 --no-pager -f

# MC Discord Bot
journalctl -u mc-discord-bot -n 30 --no-pager -f
```

Useful troubleshooting commands:

```bash
# Restart a bot
sudo systemctl restart homelab-control-bot

# Check if the Python process is running
pgrep -af "python.*bot.py"

# Test that the Discord bot responds (send a message in the Discord server)
```

---

## Source code

Both bots are pure Python using the `discord.py` library:

| Bot | Path |
|-----|------|
| Homelab Control Bot | `~/homelab-control-bot/bot.py` |
| MC Discord Bot | `~/mc-discord-bot/bot.py` |

Typical structure:

```
~/homelab-control-bot/
├── bot.py                         # Main script
├── .env                           # Discord token (not in repo)
├── venv/                          # Python virtual environment
└── homelab-control-bot.service    # systemd service file

~/mc-discord-bot/
├── bot.py                         # Main script
├── .env                           # Discord token + RCON password
├── venv/                          # Python virtual environment
└── mc-discord-bot.service         # systemd service file
```
