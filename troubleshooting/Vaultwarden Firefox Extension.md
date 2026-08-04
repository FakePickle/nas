---
type: troubleshooting
service: Vaultwarden
status: Resolved
severity: Medium
date: 2026-08-01
---
# Vaultwarden - Firefox Extension Loading Forever

## Summary

The Firefox extension and Bitwarden desktop application authenticated successfully but remained stuck on the loading screen.

---

## Symptoms

- Firefox extension continuously displayed loading placeholders.
- Desktop application never displayed vault items.
- Web Vault worked correctly.
- Mobile application worked correctly.

---

## Investigation

Verified the following:

- API endpoint (`/api/config`)
- Sync endpoint (`/api/sync`)
- Reverse proxy
- Cloudflare configuration
- Docker container status

All endpoints returned successful responses.

---

## Root Cause

Vaultwarden 1.36.0 was incompatible with Bitwarden Firefox Extension 2026.7.0.

---

## Resolution

Updated Vaultwarden

```
1.36.0 → 1.37.1
```

Recreated the Docker container.

---

## Verification

- Firefox extension working
- Desktop application working
- Mobile application working
- Web Vault working

---

## References

- Vaultwarden Release Notes
- GitHub Issue
