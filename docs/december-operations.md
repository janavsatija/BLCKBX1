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

## Relocation incident — 13 December

After moving the server, the Ethernet link came up but no traffic got through. A packet capture showed replies reaching the interface, which ruled out the cable and router. The cause was a firewall rule left over from an earlier lab-gateway experiment that dropped all IPv4 input on the wired port, loaded at boot by a systemd unit. IPv6 worked, which narrowed it down.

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
- Test Wi-Fi failover by disconnecting Ethernet.

## Lessons

Measure before changing; check the actual outcome rather than relying on a success message; keep rollback options; document verified results separately from plans.
