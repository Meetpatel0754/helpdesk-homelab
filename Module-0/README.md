# Module 0: Put a router in front of the domain

**Goal:** move an existing Windows Server domain (lab.internal) off VMware's hidden NAT router and behind a pfSense firewall I control, the way a real branch office network is built.

![Network diagram](../network-diagram.png)

## Before and after

| | Before | After |
|---|---|---|
| Gateway | VMware NAT router 192.168.163.2 (not configurable) | pfSense 10.10.10.1 (firewall, VPN, logs) |
| DC01 | 192.168.163.10 | 10.10.10.10 |
| DHCP scope | 192.168.163.100 to .200 | 10.10.10.100 to .150 (router .1, DNS .10, domain lab.internal) |
| DNS forwarders | 8.8.8.8, 192.168.163.2 | 10.10.10.1 (pfSense) |
| Reverse DNS | none | 10.10.10.in-addr.arpa with PTR records |

## What I did

1. Recorded the old settings and took snapshots, so every change had a way back.
2. Created a host-only network (VMnet2, 10.10.10.0/24) with VMware's DHCP and host adapter turned off, so DC01 is the only DHCP server and nothing else takes the router's address.
3. Installed pfSense CE 2.9.2 with two NICs: WAN (em0) on VMware NAT and LAN (em1) on VMnet2 at 10.10.10.1/24, DHCP off.
4. Moved DC01 to VMnet2 and gave it a static IP (10.10.10.10, gateway 10.10.10.1). Re-registered its DNS records (`ipconfig /registerdns`, restarted Netlogon) and checked the A records.
5. Pointed the DNS forwarder at pfSense.
6. Replaced the DHCP scope with Office-LAN (options 003, 006, 015) and checked the bindings.
7. Moved WIN11-01 to VMnet2. It picked up 10.10.10.100, gateway .1 and DNS .10 from DHCP.
8. Finished the pfSense setup wizard from WIN11-01: hostname, time zone, new admin password, and "block private/bogon networks" off on WAN (the WAN itself sits on a private network in this lab).
9. Added a reverse lookup zone and PTR records for DC01 and pfSense, so tools show names instead of bare IPs.

## Verification

From WIN11-01, testing one layer at a time:

| Test | Result |
|---|---|
| `ipconfig` | 10.10.10.100, gateway 10.10.10.1 |
| `ping 10.10.10.1` | 4/4 replies |
| `nslookup dc01` | dc01.lab.internal = 10.10.10.10, answered by DC01.lab.internal |
| `ping microsoft.com` | 4/4 replies through pfSense |

## Problems I hit

Real issues from this module, each written up in the [troubleshooting log](../troubleshooting-log.md):

- #1 New virtual network came with the wrong default settings
- #2 and #3 pfSense installer couldn't reach Netgate (VMware DHCP was off on the WAN network)
- #4 Installer said "installation failed" when it had actually worked
- #5 New DHCP scope was never created, caught before connecting the PC
- #6 nslookup showed "Server: UnKnown" (no reverse zone), fixed
- #8 UAC rejected a password because the wrong username was pre-filled

## Real-world use

This is the same work as moving a branch onto a new firewall or subnet: plan the addresses, change the server's IP without breaking logons, rebuild DHCP and DNS, and test from the user's side before calling it done.

## Skills

Windows Server 2022 · Active Directory · DNS (forward and reverse zones, forwarders, A/PTR records) · DHCP scopes and options · static vs dynamic addressing · pfSense firewall · VMware networking · change planning and rollback · layered network troubleshooting

## Screenshots

![01-dc01-before](01-dc01-before.png)

![02-dhcp-before](02-dhcp-before.png)

![03-forwarders-before](03-forwarders-before.png)

![04-vmnet2](04-vmnet2.png)

![05-pfsense-vm](05-pfsense-vm.png)

![06-pfsense-lan](06-pfsense-lan.png)

![07-pfsense-console](07-pfsense-console.png)

![08-pfsense-ping](08-pfsense-ping.png)

![09-dc01-vmnet2](09-dc01-vmnet2.png)

![10-dc01-new-ip](10-dc01-new-ip.png)

![11-dc01-ping-router](11-dc01-ping-router.png)

![12-registerdns](12-registerdns.png)

![13-dns-records](13-dns-records.png)

![14-forwarders-after](14-forwarders-after.png)

![15-dc01-internet](15-dc01-internet.png)

![16-dhcp-scope](16-dhcp-scope.png)

![17-win11-ipconfig](17-win11-ipconfig.png)

![18-pfsense-dashboard](18-pfsense-dashboard.png)

![19-wan-reserved-networks](19-wan-reserved-networks.png)

![20-test1-ipconfig](20-test1-ipconfig.png)

![21-test2-ping-gateway](21-test2-ping-gateway.png)

![22-test3-nslookup-dc01](22-test3-nslookup-dc01.png)

![23-test4-ping-internet](23-test4-ping-internet.png)

![24-reverse-zone](24-reverse-zone.png)

![25-ptr-dc01](25-ptr-dc01.png)

![26-pfsense-dns](26-pfsense-dns.png)

![27-reverse-dns-test](27-reverse-dns-test.png)
