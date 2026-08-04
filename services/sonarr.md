---
type: service
status: Running
host: home-nas
version: latest
docker_image: lscr.io/linuxserver/sonarr:latest
container_name: sonarr
port: 8989
domain: N/A
tailscale_url: https://home-nas.tailaec674.ts.net:8989
backup: N/A
criticality: Medium
documentation: Complete
last_updated: 2026-08-04
---
## Sonarr

| Property  | Value    |
| --------- | -------- |
| Version   | latest   |
| Status    | Running  |
| Port      | `8989`   |
| Container | `sonarr` |
| Domain    | `N/A`    |

## Docker Compose

```yaml
services:
  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr

    environment:
      - PUID=1000
      - PGID=100
      - TZ=Asia/Qatar

    volumes:
      - /srv/mergerfs/WD_Elements_2TB/appdata/sonarr:/config
      - /srv/mergerfs/WD_Elements_2TB/media:/media
      - /srv/mergerfs/WD_Elements_2TB/downloads:/downloads

    ports:
      - 8989:8989

    restart: unless-stopped
```


## Dependencies

- [Docker](https://www.docker.com/)
- [Tailscale](https://tailscale.com)

## Related

- [[2026-08-04]]
- [[jellyfin]]
- [[restore]]
