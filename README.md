# Help Desk Home Lab

A small-office IT environment I built from scratch in VMware to practise real help desk and junior sysadmin work. I built it, broke it on purpose, fixed it like real support tickets, and documented every real problem I ran into along the way.

![Network diagram](network-diagram.png)

## What's in the lab

| Machine | Role | Address |
|---|---|---|
| pfSense CE 2.9.2 | Firewall, gateway, WireGuard VPN server | 10.10.10.1 |
| DC01 (Windows Server 2022) | Active Directory, DNS, DHCP for lab.internal | 10.10.10.10 |
| GLPI01 (Ubuntu Server 26.04) | GLPI service desk in Docker | 10.10.10.20 |
| WIN11-01 (Windows 11) | Domain-joined user PC and IT workstation | 10.10.10.120 (DHCP reservation) |

## Modules

| Module | What I did | Highlights |
|---|---|---|
| [0. Network and router](Module-0/) | Moved a live AD domain behind pfSense on a new subnet | Re-IP'd the domain controller, rebuilt DHCP and DNS, added reverse zones, tested layer by layer |
| [1. Break-fix drills](Module-1/) | 8 staged help desk incidents, each written up as a ticket | 169.254 / DHCP, missing gateway, wrong DNS, missing record, full scope, firewall block, IP conflict |
| [2. Remote-access VPN](Module-2/) | WireGuard on pfSense for a remote laptop | Split tunnel, least-privilege rules, fixed a real key mismatch with tcpdump and `wg show` |
| [5. GLPI service desk](Module-5/) | Ticketing with AD sign-in, SLAs, escalation and inventory | Incident and service request end to end, escalation with private notes, GLPI Agent inventory |
| [3. Microsoft cloud identity](Module-3/) | Entra ID hybrid identity design | Blocked by tenant permissions; documented what I tried and the approved route forward |

## Troubleshooting log

[**troubleshooting-log.md**](troubleshooting-log.md) holds 16 real problems I hit while building this, each with symptom, investigation, root cause, fix and lesson. Some favourites:

- An installer that said "installation failed" when it had worked (#4)
- A VPN stuck connecting because of one wrong character in a key, found with packet capture (#12)
- A router that lost its internet after the laptop slept, hiding behind a planned IP-conflict drill (#9)
- A Docker container in a crash loop from folder ownership, then a half-finished install (#15)
- Being blocked from creating a cloud tenant, and choosing not to work around the school's security controls (#16)

## How I troubleshoot

1. Start at the user's PC and move outward: own IP, gateway, DNS, internet.
2. Read the whole error and every line of output, not just the summary.
3. Check, don't assume. The same symptom can have different causes.
4. Verify the fix from the user's side before closing the ticket.
5. Write it down so the next person fixes it in minutes.

## Skills

**Windows and identity:** Windows Server 2022 · Active Directory · DNS · DHCP · Group Policy basics · UAC and least privilege · service accounts
**Networking:** TCP/IP · subnetting · pfSense firewall rules · NAT · WireGuard VPN · ARP · ipconfig, ping, tracert, nslookup, Test-NetConnection, tcpdump
**Service desk:** GLPI · incidents vs service requests · priority (impact x urgency) · SLAs and escalation · ticket documentation · IT asset inventory
**Linux and tools:** Ubuntu Server · SSH · Docker / Docker Compose · LVM · NTP · log-based troubleshooting · VMware Workstation

## Next

- A free on-prem server operations lab: file shares mapped by GPO, Windows Server Backup and restore, monitoring with Uptime Kuma, Defender policies, patching by GPO
- Microsoft Applied Skills credential for Entra ID
- Azure Arc to manage the lab servers from Azure
