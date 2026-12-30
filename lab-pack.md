# Intro to Security — Lab Pack (Free) · Cyberwithsaif

**Cyberwithsaif** · @cyberwithsaif · DM **SOC** to enquire · Free 1-month program lab pack

One pack for every practical: hypervisor + Windows + Linux server + open-source firewall.
Download ONLY from official links below. Verify checksums where provided.

| # | Component | Official download | Licence / notes | Lab sizing |
|---|---|---|---|---|
| 1 | VMware Workstation Pro | Broadcom Support Portal: https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware%20Workstation%20Pro&freeDownloads=true — sign in (free Basic account) → My Downloads → Free Software Downloads → VMware Workstation Pro | Free for personal, educational and commercial use (17.5.2+, no licence key; Broadcom terms apply, no official support on free tier) | Host: 64-bit Windows/Linux, 16GB RAM recommended (8GB minimum), SSD 100GB+ free |
| 2 | Windows 11 | Microsoft: https://www.microsoft.com/software-download/windows11/ (ISO for x64) · Enterprise 90-day evaluation: https://www.microsoft.com/en-us/evalcenter/evaluate-windows-11-enterprise | Retail ISO needs your product key to activate correct edition; Enterprise eval is free 90 days for testing, then reinstall/licence. Generated ISO links expire ~24h | VM: 4GB RAM, 64GB disk, 2 vCPU, TPM/Secure Boot per VMware Windows 11 profile |
| 3 | Ubuntu 20.04 LTS Server | Canonical archive: https://releases.ubuntu.com/20.04/ — file `ubuntu-20.04.6-live-server-amd64.iso` + `SHA256SUMS` in same folder | Free/open source. 20.04 standard support ended 2025 — use in isolated lab only, learn concepts, prefer current LTS for production | VM: 2GB RAM, 25GB disk, 1-2 vCPU |
| 4 | pfSense (open-source firewall) | Netgate/pfSense: https://www.pfsense.org/download | pfSense Community Edition free/open source (Apache-2.0); installer via Netgate, $0 checkout may apply; pfSense Plus/support paid separately | VM: 1-2GB RAM, 16GB disk, 2 NICs (WAN+LAN) |
| Alt | OPNsense (alternative firewall) | https://opnsense.org/download/ | Free/open source (BSD-2-Clause); DVD ISO for VM, verify checksum | Same as pfSense |

## Safety rules
- Authorised lab only. Never scan/attack systems you do not own or lack written permission for.
- Keep lab VMs on **host-only / isolated LAN** behind pfSense. No bridged mode for practice targets.
- Snapshot before every experiment. Revert after.
- Ubuntu 20.04 and eval Windows are for learning — do not expose to internet, do not use for production.
- Change all default passwords. pfSense default must be changed at first login.

## Network design (segmentation)
```
Internet
   |
 [pfSense WAN]  (NAT / bridged only here, updates only)
 [pfSense LAN]  192.168.56.1/24  (host-only lab)
   |-- Windows 11      192.168.56.10
   |-- Ubuntu Server   192.168.56.20
   |-- (optional) Guest zone 192.168.57.0/24 — blocked from LAN
```
Rules to learn: default deny inbound, allow LAN→internet updates, block guest→LAN, log blocked traffic, first match wins.

## Setup order
1. Install VMware Workstation Pro, enable virtualisation in BIOS/UEFI.
2. Create host-only network 192.168.56.0/24.
3. Install pfSense (WAN=NAT, LAN=host-only), set LAN IP, change admin password, snapshot `clean`.
4. Install Windows 11 + Ubuntu Server on LAN, static IPs above, update, snapshot `clean`.
5. Test: ping gateway, DNS lookup, block a test rule in pfSense, read firewall logs.
