---
tags:
  - discord
  - minecraft
  - runbooks
  - bots
---

# Minecraft Discord Bot — Server Status

The MC Discord Bot provides a single `/mc` command that shows the Minecraft server's online status and current player count. It is **status-only** — it cannot start or stop the server. The Minecraft server runs 24/7 and is managed through [Crafty Controller](https://craftycontrol.com/).

## Command

| Command | Effect | Who can use it |
|---|---|---|
| `/mc` | Shows an embed with server name, version, online status, player count, and MOTD | **Everyone** |

The `/mc` command:

1. Connects to the Minecraft server via **RCON** on `localhost:<rcon-port>`
2. Runs the `list` command to fetch the current player count
3. Returns a Discord embed containing:
   - Server name: **Homelab MC**
   - Version: **Paper 1.21.11**
   - Online status (green dot = online, red dot = offline)
   - Current player count (e.g. "0/20")
   - Server MOTD

### Security

- The RCON password is stored in `.env` and must remain secure — never commit it to version control or share it in logs.
- Only the RCON protocol is used; the bot has no Crafty API or system-level access.

## How it works

```
Discord → Bot Python (discord.py) → RCON (localhost:<rcon-port>) → Minecraft Server
```

The bot is a lightweight Python script that listens for the `/mc` slash command. On invocation it opens an RCON connection to the local Minecraft server, sends the `list` command, parses the response, and formats the result into a Discord embed.

## Installation

The bot lives at `~/mc-discord-bot/` and is already installed and running.

### Prerequisites

- Python 3.11+ with `discord.py`, `mcrcon` libraries
- Discord bot token (already configured in `.env`)
- RCON enabled on the Minecraft server (loopback only, `<rcon-port>`)

### Activate the bot

```bash
# 1. Copy the systemd service (as sudo)
sudo cp ~/mc-discord-bot/mc-discord-bot.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now mc-discord-bot.service

# 2. Verify
sudo systemctl status mc-discord-bot.service

# 3. Check logs
journalctl -u mc-discord-bot.service -n 50 --no-pager -f
```

### Deactivate

```bash
sudo systemctl stop mc-discord-bot
sudo systemctl disable mc-discord-bot
```

## File structure

```
~/mc-discord-bot/
├── bot.py              # Main bot script
├── .env                # Discord token, RCON password
├── requirements.txt    # Python dependencies
├── venv/               # Python virtual environment
└── mc-discord-bot.service  # Systemd service file
```

## Notes

- The server runs **Paper 1.21.11** and is available 24/7
- RCON listens on loopback only (`<rcon-port>`)
- The bot uses its own Discord bot token (configured in `.env`)
- The bot is connected to the **same Discord server** as the Homelab Control Bot
- Systemd service name: `mc-discord-bot.service`
- Description in systemd: *"Discord MC Bot — Status only (24/7 server)"*
- The original bot had start/stop functionality, but was simplified when the server was changed to 24/7 always-on operation
