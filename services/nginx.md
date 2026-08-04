---
type: service
status: Stopped
host: home-nas
version: 1.31.3
docker_image: nginx:alpine
container_name: NGINX
port: 8181
domain: N/A
tailscale_url: N/A
backup: N/A
criticality: Low
documentation: Complete
last_updated: 2026-08-02
---

## Vaultwarden

| Property  | Value   |
| --------- | ------- |
| Version   | 1.31.3  |
| Status    | Stopped |
| Port      | `8181`  |
| Container | `NGINX` |
| Domain    | `N/A`   |

## Docker Compose

```yaml
services:
  iptv-proxy:
    image: nginx:alpine
    container_name: iptv-proxy
    ports:
      - "8181:80"
    volumes:
      - /srv/mergerfs/WD_Elements_2TB/appdata/iptv-proxy/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    restart: unless-stopped
```

## Dependencies

- [Docker](https://www.docker.com/)
- [Tailscale](https://tailscale.com)
## Related

- [[restore]]