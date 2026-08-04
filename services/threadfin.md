---
type: service
status: Stopped
host: home-nas
version: v1.8.2.47
docker_image: mgoerentz/threadfin:latest
container_name: threadfin
port: 34400
domain: N/A
tailscale_url: https://home-nas.tailaec674.ts.net:34400
backup: Daily
criticality: High
documentation: Complete
last_updated: 2026-08-02
---

## Vaultwarden

| Property  | Value       |
| --------- | ----------- |
| Version   | v1.8.2.47   |
| Status    | Stopped     |
| Port      | `34400`     |
| Container | `threadfin` |
| Domain    | `N/A`       |

## Docker Compose

```yaml
services:
  threadfin:
    image: mgoerentz/threadfin:latest
    container_name: threadfin
    restart: unless-stopped
    ports:
      - "34400:34400"
    volumes:
      - /srv/mergerfs/WD_Elements_2TB/appdata/threadfin/conf:/home/threadfin/conf
    environment:
      - PUID=1001
      - PGID=1001
      - TZ=Asia/Qatar
    extra_hosts:
      - "markethelp1.com:172.67.131.128"
```

## Dependencies

- [Docker](https://www.docker.com/)
- [Tailscale](https://tailscale.com)
## Related

- [[restore]]