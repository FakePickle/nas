---
type: service
status: Running
host: home-nas
version: 5.2.3
docker_image: lscr.io/linuxserver/qbittorrent:latest
container_name: Bittorrent
port: 8080
domain: N/A
tailscale_url: https://home-nas.tailaec674.ts.net:8080
backup: N/A
criticality: Low
documentation: Active
last_updated: 2026-08-02
---
## Bittorrent

| Property  | Value        |
| --------- | ------------ |
| Version   | 5.2.3        |
| Status    | Running      |
| Port      | `3000`       |
| Container | `Bittorrent` |
| Domain    | `N/A`        |

## Docker Compose

```yaml
services:
  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    environment:
      - PUID=1000
      - PGID=100
      - TZ=Asia/Qatar
      - WEBUI_PORT=8080
    volumes:
      - /srv/mergerfs/WD_Elements_2TB/appdata/qbittorrent:/config
      - /srv/mergerfs/WD_Elements_2TB/downloads:/downloads
    ports:
      - "8080:8080"
      - "6881:6881"
      - "6881:6881/udp"
    restart: unless-stopped
```

## Dependencies

- [Docker](https://www.docker.com/)
- [Tailscale](https://tailscale.com)
## Related

- [[2026-08-02]]
- [[restore]]