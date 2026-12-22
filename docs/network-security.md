# Network architecture and security

## Current design

The OptiPlex hosts self-hosted services. Remote administration uses Tailscale and SSH tunnels. The D-Link DIR-X3000Z is operational and internet-capable, with its uplink connected when required. Current isolation is unverified.

## Earlier experiments
I explored using the OptiPlex as a gateway to the D-Link, including static addressing, forwarding, NAT and firewall chains. This is historical experimentation, not the current topology.

## Controls
- No public forwarding reported; independent exposure verification pending
- Key-based SSH configured; enforcing key-only access remains planned
- Selected administrative dashboards restricted to localhost; Immich and AXIOM are exceptions
- Samba restricted to an authenticated user
- Random database credentials and changed Greenbone default credentials
- Sensitive configuration excluded from Git

## Verification and limitations
Network isolation should be tested before deploying vulnerable targets. Review listening sockets, firewall rules, Docker port publishing and VPN access policy. Do not assume UFW alone controls every Docker-published port.

## Next steps
Review Docker and storage allocation, verify DNS and service access, test backups and recovery, then complete SSH hardening and evaluate centralised security logging. No vulnerable targets should be deployed until isolation is verified.

## Observed service bindings — 27 November 2026

| Service | Host binding |
|---|---|
| Pi-hole admin | Loopback:8081 |
| Pi-hole DNS | LAN and Tailscale:53 TCP/UDP |
| Portainer | Loopback:9443 |
| Uptime Kuma | Loopback:3001 |
| Greenbone | Loopback:443 and 9392 |
| Actual Budget | Loopback:5006 |
| Immich | All interfaces:2283 |
| AXIOM | LAN interface:8765 and 8890 |

Listening addresses alone do not establish internet reachability. No firewall changes were made during evidence collection.

## December 2026 verification

- The original USB Wi-Fi uplink was replaced as the preferred route by integrated Ethernet to improve expected network performance and enable relocation to the garage. Ethernet negotiated 1 Gbps full duplex; Wi-Fi is still connected with a higher route metric. End-to-end throughput and automatic failover have not been tested. See the [migration case study](december-operations.md#wi-fi-to-ethernet-migration--13-december).
- Host DNS resolution succeeded through the configured router resolver. Tailscale reported a DNS health warning during the audit; client-side DNS reachability remains to be verified.
- Pi-hole DNS is still bound to the wireless and tailnet addresses; migration to the wired address remains pending. Preserve existing client access during any change.
- Greenbone was stopped and restart policies disabled on existing containers; persistent Compose configuration remains pending.
- Selected admin services remain loopback-bound. Immich and file sharing require a separate firewall and reachability review. Listening sockets alone do not establish public exposure.

The November bindings above are historical evidence, not an exhaustive current inventory. No private addresses, access links or raw logs are needed for public documentation.
