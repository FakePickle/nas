---
type: service
status: Running
host: home-nas
version: 10.11.11
docker_image: jellyfin/jellyfin:latest
container_name: jellyfin
port: 8096
domain: jellyfin.fakepickle.tech
tailscale_url: https://home-nas.tailaec674.ts.net:8096
backup: N/A
criticality: Medium
documentation: Complete
last_updated: 2026-08-02
---
## Jellyfin

| Property  | Value                              |
| --------- | ---------------------------------- |
| Version   | 10.11.11                           |
| Status    | Running                            |
| Port      | `8096`                             |
| Container | `jellyfin`                         |
| Domain    | `https://jellyfin.fakepickle.tech` |

## Docker Compose

```yaml
services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    network_mode: host
    volumes:
      - /var/lib/docker/volumes/jellyfin-config:/config
      - /var/lib/docker/volumes/jellyfin-cache:/cache
      - /srv/mergerfs/WD_Elements_2TB/media:/media
    devices:
      - /dev/vchiq:/dev/vchiq
      - /dev/video10:/dev/video10
      - /dev/video11:/dev/video11
      - /dev/video12:/dev/video12
      - /dev/video13:/dev/video13
      - /dev/video14:/dev/video14
      - /dev/video15:/dev/video15
      - /dev/video16:/dev/video16
      - /dev/video18:/dev/video18
      - /dev/video19:/dev/video19
      - /dev/video20:/dev/video20
      - /dev/video21:/dev/video21
      - /dev/video22:/dev/video22
      - /dev/video23:/dev/video23
      - /dev/video31:/dev/video31
      - /dev/media0:/dev/media0
      - /dev/media1:/dev/media1
      - /dev/media2:/dev/media2
      - /dev/media3:/dev/media3
    group_add:
      - "video"
    restart: unless-stopped
```

## Dependencies

- [Docker](https://www.docker.com/)
- [Cloudflare](https://dash.cloudflare.com)
- [Tailscale](https://tailscale.com)
## Related

- [[2026-08-02]]
- [[restore]]