# Build journal

Detailed implementation notes and troubleshooting history for [BLCKBX1](../README.md).

## Journey — November 2026 onwards

### 01. Linux foundations and UGREEN driver troubleshooting
Installed headless Ubuntu Server and configured remote administration from my Mac. Getting the UGREEN AX900 working required identifying the AIC8800D80 chipset, troubleshooting USB mode switching, firmware, kernel modules and DKMS, and configuring Netplan. Wireless connectivity and SSH access now work.

**Topics explored:** Linux hardware compatibility, kernel logs, driver dependencies and systematic troubleshooting.

### 02. Networking and container infrastructure
Explored static addressing, subnetting, DHCP, DNS, NAT, Linux forwarding, iptables and UFW while experimenting with the D-Link router. Investigated Tailscale DNS issues and deployed Docker, Pi-hole, Portainer and Uptime Kuma. The D-Link is operational with internet connectivity when required; isolation remains to be verified.

**Topics explored:** network boundaries, secure remote access, service dependencies and the importance of verifying changes.

### 03. AXIOM — my own software project
AXIOM (formerly Project BYTE) is a music player and server monitoring dashboard I built, with Spotify integration and a minimalist interface on a repurposed Fire HD 6 tablet. It combines a self-hosted backend, API integration, Android/ADB experimentation and interface design. AXIOM is an original project, not a third-party application. BYTE remains the animated assistant character. Development is currently paused.

**Topics explored:** application development, deployment, API integration and debugging.

### 04. Personal cloud and vulnerability management
Expanded storage, deployed personal services and began assessing the security of my own infrastructure. The builds below document this stage.

## Builds

### 1. Storage + Samba share
Added a 2 TB drive and shared it to my Mac and iPhone.
- Partitioned with GPT and formatted as ext4
- Auto-mounted via `/etc/fstab` using the drive's UUID and `nofail`, so the server still boots if the USB drive is unplugged
- Samba share restricted to one user; enabled Apple compatibility (`vfs_fruit`) to fix read-only access on iOS

**Topics explored:** why a 2 TB drive shows as 1.8 TiB in Linux (decimal vs binary units), and why SMB needs locking down (it's been the target of major attacks like WannaCry).

### 2. Immich (photo management)
Self-hosted alternative to Google Photos, running in Docker. Independent backup and restore verification remain pending.
- Original storage design: database on SSD, photos on the 2 TB drive; current mounts must be verified before migration or cleanup
- Machine learning disabled to fit in 8 GB of RAM
- Default database password replaced with a random one

**Topics explored:** Docker Compose, splitting storage by speed, and why membership of the `docker` group is effectively root access.

### 3. Greenbone / OpenVAS (vulnerability scanning)
Ran a vulnerability scan against my own server.
- Deployed the Greenbone stack in Docker; 195,084 vulnerability tests were available at capture time
- Scanned the server, triaged the findings by severity
- **Finding:** TCP timestamps enabled, which can leak server uptime (Low severity)
- **Configuration change:** disabled with `net.ipv4.tcp_timestamps = 0` in `sysctl`
- **Verified:** confirmed the setting is off; follow-up scan and persistence verification pending

**Topics explored:** how to read a vulnerability report, tell a real finding from an informational one, and the scan → fix → verify loop that vulnerability management runs on.

### 4. Actual Budget
Self-hosted budgeting app in Docker, locked to localhost and reached over an SSH tunnel.

### 5. Wired networking, reliability and on-demand services
*December 2026.* Relocated the server, moved it to wired Ethernet and reduced idle resource use.

**Relocation and recovery (13 Dec)**
- Shut down cleanly and powered back up in the new location. Several containers stayed down because they had no restart policy; set `unless-stopped` on long-running services.
- **Ethernet linked but passed no traffic.** A packet capture showed replies arriving on the wire, so the fault was on the host. Root cause: a leftover `INPUT -i <ethernet> -j DROP` rule from my earlier D-Link gateway experiment, loaded at boot by a systemd unit. Disabled the unit and retired the static lab Netplan file, both retained for deliberate reuse.
- **Route priority:** Ethernet metric 100, Wi-Fi metric 600. Verified a 1 Gbps full-duplex link; a single speed test measured 444 Mbit/s wired against 299 Mbit/s wireless.
- **Pi-hole failed after reboot.** Docker tried to bind DNS to the Tailscale address before Tailscale was up (`cannot assign requested address`). Fixed with `net.ipv4.ip_nonlocal_bind=1` and a cron watchdog that checks Pi-hole answers a real query and recreates the container if not.
- **Removed a circular dependency.** The host resolved its own DNS through Pi-hole via Tailscale, so a Pi-hole fault broke package updates. The host now uses the router resolver (`tailscale set --accept-dns=false`); clients still use Pi-hole.
- **Maintenance:** unattended security upgrades with a 04:00 reboot only when required; SMART monitoring enabled (the NVMe reports healthy; the USB enclosure does not pass SMART data by default).

**On-demand vulnerability scanning (14 Dec)**
- Disabled restart policies on the Greenbone containers. The initial Compose stop did not stop the running stack; I identified the project by its Compose labels, stopped the containers directly and confirmed zero were running.
- Reported used RAM fell by about 1 GiB. No scanner data was deleted.

**Storage migration attempt**
- Validation rejected directory timestamp differences and the migration rolled back instead of switching to an unverified copy. Future checks must compare file content separately from directory metadata.

**Topics explored:** route metrics, dual-homed hosts on one subnet, reading firewall rules against packet captures, boot ordering between Docker and VPN interfaces, and why a DNS server should not depend on itself. Full write-up: [December operations](december-operations.md).

---

## Troubleshooting journal

| Problem | Resolution / lesson |
|---|---|
| UGREEN Wi-Fi adapter not working | Investigated chipset, USB mode switching, firmware and DKMS; restored connectivity |
| Tailscale DNS issues | Investigated resolver configuration and VPN DNS behaviour |
| Docker permission denied | Configured Docker group membership; learned it is effectively root-equivalent |
| iOS Samba share read-only | Configured Apple-compatible `vfs_fruit` |
| Empty Immich database password | Used `/dev/urandom` to generate credentials when OpenSSL was unavailable |
| Localhost-only dashboards inaccessible remotely | Used SSH tunnels rather than exposing administrative ports |
| Limited RAM | Disabled Immich machine learning |
| Git push blocked by email privacy | Configured GitHub no-reply email and PAT authentication |
| Containers down after planned shutdown | No restart policy; applied `unless-stopped` |
| Ethernet linked but no traffic | Packet capture showed replies arriving; a leftover lab firewall rule dropped them; disabled its boot service |
| Pi-hole failed to start after reboot | DNS bound to the Tailscale address before it existed; enabled `ip_nonlocal_bind` and added a query-based watchdog |
| Host package updates failing | Host DNS depended on Pi-hole via Tailscale; switched the host to the router resolver |
| Greenbone still running after Compose stop | Targeted containers by project label and verified the running count |
