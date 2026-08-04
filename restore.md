### Prerequisites

Before beginning, ensure the following:

- Physical access to the Raspberry Pi 4.
- Raspberry Pi power supply.
- Ethernet connection.
- MicroSD card.
- Keyboard and monitor (optional, SSH is preferred).
- External hard drives containing the data.
- Backup of all Docker Compose files.
- Backup of application data.

---

## System Information

| Property | Value |
|----------|-------|
| Hostname | `home-nas` |
| Username | `pickle-vault` |
| Platform | Raspberry Pi 4 |
| Operating System | Raspberry Pi OS Lite (64-bit) |
| Management Software | OpenMediaVault |

---

# Phase 1 - Install Raspberry Pi OS

1. Download the latest **Raspberry Pi Imager**.
2. Insert the Raspberry Pi SD card into your computer.
3. Format the SD card using Rufus (or another partition manager) to remove any existing partitions.
4. Open Raspberry Pi Imager.
5. Select:
   - Device: **Raspberry Pi 4**
   - Operating System: **Raspberry Pi OS Lite (64-bit)**
6. Configure the OS Customisation settings:
   - Hostname: `home-nas`
   - Username: `pickle-vault`
   - Password: *(choose the configured password)*
   - Enable SSH
   - Configure Wi-Fi only if Ethernet is unavailable.
7. Flash the SD card.
8. Insert the SD card into the Raspberry Pi.
9. Connect Ethernet.
10. Boot the Raspberry Pi.

---

# Phase 2 - Install OpenMediaVault

SSH into the Raspberry Pi.

Install OpenMediaVault using the official installation script.

After installation:

- Verify OMV is accessible from the web interface.
- Configure administrator credentials.

---

# Phase 3 - Install OMV Plugins

Install the following plugins:

- `openmediavault-compose`
- `openmediavault-mergerfs`

These provide:

| Plugin | Purpose |
|---------|----------|
| Compose | Docker management |
| MergerFS | Virtual storage pool |

---

# Phase 4 - Configure Storage

Connect both hard drives.

Verify:

```bash
lsblk
```

Confirm both drives exist.

```
/dev/sda
/dev/sdb
```

Create a MergerFS pool combining both disks.

This virtual drive will be used by every Docker container.

---

# Phase 5 - Restore Docker

Open the `Services` documentation.

Each service contains:

- Docker Compose configuration
- Data directory
- Environment variables
- Port mappings

Deploy services one by one.

Recommended order:

1. [[vaultwarden]]
2. [[adguard]]
3. [[nextcloud]]
4. [[jellyfin]]
5. [[bittorrent]]
6. [[threadfin]]
7. [[nginx]]

---

# Phase 6 - Restore Data

Restore each application's data directory from backup.

Examples:

| Service | Restore Location |
|----------|------------------|
| Vaultwarden | `/srv/.../vaultwarden` |
| Nextcloud | `/srv/.../nextcloud` |
| Jellyfin | Media directory |
| qBittorrent | Download directory |

---

# Phase 7 - Verification

Verify the following:

- SSH access
- Samba shares
- Docker containers
- Tailscale
- Cloudflare Tunnel
- Reverse proxy
- DNS resolution

Then verify each application individually.

| Service | Check |
|----------|-------|
| Vaultwarden | Login successful |
| Nextcloud | Files accessible |
| Jellyfin | Media library loads |
| qBittorrent | Downloads working |
| AdGuard | DNS queries resolving |

---

# Post Restore Checklist

- Update documentation if anything changed.
- Verify scheduled backups.
- Record the restore in [[Change Logs]].