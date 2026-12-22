# Learning journal

Started November 2026, during my third year of studying cybersecurity at Macquarie University. I realised the importance of practical experience and decided to start building rather than wait until graduation.

| Stage | Work and lessons |
|---|---|
| Linux foundations | Headless Ubuntu, SSH, storage and system administration |
| Wireless troubleshooting | UGREEN AX900, USB mode switching, firmware, DKMS and Netplan |
| Networking | Routing, NAT, DNS, firewall rules and separate lab network |
| Infrastructure | Docker, Tailscale, Pi-hole, Portainer and Uptime Kuma |
| AXIOM (formerly BYTE) | Custom music and monitoring dashboard on a repurposed tablet |
| Personal cloud | Samba, Immich and Actual Budget |
| Security | Greenbone assessment and TCP timestamp configuration remediation |

## Technical case studies

- [UGREEN driver troubleshooting](docs/ugreen-driver.md)
- [Network architecture and security](docs/network-security.md)
- [AXIOM](projects/AXIOM/README.md)
- [Vulnerability management](security/tcp-timestamps.md)

Future entries will include evidence, failed approaches, verification and lessons learned. Exact dates and command histories will be added when recovered.

## December 2026 — operations and resource management

Migrated the home-network uplink from USB Wi-Fi to integrated Ethernet for better expected performance and to enable the garage relocation. Diagnosed a stale IPv4 firewall rule using packet capture, then verified the preferred wired route and a 1 Gbps full-duplex link. This taught me that an active physical link does not establish IPv4 reachability, and that negotiated link speed is not measured throughput. Audited container resource usage, stopped the vulnerability scanner when not needed and measured the resulting memory reduction. Learned to distinguish an apparently successful command from a verified outcome, and to preserve data and rollback options during storage changes. See [the operations case study](docs/december-operations.md).
