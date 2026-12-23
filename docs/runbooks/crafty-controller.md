---
tags:
  - crafty
  - minecraft
  - runbooks
---

# :material-minecraft: Runbook: Crafty Controller — Minecraft Server Management (CrazyComeback)

Crafty Controller is the web UI that manages the **CrazyComeback** Minecraft server
(Paper 1.21.11). From here you can start, stop, monitor logs, create backups,
and update the server without touching the terminal.

!!! info "Quick Access"
    - **Minecraft Server**: `<game-server-host>:<game-port>`
    - **Crafty Web UI**: [<game-server-host>](https://<game-server-host>)
    - **Discord Bot** (status only): `/mc`

---

## 1. Access the Web UI

1. Go to **[<game-server-host>](https://<game-server-host>)** — access is via Cloudflare Tunnel,
   no ports exposed directly.
2. Enter the Crafty admin credentials (stored in the personal vault).
3. The dashboard shows the list of managed servers. **CrazyComeback** is the
   Paper 1.21.11 Minecraft server.

!!! tip
    If Cloudflare Tunnel is down (rare), you can access Crafty directly via
    `http://<LAN-IP>:<crafty-port>` from the local network. The port is the
    one mapped in the Crafty Docker Compose file.

---

## 2. Start / Stop / Restart the Server

From the Crafty dashboard:

| Action | How to |
|--------|--------|
| **Start** | Click **Start** on the server card. The server takes ~30–60 seconds to load the world. |
| **Stop** | Click **Stop**. Crafty sends `save-all` + `stop` via RCON — the world is saved properly. |
| **Restart** | Click **Restart**. Equivalent to Stop → Start. |
| **Kill** (force stop) | Click **Kill** only if the server is hung and does not respond to Stop. The world may **not** be saved. |

!!! warning "Proper Shutdown"
    Always use **Stop** (not Kill) to shut down the server. **Kill** is equivalent to
    `kill -9`: the world is **not saved** and you may lose progress or corrupt the
    chunk being written.

!!! note "Server always-on"
    CrazyComeback is configured **24/7**. If you stop it manually, it stays off
    until someone starts it from Crafty or Discord (`/mc start`).

---

## 3. Check the Logs

1. From the server's page, click **Logs** in the sidebar.
2. You can choose between:
   - **Live Log**: real-time streaming — useful for debugging during startup.
   - **Server Log**: the `logs/latest.log` file — full session history.
3. Use the search bar at the top to filter by keyword (e.g. `ERROR`, `WARN`,
   `joined the game`).

### Quick terminal commands (alternative)

If you prefer the terminal:

```bash
# Real-time log
docker logs -f crafty

# Last 50 lines of the Minecraft log inside Crafty
docker exec crafty cat /crafty/servers/CrazyComeback/logs/latest.log | tail -50
```

!!! tip
    **Live Log** is useful for watching the server start step by step. **Server Log**
    is better for searching past errors.

---

## 4. Backing Up the World

Crafty offers two ways to save the world: **Backup** and **Snapshot**.

### Backup

Full world backup, compressed into `.tar.gz` and saved to disk.

1. From the server page, go to **Backups**.
2. Click **Create Backup**.
3. Choose a descriptive name (e.g. `crazycomeback-2026-07-26`).
4. Wait for completion — Crafty briefly stops the server to ensure data consistency.
5. Backups are stored in `/crafty/backups/` inside the Crafty container.

### Snapshot

Instantaneous world snapshot **without stopping the server**.

1. From the server page, go to **Snapshots**.
2. Click **Create Snapshot**.
3. The snapshot is created on the fly — useful before updates or configuration changes.

!!! warning "Difference between Backup and Snapshot"
    - **Backup**: briefly stops the server, guarantees data consistency.
      Use it for scheduled backups or before major changes.
    - **Snapshot**: does not stop the server, is faster but **less reliable**
      (it may capture partial data mid-write). Use it for quick checkpoints
      before small changes.

### Manual backup from terminal

```bash
# Copy the world directory out of the Crafty container
docker cp crafty:/crafty/servers/CrazyComeback/world ~/backups/minecraft/crazycomeback-$(date +%F)
```

!!! tip
    Crafty already has automatic scheduled backups configured.
    Manual backups are only needed before Paper or plugin updates.

---

## 5. Updating Paper

The server runs **Paper 1.21.11**. To update Paper to the latest stable build:

1. From the server page in Crafty, go to **Update / Changes**.
2. Click **Check for Updates** — Crafty checks the latest available build
   for the configured Minecraft version.
3. If available, click **Update Server**.
4. Crafty downloads the new jar and restarts the server.

### Manual update (alternative)

1. Stop the server from Crafty (**Stop**).
2. Replace the jar manually:

```bash
# Inside the Crafty container
docker exec crafty bash
cd /crafty/servers/CrazyComeback
mv server.jar server.jar.bak
wget -O server.jar https://api.papermc.io/v2/projects/paper/versions/1.21.1/builds/<latest-build>/downloads/paper-1.21.1-<latest-build>.jar
exit
```

3. Restart the server from Crafty (**Start**).
4. Verify the new version from the log or with `/version` in-game.

!!! warning "Plugin Compatibility"
    Before updating Paper, verify that all plugins are compatible with the new
    build. Crafty does not perform compatibility checks.
    Always do a full **Backup** before updating.

### Check current version

```bash
# In-game or via RCON
/version

# From the startup log
docker logs crafty 2>&1 | grep -i "version"
```

---

## 6. Troubleshooting

### The server won't start

1. Check the **Logs** in Crafty for error messages.
2. Verify that the heap memory does not exceed what is available (`-Xms` / `-Xmx`
   in Crafty's settings → **Server Settings** → **Java Parameters**).
3. Check that the game port is not already in use:

```bash
ss -tlnp | grep <game-port>
```

4. Restart Crafty itself:

```bash
docker restart crafty
```

### Server Security & Access Controls

!!! warning "Hardening checklist"
    - Keep the **whitelist** enabled and run anti-grief logging (e.g., CoreProtect).
    - Do not expose the Crafty admin port directly on the router — access the Web UI exclusively via **Cloudflare Tunnel** (`<game-server-host>`).
    - Keep RCON bound strictly to `127.0.0.1` and never forward it externally.

### The server is slow (lag / low TPS)

1. Open the **Server Statistics** tab in Crafty to see CPU/RAM usage.
2. Check TPS in-game: `/tps` (Paper command).
3. If RAM is at its limit, increase `-Xmx` in Crafty's **Server Settings**.
4. Check for chunk overloads or redstone machines causing lag.

### Crafty Web UI is not responding

1. Verify that the Crafty container is running:

```bash
docker ps | grep crafty
```

2. Check Crafty's logs:

```bash
docker logs crafty --tail 50
```

3. If Cloudflare Tunnel is the issue, access via local IP:

```bash
# Find the Crafty container IP
docker inspect crafty | grep IPAddress
```

---

## References

- :material-minecraft: **Server**: `<game-server-host>:<game-port>`
- :material-web: **Crafty UI**: [<game-server-host>](https://<game-server-host>)
- :material-discord: **Discord Bot**: `/mc status` on the Discord server
- :material-book: **Discord Bot Runbook**: [MC Discord Bot](mc-discord-bot.md)
- :material-file-document: **Crafty Documentation**: [craftycontrol.com](https://craftycontrol.com)
- :material-paper: **PaperMC**: [papermc.io](https://papermc.io)
