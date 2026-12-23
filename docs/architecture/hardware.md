# Hardware

## Ninkear M6 — Main Server

| Component | Details |
|---|---|
| **CPU** | AMD Ryzen 5 6600H |
| **GPU** | AMD Radeon 680M (integrated) |
| **RAM** | ~16 GB |
| **Disk** | ~512 GB |
| **OS** | Ubuntu 24.04 LTS |
| **Network** | Realtek RTL8125 2.5GbE (`eno1`) + Realtek RTL8111 1GbE (`enp3s0`) |
| **Typical uptime** | 7+ days continuous |

The integrated Radeon 680M GPU is used for **hardware acceleration** in Jellyfin via VA-API, avoiding software transcoding that would heavily tax the CPU.

Both Ethernet ports stay cabled to the router as a **dual uplink**: the 2.5 GbE port (`eno1`) is the primary path, the 1 GbE port (`enp3s0`) is a failover, bound to a secondary LAN address so the host keeps answering if one link drops. Addresses are omitted here deliberately — see [Networking](networking.md) for the design.

## Acer Nitro 5 — Main Workstation

| Component | Details |
|---|---|
| **CPU** | AMD Ryzen 9 6900HX |
| **GPU** | NVIDIA RTX 3070 Ti |
| **RAM** | 32 GB |
| **Role** | Gaming, development, daily driver |

Also used for development and connecting to homelab services via WireGuard or LAN.

## Intel Desktop — Backup Server

| Component | Details |
|---|---|
| **CPU** | Intel Core i3-8100 |
| **GPU** | NVIDIA GT 1030, 2 GB VRAM |
| **RAM** | 8 GB DDR4 |
| **Disk** | 256 GB SSD |
| **OS** | Ubuntu Server |
| **Role** | Backup target for the Ninkear mini PC |

This machine was unused hardware repurposed as a backup server. It receives the Ninkear Docker folder with `rsync` over SSH, using an automated nightly cron job that wakes the server with Wake-on-LAN and powers it down after the sync.

See [Nightly Intel Backup](../runbooks/nightly-intel-backup.md) for the operational runbook.
