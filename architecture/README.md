# Architecture

See the existing [network security notes](../docs/network-security.md). The current physical and logical topology requires verification before publishing a definitive diagram.

Planned evidence: manual Homelable diagram, network boundaries, authorised lab scope, service dependencies, remote access paths and future rack layout. Verify isolation before deploying vulnerable targets. Do not publish private addresses or credentials unnecessarily.

## Observed infrastructure — 27 November 2026

```mermaid
flowchart LR
  Client[Mac / phone] --> VPN[Tailscale]
  VPN --> Host[Ubuntu OptiPlex]
  Host --> SSH[SSH tunnels]
  SSH --> Admin[Loopback admin dashboards]
  Host --> Docker[Docker services]
  Docker --> Immich[Immich - all interfaces]
  Host --> AXIOM[AXIOM - LAN binding]
  Host --> Disk[External storage - 1.8 TiB]
  DLink[D-Link lab - optional internet uplink]
```

This is a logical service-access sketch, not a verified physical network map. The D-Link has internet connectivity when required; its uplink path and isolation are not yet verified.

## Capacity snapshot

- RAM: 7.1 GiB visible, 2.8 GiB used, 4.3 GiB available.
- Swap: 793 MiB used of 4 GiB.
- Root filesystem: 232 GiB, 34% used.
- External storage: 1.8 TiB mounted, 185 MiB used.

[Service evidence](../assets/README.md).

## Observed infrastructure — 14 December 2026

The original uplink used a USB Wi-Fi 6 adapter. The migration to the integrated Ethernet interface enabled server relocation to the garage and was chosen for better expected network performance. Wi-Fi remains connected as a secondary route, not a verified failover mechanism. See the [migration case study](../docs/december-operations.md#wi-fi-to-ethernet-migration--13-december).

```mermaid
flowchart LR
  Router[Home router] -->|Gigabit Ethernet primary| Host[Ubuntu OptiPlex]
  Router -.->|Secondary Wi-Fi| Host
  Client[Remote clients] --> VPN[Tailscale]
  VPN --> Host
  Host --> Admin[Selected loopback admin services]
  Host --> Docker[Selected Docker services]
  Docker --> Scanner[Greenbone - on demand]
  Host --> SSD[(NVMe system and active data)]
  Host --> HDD[(External bulk storage)]
```

The preferred IPv4 route and 1 Gbps full-duplex link negotiation were observed (not a measured throughput benchmark); failover, firewall reachability and the separate lab router's isolation are not verified. This diagram intentionally covers selected infrastructure services, not a complete inventory.

| Metric | Observed snapshot |
|---|---|
| Ethernet | 1 Gbps, full duplex |
| RAM | 7.1 GiB visible; 2.8 GiB used, 4.3 GiB available after stopping Greenbone |
| Swap | 28 KiB used of 4 GiB |
| Root filesystem | 231 GiB; approximately 38% used |
| External storage | 1.79 TiB; approximately 1% used |

Storage strategy: keep latency-sensitive workloads on NVMe by default, place suitable bulk data on the external drive, and maintain independent backups. Migration and restore verification are pending.
