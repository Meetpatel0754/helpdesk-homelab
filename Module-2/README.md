# Module 2: Remote-access VPN (WireGuard on pfSense)

Goal: let a remote employee's laptop reach the office network securely from outside, the way remote staff at a bank or credit union work from home.

## The setup

```
Remote laptop (WIN11-01 on the "home" network, 192.168.163.129)
   │  encrypted WireGuard tunnel, UDP 51820
   ▼
pfSense WAN (192.168.163.128)  →  VPN network 10.10.20.0/24  →  Office LAN 10.10.10.0/24 (DC01 10.10.10.10)
```

To keep everything inside VMware (the host PC and its Wi-Fi aren't mine to change), WIN11-01 played the remote laptop. I set up the VPN while it was in the office, then moved its network adapter to VMware's NAT network so it was "at home" and could no longer see the office.

## What I built

**On pfSense**
1. Installed the WireGuard package (System > Package Manager).
2. Created tunnel `tun_wg0` ("RemoteAccess"): listen port 51820, generated keys, tunnel address 10.10.20.1/24. Enabled WireGuard in Settings.
3. Firewall rules:
   - WAN: pass UDP 51820 to WAN address ("Allow WireGuard VPN in"). This is the front door.
   - WireGuard: pass from 10.10.20.0/24 to LAN subnets ("VPN users to office LAN"). This is the inside door, and it only allows the office LAN.
4. Added a peer for the laptop: its public key, Allowed IPs 10.10.20.2/32, keep-alive 25.

**On the laptop (WIN11-01)**
1. Installed the WireGuard client. The app only opens for local administrators (Troubleshooting log, Issue #11).
2. Created tunnel `LabVPN`:
   - Address 10.10.20.2/32, DNS 10.10.10.10
   - Peer: pfSense's public key, Endpoint 192.168.163.128:51820
   - AllowedIPs 10.10.10.0/24, 10.10.20.0/24 (split tunnel: only office traffic goes through the VPN)
   - PersistentKeepalive 25

## Proof it works

| Test from the "home" laptop | VPN off | VPN on |
|---|---|---|
| `ping 10.10.10.10` (DC01) | Timed out | 4 replies, TTL 127 (one hop through pfSense) |
| `nslookup dc01` | "can't find dc01" from the home router | Answered by DC01.lab.internal |
| `\\dc01\netlogon` | Not reachable | Opens |
| `tracert 10.10.10.10` | First hop 192.168.163.2 (home router) | 10.10.20.1 (pfSense via tunnel), then 10.10.10.10 |

`ping 10.10.20.1` (pfSense's tunnel address) fails on purpose: the VPN rule only allows the office LAN. The rule is doing its job.

## VPN tickets

These are four of the most common VPN calls. One happened for real; I created the other two on purpose.

### Ticket A (real): "VPN is stuck connecting"
- **Symptom:** The WireGuard log repeated "Sending handshake initiation... did not complete after 5 seconds." No office access.
- **Found:** `tcpdump -ni em0 udp port 51820` on pfSense showed the laptop's packets arriving, but `wg show` showed "0 B received", so WireGuard was ignoring them. The laptop's public key in pfSense had been typed by hand with a mistake.
- **Fix:** Copy-pasted both public keys correctly (in one Windows session so the clipboard worked).
- **Lesson:** Never type keys by hand. Check in order: handshake? Packets arriving? Anything received?
- Full details: Troubleshooting log, Issue #12.

### Ticket B: "VPN says connected, but I can't reach anything"
- **Broke:** Changed the laptop's AllowedIPs to only 10.10.20.0/24 (removed the office network).
- **Symptom:** App showed Active with a recent handshake, but `ping 10.10.10.10` timed out.
- **Found:** `tracert -d 10.10.10.10` went to 192.168.163.2 (the home router) first, so office traffic never entered the tunnel. The config's Allowed IPs was missing 10.10.10.0/24.
- **Fix:** Restored `AllowedIPs = 10.10.10.0/24, 10.10.20.0/24`. tracert then went through 10.10.20.1 to 10.10.10.10.
- **Lesson:** A handshake only proves the tunnel exists. AllowedIPs decides what goes into it. This often happens when a new office network is added but not to everyone's VPN config.

### Ticket C: "I can reach IP addresses, but not names"
- **Broke:** Removed `DNS = 10.10.10.10` from the laptop's config.
- **Symptom:** `ping 10.10.10.10` worked, but `nslookup dc01` was answered by 192.168.163.2 (home router) with "can't find dc01".
- **Found:** The laptop was using the home router for DNS while on VPN, and the home router knows nothing about lab.internal.
- **Fix:** Added the DNS line back. `nslookup dc01` answered from DC01.lab.internal.
- **Lesson:** "The shared drive won't open, but it works by IP" points to DNS on the VPN.

### Ticket D: "No handshake at all" (not run)
A missing WAN firewall rule for UDP 51820 gives the same "stuck connecting" symptom as Ticket A. The difference shows in tcpdump and the pfSense firewall log: the packets arrive but get blocked by the firewall before WireGuard sees them.

## Related real issue: "Network name cannot be found"
Typing `\\dco1\netlogon` (letter o instead of zero) gave error 0x80070043. The fix was the spelling. Users mix up 0/O and 1/l all the time, so check the exact name first.

## Not covered
- The phone VPN and Wi-Fi troubleshooting from the original plan. Both needed changes to the host PC's Wi-Fi and firewall, which isn't my PC to change. The remote-laptop setup covers the same VPN skills.

## Screenshots

![01-wireguard-installed.png](01-wireguard-installed.png)

![02-tunnel.png](02-tunnel.png)

![03-wan-rule.png](03-wan-rule.png)

![04-wg-rule.png](04-wg-rule.png)

![05-wireguard-client-installed.png](05-wireguard-client-installed.png)

![06-client-config.png](06-client-config.png)

![07-peer.png](07-peer.png)

![08-laptop-at-home-no-access.png](08-laptop-at-home-no-access.png)

![09-vpn-active.png](09-vpn-active.png)

![10-vpn-office-access.png](10-vpn-office-access.png)

![11-vpn-share.png](11-vpn-share.png)

![12-ticket1-allowedips.png](12-ticket1-allowedips.png)

![13-ticket1-fixed.png](13-ticket1-fixed.png)

![14-ticket2-no-dns.png](14-ticket2-no-dns.png)

![15-ticket2-fixed.png](15-ticket2-fixed.png)
