# TopTenarr — Deployment & App-Store Templates

Public install assets for [**TopTenarr**](https://toptenarr.com) — scrapes public streaming
Top 10 lists and syncs them as Plex Collections, pinned to your Plex home.

Netflix is **free forever**. Pro unlocks Disney+, Max, Prime Video, Hulu, Apple TV+, Paramount+
and Peacock, plus optional Radarr/Sonarr auto-request for missing titles.

The app ships as a single Docker container. **Every platform runs the same public image:**
`ghcr.io/freerideguy/toptenarr:latest` (multi-arch: amd64 + arm64).

---

## Install

### Unraid
Search **TopTenarr** in **Community Applications** and click Install. (Template: `templates/toptenarr.xml`.)

### Docker Compose — Linux / Synology / QNAP / TrueNAS / Portainer / Proxmox
```bash
curl -O https://raw.githubusercontent.com/freerideguy/toptenarr-deploy/main/docker-compose.yml
docker compose up -d
```

### docker run — anything else
```bash
docker run -d --name toptenarr \
  -p 7474:7474 \
  -v $(pwd)/config:/app/config \
  --restart unless-stopped \
  ghcr.io/freerideguy/toptenarr:latest
```

Then open `http://<host-ip>:7474` and log in with Plex.

---

## Configuration

| Setting | Where | Notes |
|---|---|---|
| **Web UI port** | `7474` | Change the left side of the port mapping to move it. |
| **Config storage** | `/app/config` | Persist this — holds the SQLite DB + encryption key. |
| **`LICENSE_KEY`** | env var | Optional. Your TopTenarr Pro key. Netflix works free without it. |

---

## Links
- Website: https://toptenarr.com
- Image: https://github.com/freerideguy/toptenarr/pkgs/container/toptenarr
- Support / issues: https://github.com/freerideguy/toptenarr-deploy/issues

## License
These deployment templates are MIT (see `LICENSE`). The TopTenarr application itself is
proprietary software with a free tier.
