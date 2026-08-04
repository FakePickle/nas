---
type: service
status: Running
host: home-nas
version: latest
docker_image: lscr.io/linuxserver/radarr:latest
container_name: radarr
port: 7878
domain: N/A
tailscale_url: https://home-nas.tailaec674.ts.net:7878
backup: N/A
criticality: Medium
documentation: Complete
last_updated: 2026-08-04
---
## Radarr

| Property  | Value    |
| --------- | -------- |
| Version   | latest   |
| Status    | Running  |
| Port      | `7878`   |
| Container | `radarr` |
| Domain    | `N/A`    |

## Docker Compose

```yaml
services:
  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr

    environment:
      - PUID=1000
      - PGID=100
      - TZ=Asia/Qatar

    volumes:
      - /srv/mergerfs/WD_Elements_2TB/appdata/radarr:/config
      - /srv/mergerfs/WD_Elements_2TB/media:/media
      - /srv/mergerfs/WD_Elements_2TB/downloads:/downloads

    ports:
      - 7878:7878

    restart: unless-stopped

```

## Dependencies

- [Docker](https://www.docker.com/)
- [Tailscale](https://tailscale.com)

## Related

- [[2026-08-04]]
- [[jellyfin]]
- [[restore]]
