---
type: hermes-memory
created: 2026-12-10
updated: 2026-12-10
tags: [hermes-memory, homelab, dns, pi-hole]
---
# Pi-Hole Network IPs

Three Pi-hole instances configured in the DNS project.

## Static IPs

- **Pi-hole 1**: `192.168.1.150`
- **Pi-hole 2**: `172.168.1.24`
- **Pi-hole 3**: `192.168.1.152`

## Virtual IP (VIP)

- **Keepalived VIP**: `192.168.1.200` (failover between Pi-hole 2 and 3)

**Source:** Rico asked Hermes to save these from [[01_Projects/Maker/DNS-Pi-Hole.md]] on 2026-12-10. Note: 172.168.1.24 is copied as written in that note (possible typo for a 192.168.1.x address).
