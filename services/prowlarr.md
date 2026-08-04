---
type: service
status: Running
host: home-nas
version: latest
docker_image: lscr.io/linuxserver/prowlarr:latest
container_name: prowlarr
port: 9696
domain: N/A
tailscale_url: https://home-nas.tailaec674.ts.net:9696
backup: N/A
criticality: Medium
documentation: Complete
last_updated: 2026-08-04
---
## Prowlarr

| Property  | Value      |
| --------- | ---------- |
| Version   | latest     |
| Status    | Running    |
| Port      | `9696`     |
| Container | `prowlarr` |
| Domain    | `N/A`      |

## Docker Compose

```yaml
services:
  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr

    environment:
      - PUID=1000
      - PGID=100
      - TZ=Asia/Qatar

    ports:
      - "9696:9696"

    volumes:
      - /srv/mergerfs/WD_Elements_2TB/appdata/prowlarr:/config

    restart: unless-stopped

    networks:
      - media

networks:
  media:
    external: true
```

## Dependencies

- [Docker](https://www.docker.com/)
- [Tailscale](https://tailscale.com)

## Related

- [[2026-08-04]]
- [[jellyfin]]
- [[restore]]
