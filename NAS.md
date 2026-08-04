---
type: server
name: Home NAS
hostname: home-nas
status: Production
device: Raspberry Pi 4 Model B Rev 1.5
operating_system: Raspberry Pi OS Lite (64-bit)
management: OpenMediaVault
kernel: Linux 6.18.34+rpt-rpi-v8
processor: BCM2711
memory: 4 GiB
primary_user: pickle-vault
documentation: Active
last_updated: 2026-08-04
---

# Home NAS

OpenMediaVault installation running on Raspberry Pi OS Lite (64-bit).

---

## Purpose

- Learning Linux and system administration
- Docker container hosting
- Personal cloud storage
- Media server
- Network-wide DNS
- Password manager
- Download server
- VPN access

---

## Hardware

| Property | Value |
|----------|-------|
| Hostname | `home-nas` |
| Device | Raspberry Pi 4 |
| Processor | Raspberry Pi 4 Model B Rev 1.5 |
| Memory | 4 GiB |
| Operating System | Raspberry Pi OS Lite (64-bit) |
| Management Platform | OpenMediaVault |
| Kernel | Linux 6.18.34+rpt-rpi-v8 |

---

## Storage

| Disk           | Device                 | Model                | Capacity   |
| -------------- | ---------------------- | -------------------- | ---------- |
| Disk 1         | `/dev/sda`             | WDC WD10SPZX-80Z10T2 | 931.51 GiB |
| Disk 2         | `/dev/sdb`             | WDC WD10SDRW-11A0XS0 | 931.48 GiB |
| Merged Storage | `/dev/WD_Elements_2TB` | N/A                  | 1.78 TiB   |

---

## Users

| User | Purpose |
|------|---------|
| `pickle-vault` | Primary administrator |
| `media` | Media service account |

---

## Network Services

### Samba

| Share | Status | Description |
|--------|--------|-------------|
| `file-manager` | Enabled | Shared directory mounted on personal devices |

### SSH

| Property | Value |
|----------|-------|
| Port | `22` |
| Root Login | Enabled |
| Password Authentication | Enabled |
| Public Key Authentication | Enabled |
| Credentials | Stored in [[vaultwarden]] |

---

## Docker Services

| Service      | Status  | Port    | Documentation   |
| ------------ | ------- | ------- | --------------- |
| Vaultwarden  | Running | `8082`  | [[vaultwarden]] |
| Nextcloud    | Running | `8081`  | [[nextcloud]]   |
| Jellyfin     | Running | `8096`  | [[jellyfin]]    |
| qBittorrent  | Running | `8080`  | [[bittorrent]]  |
| AdGuard Home | Running | `3000`  | [[adguard]]     |
| Threadfin    | Stopped | `34400` | [[threadfin]]   |
| Nginx        | Stopped | `8181`  | [[nginx]]       |
| Radarr      | Running | `7878`  | [[radarr]]     |
| Sonarr      | Running | `8989`  | [[sonarr]]     |
| Prowlarr    | Running | `9696`  | [[prowlarr]]   |
| Seerr       | Running | `5055`  | [[seerr]]      |

---

## Documentation

### Services

- [[vaultwarden]]
- [[nextcloud]]
- [[jellyfin]]
- [[bittorrent]]
- [[adguard]]
- [[threadfin]]
- [[nginx]]
- [[radarr]]
- [[sonarr]]
- [[prowlarr]]
- [[seerr]]


### Operations

- [[Restore]]
- [[Troubleshooting]]
- [[Change Logs]]

---

## Notes

This server hosts all production services for the homelab. Each service has its own documentation containing deployment details, configuration, update history, backup policy, troubleshooting notes, and dependencies.
