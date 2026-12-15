# OPTIPLEXLAB roadmap

BLCKBX1 is the public portfolio; OPTIPLEXLAB ACADEMY is the learning programme. One build at a time. All unchecked items are planned, not deployed.

## 1. Foundations
- [x] Rename repository to BLCKBX1
- [x] Update and verify local Git remote
- [x] Collect nine service screenshots and publish gallery
- [ ] Review published screenshots for private information before promotion
- [ ] Collect hardware, BYTE and Samba screenshots
- [x] Record RAM, storage and Docker port bindings snapshot (27 Nov 2026)
- [x] Collect December CPU, RAM, storage and Docker inventory snapshots
- [x] Verify Gigabit Ethernet link and preferred IPv4 route
- [x] Stop Greenbone and disable restart policies on existing containers
- [x] Restart policies, Pi-hole boot fix and DNS watchdog (13 Dec 2026)
- [x] Unattended security upgrades and SMART monitoring enabled (13 Dec 2026)
- [ ] Persist Greenbone on-demand policy in Compose and verify restart/recovery
- [ ] Verify secondary network failover and complete Pi-hole Ethernet migration
- [ ] Investigate Tailscale DNS warning (host intentionally uses `--accept-dns=false`) and verify client resolution
- [ ] Complete firewall, exposure and network isolation audit
- [ ] Review unused Docker resources, bulk-data migration and external-drive mount safeguards
- [ ] Restic backups, 3-2-1 strategy and restore test (includes USB drive SMART check)
- [ ] Verify SSH keys, evaluate key-only login and MFA without lockout
- [ ] Verify persistent TCP timestamp remediation and rescan

## 2. Infrastructure
- [x] Select Homepage as the service dashboard
- [ ] Deploy Homepage with private access and least-privilege integrations
- [ ] Homelable manual network diagram, inventory and rack planning
- [ ] Grafana and Prometheus monitoring
- [ ] Reusable Compose files, runbooks, notifications
- [ ] Evaluate reverse proxy, TLS and central authentication

## 3. Security
- [ ] TRAP: isolated Cowrie honeypot with controlled test activity
- [ ] SENTINEL: Wazuh log ingestion and Suricata IDS
- [ ] Isolated Juice Shop/DVWA and Active Directory lab
- [ ] Purple-team exercise: simulate, detect, investigate, mitigate, retest
- [ ] GODSEYE: verify exact upstream and evaluate authorised research use

## 4. Original projects
- [ ] BYTE: paused; preserve existing version, resume modular redesign and authenticated API only when prioritised
- [ ] BYTE MINI: CYD touchscreen
- [ ] ORBIT: ISS and satellite tracking, pass predictions, NASA data, space weather
- [ ] Receive-only SDR experiments
- [ ] Optional tablet OS evaluation, retro cyberdeck, music/MIDI, private AI, LED wall, game server and escape-room CTF

## 5. Expansion and automation
- [ ] Measure capacity before RAM or second server purchase
- [ ] Plan 10-inch rack, managed switch, UPS, backup storage and display
- [ ] Proxmox, VLANs, virtual networks
- [ ] Kubernetes/K3s in disposable lab first
- [ ] Ansible, Terraform/OpenTofu, Argo CD, GitOps, CI/CD, secret scanning and registry
- [ ] Disaster recovery and failover exercises

## 6. Engineering documentation and tooling
- [ ] Build a small original Python or Bash security tool with tests and documentation
- [ ] Document troubleshooting case studies
- [ ] Publish verified technical progress updates

## Documentation standard
Learn → design → build → troubleshoot → verify → explain → document → publish. Record evidence, assumptions, rollback and remaining work. Redact private data and secrets. Track knowledge separately from deployment in [ACADEMY.md](ACADEMY.md).
