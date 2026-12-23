---
tags:
  - incident
  - jellyseerr
  - jellyfin
  - docker
  - networking
---

# Incident: Jellyseerr Could Not Reach Jellyfin

## Summary

Jellyseerr could not connect to Jellyfin because the address or Docker network path used from inside the Jellyseerr container was not reachable.

## Impact

Media requests could not properly connect to the Jellyfin server, preventing Jellyseerr from syncing users/libraries or validating the media server connection.

## Symptoms

Possible symptoms in Jellyseerr:

- Jellyfin connection test failed.
- API connection error.
- Timeout or connection refused.

Useful checks:

```bash
docker logs --tail=100 jellyseerr
docker logs --tail=100 jellyfin
docker network ls
```

## Root Cause

In Docker, `localhost` from inside Jellyseerr means the Jellyseerr container itself, not Jellyfin. Jellyseerr must reach Jellyfin using a Docker-reachable hostname or URL.

Correct patterns include:

```text
http://jellyfin:8096
```

or a Caddy/internal URL if DNS/networking supports it.

## Diagnosis

Enter the Jellyseerr container and test connectivity:

```bash
docker exec -it jellyseerr sh
wget -qO- http://jellyfin:8096
```

Check whether both containers share a Docker network:

```bash
docker inspect jellyseerr --format '{{json .NetworkSettings.Networks}}'
docker inspect jellyfin --format '{{json .NetworkSettings.Networks}}'
```

## Resolution

Use a Docker-reachable Jellyfin URL in Jellyseerr settings:

```text
http://jellyfin:8096
```

If the containers are on different Docker networks, attach them to a shared network or route through Caddy intentionally.

Example network fix:

```bash
docker network connect <shared_network> jellyseerr
docker network connect <shared_network> jellyfin
```

For a permanent fix, update the relevant Docker Compose files so both services are attached to the correct network.

## Verification

```bash
docker exec jellyseerr wget -qO- http://jellyfin:8096 | head
```

Then test the Jellyfin connection inside Jellyseerr's web UI.

## Prevention

- Document container hostnames and Docker networks.
- Avoid `localhost` for cross-container communication.
- Prefer stable Compose network definitions over manual `docker network connect` commands.

## Lessons Learned

Docker networking has its own namespace. A service may be reachable from the host browser but unreachable from another container unless network membership and hostname are correct.
