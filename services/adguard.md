---
type: service
status: Running
host: home-nas
version: v0.107.77
docker_image: adguard/adguardhome
container_name: adguard
port: 3000
domain: adguard.fakepickle.tech
tailscale_url: https://home-nas.tailaec674.ts.net:3000
backup: Weekly
criticality: High
documentation: Complete
last_updated: 2026-08-02
---
## Adguard

| Property  | Value                     |
| --------- | ------------------------- |
| Version   | 0.107.78                  |
| Status    | Running                   |
| Port      | `3000`                    |
| Container | `adguard-home`            |
| Domain    | `adguard.fakepickle.tech` |

## Docker Compose

```yaml
services:
  adguard:
    image: adguard/adguardhome
    container_name: adguard
    restart: unless-stopped
    network_mode: host
    command: --web-addr 0.0.0.0:3000
    volumes:
      - /srv/mergerfs/WD_Elements_2TB/adguard/work:/opt/adguardhome/work
      - /srv/mergerfs/WD_Elements_2TB/adguard/conf:/opt/adguardhome/conf
```

## Dependencies

- [Docker](https://www.docker.com/)
- [Cloudflare](https://dash.cloudflare.com)
- [Tailscale](https://tailscale.com)

## Related

- [[2026-08-02]]
- [[2026-08-04]]
- [[restore]]