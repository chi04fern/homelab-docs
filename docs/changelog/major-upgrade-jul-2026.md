---
date: 2026-07-26
categories:
  - site
  - improve
tags:
  - mkdocs
  - redesign
  - content
  - automation
---

# :material-rocket: Major documentation upgrade

Big update to docs.chya43.it! Here's what changed.

## :material-image: Social cards

Every page now auto-generates a preview image when you share the link on Discord, Telegram, or anywhere. Just paste the URL and you see the title + description with the theme background.

## :material-bolt: Instant loading

Navigation is now instant — no full page reloads. Feels like an app.

## :material-breadcrumb: Breadcrumbs

Top navigation bar on every page shows where you are ("Architecture > Networking").

## :material-file-document-multiple-outline: New pages

- :material-minecraft: **Crafty Controller** — Minecraft server management (runbook)
- :material-cloud: **Cloudflare Tunnel** — how the tunnel works for <game-server-host>
- :material-discord: **Discord Bots** — Homelab Control Bot and MC Discord Bot
- :material-bookmark: **Glossary** — acronyms and technical terms explained

## :material-chart-box-outline: Updated mermaid diagrams

Network topology, services by category, and Docker network layout — all updated with new services.

## :material-server: Static build

The site is now served as **static files** via Caddy instead of the MkDocs dev server. Faster, more secure, less memory.

## :material-update: Auto-deploy

A Hermes cronjob checks for git changes every 15 minutes and rebuilds automatically on push.
