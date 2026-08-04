---
type: service
status: Running
host: home-nas
version: latest
docker_image: ghcr.io/seerr-team/seerr:latest
container_name: seerr
port: 5055
domain: N/A
tailscale_url: https://home-nas.tailaec674.ts.net:5055
backup: N/A
criticality: Medium
documentation: Complete
last_updated: 2026-08-04
---
## Seerr

| Property  | Value    |
| --------- | -------- |
| Version   | latest   |
| Status    | Running  |
| Port      | `5055`   |
| Container | `seerr`  |
| Domain    | `N/A`    |

## Docker Compose

```yaml
services:
  seerr:
    image: ghcr.io/seerr-team/seerr:latest
    container_name: seerr
    init: true

    environment:
      - TZ=Asia/Qatar
      - LOG_LEVEL=info
      - PORT=5055
      - PUID=1000
      - PGID=100

    ports:
      - "5055:5055"

    volumes:
      - /srv/mergerfs/WD_Elements_2TB/appdata/seerr:/app/config

    healthcheck:
      test: wget --no-verbose --tries=1 --spider http://localhost:5055/api/v1/settings/public || exit 1
      start_period: 20s
      timeout: 3s
      interval: 15s
      retries: 3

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
