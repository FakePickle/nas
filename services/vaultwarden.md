---
type: service
status: Running
host: home-nas
version: 1.37.1
docker_image: vaultwarden/server:latest
container_name: vaultwarden
port: 8082
domain: vault.fakepickle.tech
tailscale_url: https://home-nas.tailaec674.ts.net:8082
backup: Daily
criticality: High
documentation: Complete
last_updated: 2026-08-02
---

## Vaultwarden

| Property  | Value                           |
| --------- | ------------------------------- |
| Version   | 1.37.1                          |
| Status    | Running                         |
| Port      | `8082`                          |
| Container | `vaultwarden`                   |
| Domain    | `https://vault.fakepickle.tech` |

## Docker Compose

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: unless-stopped
    ports:
      - "8082:80"
    volumes:
      - /srv/mergerfs/WD_Elements_2TB/vaultwarden:/data
    environment:
      - DOMAIN=https://vault.fakepickle.tech
      - SIGNUPS_ALLOWED=true
```

## Dependencies

- [Docker](https://www.docker.com/)
- [Cloudflare](https://dash.cloudflare.com)
- [Tailscale](https://tailscale.com)
## Related

- [[2026-08-01]]
- [[2026-08-02]]
- [[Vaultwarden Firefox Extension]]
- [[restore]]