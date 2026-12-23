---
tags:
  - docker
  - networking
---

# Docker Networks

Docker networks define which containers can talk to each other by container name.

## Key Rule

Inside Docker, `localhost` means **the same container**, not the host and not another container.

Correct example from Caddy:

```caddyfile
media.<domain> {
    reverse_proxy jellyfin:8096
}
```

Incorrect pattern:

```caddyfile
media.<domain> {
    reverse_proxy localhost:8096
}
```

## Useful Commands

```bash
# List networks
docker network ls

# Inspect one network
docker network inspect <network_name>

# Show containers and published ports
docker ps --format "table {{.Names}}\t{{.Networks}}\t{{.Ports}}"
```

## Troubleshooting Container Connectivity

```bash
# Enter a container shell
docker exec -it caddy sh

# Test DNS resolution inside container
getent hosts jellyfin

# Test HTTP reachability
wget -qO- http://jellyfin:8096
```

## Common Problem

If Jellyseerr cannot reach Jellyfin, both containers must share a Docker network or Jellyseerr must use an address reachable from its own container namespace.
