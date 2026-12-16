---
type: hermes-memory
created: 2026-12-10
updated: 2026-12-15
tags: [hermes-memory, homelab, dns, pi-hole]
---
# Pi-Hole Network IPs

Rico runs three Pi-hole instances.

## Actual Pi-holes (verified 2026-12-15)

- **Sentinel**: `172.16.1.9` (home network, working)
- **Keystone**: `172.16.1.24` (home network, working)
- **Conduit**: `143.198.2.228` (DigitalOcean VPS). Its firewall only allows DNS from listed home IPs, so it stops answering when Verizon changes the home IP.

## Correction

The first version of this note listed 192.168.1.150 / 172.168.1.24 / 192.168.1.152 and VIP 192.168.1.200. Those were example IPs from the YouTube video, not Rico's network.

**Sources:** [[01_Projects/Maker/HomeLab-DNS-Project-Pi-Hole.md]], corrected by Claude on 2026-12-15 after live DNS tests.
