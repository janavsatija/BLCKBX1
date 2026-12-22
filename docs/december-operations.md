# December 2026 — infrastructure operations

## Objective

Improve reliability and resource headroom on an 8 GB headless Ubuntu homelab without deleting working services or changing remote-access configuration unnecessarily.

## Evidence and outcomes

| Check | Result |
|---|---|
| Ethernet negotiation | 1 Gbps, full duplex |
| IPv4 default route | Wired interface preferred; wireless secondary |
| Greenbone running containers after targeted stop | 0 |
| Used RAM before / after | 3.8 / 2.8 GiB |
| Available RAM after | 4.3 GiB |
| Host DNS lookup | Successful during test |
| Root filesystem | Approximately 38% used |

Point-in-time measurements taken on the host.

## Wi-Fi to Ethernet migration — 13 December

### Motivation and design

The original home-network uplink used a UGREEN AX900 USB Wi-Fi 6 adapter. I moved the server to its integrated Gigabit Ethernet interface for better expected network performance and to make it practical to relocate the headless OptiPlex to the garage. The change reduced dependence on wireless for everyday connectivity while retaining the adapter as a lower-priority connection.

| Aspect | Before | After |
|---|---|---|
| Preferred home-network uplink | USB Wi-Fi 6 | Integrated Gigabit Ethernet |
| Server placement | Dependent on the original wireless setup | Relocated to the garage |
| IPv4 routing | Wireless preferred | Wired preferred; wireless secondary |
| Link evidence | No comparable benchmark recorded here | 1 Gbps, full duplex negotiated |
| Resilience | Wireless-dependent | Secondary Wi-Fi connected; failover untested |

The negotiated wired link rate is not measured throughput or internet speed. Improved throughput and more consistent latency are design goals, not quantified results; a controlled before/after comparison is still needed.

### Troubleshooting the relocation

After moving the server, the Ethernet link came up but IPv4 traffic did not work. A packet capture showed replies reaching the interface, reducing the likelihood of a cable or upstream connectivity fault. IPv6 worked, further narrowing the diagnosis to IPv4 processing. The cause was a firewall rule left over from an earlier lab-gateway experiment that dropped IPv4 input on the wired port and was loaded at boot by a systemd unit. After resolving the stale rule, the preferred wired route and full-duplex Gigabit negotiation were verified.

The key lesson was that link negotiation does not prove end-to-end connectivity: interface state, routing, packet flow and host firewall processing each need verification.

### Service recovery

Two further faults surfaced during recovery:

- Pi-hole failed at boot because Docker bound DNS to the Tailscale address before Tailscale had connected. `net.ipv4.ip_nonlocal_bind=1` removed the race, and a watchdog now recreates Pi-hole if it stops answering queries.
- The host resolved its own DNS through Pi-hole, so a Pi-hole fault blocked package updates. The host now uses the router resolver; clients keep Pi-hole filtering.

## On-demand vulnerability management

The first stop attempt returned without stopping the running containers. A targeted stop using the Docker Compose project label succeeded, and a count of running containers verified the outcome. Restart policies were disabled on existing containers. No volumes were removed.

The scanner is intended to run only for authorised assessments. Before the next assessment, review Compose dependencies, feed freshness, scanner health and the authorised scope. Persist the on-demand restart policy in Compose and test it before considering the lifecycle complete.

## Storage and rollback

Inventory revealed substantial service data on the system drive and spare capacity on external storage. The first migration verification rejected directory modification-time differences and rolled back. This is a useful failure: a migration must distinguish file content from directory metadata and must not activate an unverified destination.

Planned approach: classify workloads, keep active latency-sensitive data on NVMe where appropriate, move suitable bulk data only after backups and mount checks, and validate content and service recovery before removing any original copy. External storage is not an independent backup by itself.

## Next steps

- Review unused Docker resources individually; preserve required initialization jobs and rollback images.
- Review storage placement and validate mount dependencies before migration.
- Deploy Homepage with restricted access and minimal privileges.
- Verify DNS reachability for tailnet clients and migrate Pi-hole bindings without losing access.
- Read SMART data from the USB drive (enclosure needs `-d sat` or a different bridge), add off-site backups and test a restore.
- Test Wi-Fi failover by disconnecting Ethernet during a controlled maintenance window with recovery access available.
- Measure wired LAN throughput and latency using a controlled test; compare with wireless under equivalent conditions.

## Lessons

Measure before changing; check the actual outcome rather than relying on a success message; keep rollback options; document verified results separately from plans.
