---
type: service
status: Running
host: home-nas
version: 34.0.0
docker_image: nextcloud:latest
container_name: nextcloud
port: 8081
domain: nextcloud.fakepickle.tech
tailscale_url: https://home-nas.tailaec674.ts.net:8081
backup: Weekly
criticality: Medium-High
documentation: Complete
last_updated: 2026-08-02
---
## Nextcloud

| Property  | Value                               |
| --------- | ----------------------------------- |
| Version   | 34.0.0                              |
| Status    | Running                             |
| Port      | `8081`                              |
| Container | `nextcloud`                         |
| Domain    | `https://nextcloud.fakepickle.tech` |

## Docker Compose

```yaml
services:
  nextcloud:
    image: nextcloud:latest
    container_name: nextcloud
    ports:
      - 8081:80
    volumes:
      - /srv/mergerfs/WD_Elements_2TB/nextcloud:/var/www/html
    environment:
      - POSTGRES_HOST=db
      - POSTGRES_DB=nextcloud
      - POSTGRES_USER=nextcloud
      - POSTGRES_PASSWORD=Hetuharsh
      - REDIS_HOST=redis
    depends_on:
      - db
      - redis
    restart: unless-stopped

  db:
    image: postgres:15
    container_name: nextcloud_db
    volumes:
      - /srv/dev-disk-by-uuid-5e9e4d23-b840-4118-8a23-41044634dc1d/nextcloud_db:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=nextcloud
      - POSTGRES_USER=nextcloud
      - POSTGRES_PASSWORD=Hetuharsh
    restart: unless-stopped

  redis:
    image: redis:alpine
    container_name: nextcloud_redis
    restart: unless-stopped
```

## Dependencies

- [Docker](https://www.docker.com/)
- [Cloudflare](https://dash.cloudflare.com)
- [Tailscale](https://tailscale.com)
## Related

- [[2026-08-02]]
- [[restore]]