# Enterprise Network Simulation

A virtual Windows domain I built to practice administration, attack and detection. It has Active Directory at the core, pfSense as the router and firewall, TrueNAS for domain-joined storage, Splunk for logs, and Kali with BloodHound for attacks. Everything ran as virtual machines on one laptop.

> **Status: not running.** I built this in July and August 2026 on a laptop I no longer have. This repo and the [full write-up](https://bytayo.com/labs/ad-homelab/) are the record of what I built and tested.

> Started as a single-domain Active Directory homelab. Expanded into a routed, monitored range once pfSense, TrueNAS, Splunk, and remote access got layered on.

## Overview

| | |
|---|---|
| **Domain** | `corp.lab` |
| **Hypervisor** | VMware Workstation Pro |
| **Router / Firewall** | pfSense CE |
| **Directory Services** | Active Directory Domain Services, DNS, Group Policy |
| **Storage** | TrueNAS SCALE, domain-joined, AD-group-scoped NFSv4 ACLs |
| **Detection** | Splunk Enterprise + Universal Forwarder, Sysmon (SwiftOnSecurity) |
| **Offense** | Kali Linux, BloodHound CE, Impacket, Hashcat |
| **Remote Access** | OpenVPN, LDAP-authenticated against `corp.lab` |

## Architecture

![Enterprise Network Simulation topology](docs/architecture.png)

pfSense sat between the WAN and the lab. Every machine, **including the Kali attacker, was on the one trusted LAN**. I had started adding two more segments, one for clients and one for red-team work, but that step was not finished. The names say VLAN, but they were separate virtual networks, because VMware Workstation's virtual switches don't support 802.1Q VLAN trunking.

The WAN was VMware's private NAT network, so the lab was never exposed to the internet.

| Interface | Segment | Subnet | DHCP Range | Policy |
|---|---|---|---|---|
| `em0` | WAN | — | — | NAT uplink to internet |
| `em1` | LAN | `192.168.125.0/24` | static hosts | Trusted — AD core, full access |
| `em2` · OPT1 | VLAN_CLIENTS *(in progress)* | `192.168.20.0/24` | `.100`–`.200` | Internet only — blocked from LAN & Red Team |
| `em3` · OPT2 | VLAN_REDTEAM *(in progress)* | `192.168.30.0/24` | `.100`–`.200` | Isolated — zero pass rules, reserved for future red-team use |
| `ovpns1` | OpenVPN | `10.10.10.0/24` (tunnel) | — | AD/LDAP-authenticated, routes to LAN |

| Host | Role |
|---|---|
| `DC01` | Domain controller — AD DS, DNS |
| `CLIENT01` | Windows 11 workstation, domain-joined |
| `STORAGE01` | TrueNAS SCALE — AD-joined SMB storage |
| `LOGSRV` | Splunk Enterprise — SIEM / log aggregation |
| Kali | Attacker workstation, on the LAN — BloodHound, Impacket, Hashcat |

## What's built

**Active Directory core** — `corp.lab` domain with an OU tree across 8 departments, 1,050 provisioned user accounts, help-desk delegation, and GPOs enforcing a logon banner, a UNC-based wallpaper policy (loopback processing, merge mode), and a Control Panel/Settings restriction — all verified against `CLIENT01` after `gpupdate /force`. These were for learning how policy applies. No security baseline was applied.

![The Corp OU tree with eight departments](images/adds_ou_structure.png)

**Centralized logging** — Sysmon (SwiftOnSecurity config) on `DC01` and `CLIENT01`, forwarded through Splunk Universal Forwarder into Splunk Enterprise on `LOGSRV`. TrueNAS syslog forwarded over UDP `5514`.

![Splunk event counts by host](images/splunk-hosts.png)

**AD-integrated storage** — `STORAGE01` (TrueNAS SCALE) domain-joined via Kerberos credentials, serving an SMB share with an NFSv4 ACL scoped to the `CORP\operations-staff` AD group — verified by a non-admin domain user writing to the share and an admin account *without* group membership being correctly denied. The share was tested over the LAN and through the VPN tunnel.

![A domain user's test file on the TrueNAS share](images/truenas/18-client01-testtxt-created.png)

**pfSense migration & OpenVPN remote access** — pfSense CE installed in front of the lab as the router/firewall. Remote access via OpenVPN, authenticating against `corp.lab` AD over LDAP (UPN-format bind DN), split-tunneled to route only `192.168.125.0/24`. Verified end-to-end: routed ping, pfSense LAN UI, and an authenticated SMB mount over the tunnel (after chasing down a WAN private-network block and an MTU/fragmentation issue with `tun-mtu 1400; mssfix 1360`).

Limits of this part:

- The test client had VMware adapters on the firewall's WAN network, so this was not a test from a separate outside network.
- Only the domain Administrator is shown passing the pfSense login. The standard user `aking` failed there, and that was not resolved in the write-up.
- pfSense used the Administrator account to look up users. It should have been a low-privilege service account.
- Login was by password only, with no second factor.

**Network segmentation** *(started, not finished)* — Two new interfaces off pfSense: `VLAN_CLIENTS` (internet access, blocked from LAN and from Red Team) and `VLAN_REDTEAM` (fully isolated, no pass rules, DHCP-only) — each with its own scope and firewall policy.

**Kerberoasting, from attack to log evidence** — From Kali: `bloodhound-ce-python` enumeration over LDAP as a low-privilege user (1,030 users, 61 groups, 34 OUs collected), a clean baseline confirmed (no path to Domain Admins, no Kerberoastable accounts), then a deliberately weak service account (`svc_sql`, SPN-registered) introduced and attacked with `impacket-GetUserSPNs` and cracked offline with Hashcat. I then searched Splunk for the attack and found it: `EventCode=4769` from the domain controller's Windows Security log, with the exact account, the source IP and RC4 encryption (`0x17`). This was a manual search. I had not built an alert that fires by itself.

![Event 4769 for svc_sql, requested by jsmith from the Kali address with RC4 encryption](images/splunk-log-ad.png)

![Hashcat recovering the svc_sql password](images/hashcat.png)

BloodHound collected 1,030 users against the 1,050 I created. The difference is not explained in my notes.

The passwords in these screenshots and scripts were for this lab only.

## Roadmap

| # | Step | Status |
|---|---|---|
| 01 | Network segmentation, with Kali moved off the LAN | Started, not finished |
| 02 | Suricata IDS/IPS | Planned |
| 03 | Reverse Proxy | Planned |
| 04 | OSPF Dynamic Routing | Planned |
| 05 | Multi-WAN Failover | Planned |
| 06 | Physical Hardware Expansion | Planned |

These were the plans when the lab stopped running. Step 06 would have moved part of the range off virtual switches: a Proxmox VE laptop for persistent services (Splunk, TrueNAS, a secondary DC) and a second physical laptop as a domain-joined endpoint that could also boot live for rogue-device testing — bridged through a real managed switch, which is what would allow genuine 802.1Q VLAN trunking.

## Documentation

The full walkthroughs, with troubleshooting steps and fixes, are on my site:

- [Overview](https://bytayo.com/labs/ad-homelab/)
- [Architecture](https://bytayo.com/labs/ad-homelab/architecture/)
- [Build, telemetry and the Kerberoasting attack](https://bytayo.com/labs/ad-homelab/build/)
- [OU structure and bulk user scripts](https://bytayo.com/labs/ad-homelab/configuration/)
- [TrueNAS storage](https://bytayo.com/labs/ad-homelab/truenas/)
- [pfSense and OpenVPN](https://bytayo.com/labs/ad-homelab/pfsense-openvpn/)
- [What was verified](https://bytayo.com/labs/ad-homelab/validation/)

`images/` holds the screenshots, including a few from an earlier VirtualBox build. `images/users_creation.ps1` is an early script that does not run as written. The scripts behind the 1,050 users are covered on the OU structure page above.

---

Built and documented by TAYO.
