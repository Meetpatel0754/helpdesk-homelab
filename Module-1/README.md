# Module 1: Break-fix drills

Each drill is a practice ticket. I broke something on the server or the router on purpose, then troubleshot it from the user's PC (WIN11-01) as if I didn't know the cause.

Lab network: WIN11-01 (DHCP, 10.10.10.100) gets its address and DNS from DC01 (10.10.10.10) and reaches the internet through pfSense (10.10.10.1). Domain: lab.internal.

---

## Drill 1: "I have no internet"

**What the user reported:** No internet, nothing loads.

**What I broke:** Deactivated the DHCP scope Office-LAN on DC01.

**Symptom on the user's PC:**
- `ipconfig /renew` hung and never got an address.
- `ipconfig` showed `Autoconfiguration IPv4 Address 169.254.135.190`, mask 255.255.0.0 and no default gateway.

**How I found the cause:**
1. A 169.254 (APIPA) address means the PC asked for an address and no DHCP server answered, so the problem was DHCP, not the internet connection.
2. On DC01, the DHCP console showed the Office-LAN scope with a red down arrow, meaning it was deactivated.
3. Checked that the DHCP Server service was running in services.msc. It was, which ruled out a stopped service.

**Root cause:** The DHCP scope was deactivated, so DC01 wasn't handing out addresses.

**Fix:** Right-clicked the scope and chose Activate.

**Verified on the user's PC:** `ipconfig /renew` gave 10.10.10.100 with gateway 10.10.10.1, and `ping microsoft.com` got 4 replies with 0% loss.

**What I'd tell the user:** "Your computer couldn't get its network address from our server. I turned that back on, and you're connected again."

**Real-world notes:**
- 169.254 is one of the most common things a help desk sees. It always points to DHCP: the server, the scope, or the cable/Wi-Fi between them.
- If one user has it, check their connection first. If a whole floor has it, it's almost certainly the DHCP server or scope, so escalate to the Systems team quickly.
- The ticket isn't done until the user's PC works again. Confirm with the user before closing.

**Screenshots:**

![01-drill1-apipa.png](01-drill1-apipa.png)

![02-drill1-scope-off.png](02-drill1-scope-off.png)

![03-drill1-fixed.png](03-drill1-fixed.png)

---

## Drill 2: "The server works, but websites don't"

**What the user reported:** Company resources respond, but no websites open.

**What I broke:** Edited DHCP option 003 Router on the Office-LAN scope. I meant to change it from 10.10.10.1 to a wrong address (10.10.10.254), but removed the old value without adding the new one, so the option was left empty (`<None>`). The result is the same kind of ticket: PCs get no working gateway.

**Symptom on the user's PC:**
- After `ipconfig /renew`, WIN11-01 had 10.10.10.100 but the Default Gateway was blank.
- `ping dc01` worked (same network, no router needed).
- `ping microsoft.com` failed with "Ping request could not find host microsoft.com."

**How I found the cause:**
1. The error said "could not find host", which looks like DNS. So I checked DNS first.
2. `ipconfig /all` showed DNS Servers = 10.10.10.10 (correct), and `nslookup microsoft.com` returned an address. DNS itself was fine.
3. nslookup and ping disagreed because nslookup asks the DNS server directly, while ping uses the Windows resolver. `ipconfig /flushdns` didn't change anything, so it wasn't a cached answer.
4. Pinged the site by IP (`ping 150.171.110.23`): "PING: transmit failed. General failure." That's Windows saying it has nowhere to send traffic outside the network.
5. On DC01, Scope Options showed `003 Router = <None>`.

**Root cause:** DHCP option 003 (Router) had no value, so PCs got no default gateway. With no gateway, Windows also stops resolving internet names through its normal resolver, which produced the misleading DNS-style error.

**Fix:** Set 003 Router back to 10.10.10.1 in Scope Options.

**Verified on the user's PC:** `ipconfig /renew` showed gateway 10.10.10.1, and `ping microsoft.com` got 4 replies with 0% loss.

**What I'd tell the user:** "Your computer wasn't being told how to reach the internet. I fixed that setting on our server, and websites work again."

**Real-world notes:**
- "Some things work, some don't" usually means the gateway, DNS or a firewall, not a dead connection.
- Ping by name and by IP to split the problem: if the IP works but the name fails, it's DNS. If both fail, it's the network path.
- The first error message isn't always the real cause. Here a DNS-looking error came from a missing gateway.
- A change that didn't do what I intended (removed but never added) is a realistic mistake. Check what's actually configured, not what you think you configured.

**Screenshots:**

![04-drill2-no-gateway.png](04-drill2-no-gateway.png)

![05-drill2-scope-options.png](05-drill2-scope-options.png)

![05b-drill2-ipconfig-all.png](05b-drill2-ipconfig-all.png)

![06-drill2-ping-by-ip.png](06-drill2-ping-by-ip.png)

![07-drill2-fixed-options.png](07-drill2-fixed-options.png)

![08-drill2-verified.png](08-drill2-verified.png)

---

## Drill 3: "Internet works, but company stuff doesn't"

**What the user reported:** Websites open fine, but company resources and policies aren't working.

**What I broke:** Changed DHCP option 006 DNS Servers on the Office-LAN scope from 10.10.10.10 (DC01) to 8.8.8.8 (Google public DNS).

**Symptom on the user's PC:**
- `ping microsoft.com` worked.
- `nslookup dc01` answered from "Server: dns.google" with "can't find dc01: Non-existent domain".
- `gpupdate /force` failed: "Windows could not resolve the computer name... Name Resolution failure on the current domain controller."

**How I found the cause:**
1. Internet working while the domain fails points to DNS, because domain PCs find the domain controller through DNS.
2. The gpupdate error itself said "Name Resolution failure."
3. `ipconfig /all` on WIN11-01 showed DNS Servers = 8.8.8.8 and DHCP Enabled = Yes, so the wrong value came from DHCP, not a manual setting on the PC.
4. On DC01, Scope Options showed 006 DNS Servers = 8.8.8.8.

**Root cause:** DHCP was handing out a public DNS server. Google can resolve internet names but knows nothing about lab.internal, so the PC couldn't find the domain controller.

**Fix:** Set 006 DNS Servers back to 10.10.10.10.

**Verified on the user's PC:** After `ipconfig /renew` and `ipconfig /flushdns`, `nslookup dc01` answered from DC01.lab.internal with 10.10.10.10, and `gpupdate /force` completed successfully for both computer and user policy.

**What I'd tell the user:** "Your computer was asking an outside server for directions to our company systems. I pointed it back to our own server, so everything should work again."

**Real-world notes:**
- Domain PCs should only use the company's DNS servers. Public DNS like 8.8.8.8 belongs on the domain controller's forwarder, not on the PCs.
- This often happens when someone sets 8.8.8.8 to "fix" slow internet. The internet keeps working, but logins slow down, mapped drives and printers vanish, and Group Policy stops applying.
- One PC with the wrong DNS usually means a manual setting on that PC. Every PC with it means DHCP. "DHCP Enabled: Yes" in ipconfig /all tells you which.
- Read the whole error message. The gpupdate error named the cause directly.

**Screenshots:**

![09-drill3-wrong-dns.png](09-drill3-wrong-dns.png)

![10-drill3-ipconfig-dns.png](10-drill3-ipconfig-dns.png)

![11-drill3-verified.png](11-drill3-verified.png)

---

## Drill 4: "I can't reach one server, but everything else works"

**What the user reported:** One system (the firewall admin page at pfsense.lab.internal) won't open. Everything else is fine.

**What I broke:** Deleted the pfsense Host (A) record from the lab.internal zone in DNS Manager. The reverse (PTR) record was left in place.

**Symptom on the user's PC:**
- `nslookup pfsense` gave "DC01.lab.internal can't find pfsense: Non-existent domain".
- `ping pfsense` gave "could not find host".
- `ping 10.10.10.1` worked.
- In Edge, `https://pfsense.lab.internal` failed with DNS_PROBE_FINISHED_NXDOMAIN, while `https://10.10.10.1` opened the login page.

**How I found the cause:**
1. The IP worked and the name didn't, so it was DNS. Only one name failed, so it was one record, not the whole DNS setup (compare Drill 3).
2. The answer came from the right server (DC01.lab.internal), which said it didn't have the name. So the PC's DNS settings were fine.
3. `nslookup 10.10.10.1` still returned pfsense.lab.internal, so the device and its reverse record were fine. Only the forward record was missing.
4. In DNS Manager, the lab.internal zone had no pfsense entry.

**Root cause:** The forward (A) record for pfsense had been deleted.

**Fix:** Recreated the Host (A) record for pfsense pointing to 10.10.10.1.

**Verified on the user's PC:** After `ipconfig /flushdns`, `nslookup pfsense` returned 10.10.10.1, `ping pfsense` got 4 replies, and `https://pfsense.lab.internal` loaded the login page.

**What I'd tell the user:** "Our directory had lost the entry for that system, so your computer couldn't find it by name. I added it back."

**Real-world notes:**
- When one name fails, check: does the record exist, does it point to the right IP, and is the PC caching an old answer (`ipconfig /flushdns`)?
- NXDOMAIN in a browser means the DNS server has no record for that name.
- Records go missing during cleanups, server moves and decommissioning. If a record keeps disappearing, check DNS scavenging settings.

**Screenshots:**

![12-drill4-name-fails.png](12-drill4-name-fails.png)

![13-drill4-missing-record.png](13-drill4-missing-record.png)

![14-drill4-verified.png](14-drill4-verified.png)

---

## Drill 5: "The new PC can't get on the network"

**What the user reported:** A computer can't connect. No internet, nothing works.

**What I broke:** Simulated a full DHCP scope. I released WIN11-01's address, deleted its lease, shrank the Office-LAN range to a single address (10.10.10.100 to 10.10.10.100), and reserved that address for a fake device ("Lobby-Printer", MAC 00-11-22-33-44-55).

**Symptom on the user's PC:**
- `ipconfig /renew` gave "unable to contact your DHCP server. Request has timed out."
- `ipconfig` showed 169.254.135.190 and no gateway. This is the same symptom as Drill 1.

**How I found the cause:**
1. 169.254 means no DHCP answer, the same as Drill 1. But the scope icon on DC01 had no red arrow, so it was active. Same symptom, different cause.
2. The scope and IPv4 icons showed a warning symbol, which DHCP uses for a full or nearly full scope.
3. Right-click scope > Display Statistics showed Total Addresses 1, In Use 1 (100%), Available 0 (0%).
4. Address Pool showed the range was only 10.10.10.100 to 10.10.10.100, and the one address was reserved for Lobby-Printer.

**Root cause:** The scope had no free addresses left, so DHCP had nothing to give the PC.

**Fix:** Set the scope's End IP back to 10.10.10.150 (51 addresses) and deleted the fake reservation.

**Verified on the user's PC:** `ipconfig /renew` gave 10.10.10.100 with gateway 10.10.10.1, and `ping microsoft.com` got 4 replies with 0% loss.

**What I'd tell the user:** "Our network had run out of addresses to hand out, so your computer couldn't join. I made more available, and you're connected now."

**Real-world notes:**
- The same symptom can have different causes. A 169.254 address can mean a deactivated scope (Drill 1), a full scope (this drill), a stopped DHCP service, or a network problem between the PC and the server.
- Display Statistics is the fastest way to spot a full scope. Admins usually set an alert at 80 to 90% full.
- Three common fixes: make the range bigger, shorten the lease time (helpful for guest Wi-Fi), or delete stale leases. The right one depends on why it filled up.
- Side note: `ping microsoft` (without .com) failed because Windows tried microsoft.lab.internal. Short names get the company domain added automatically.

**Screenshots:**

![15-drill5-no-address.png](15-drill5-no-address.png)

![16-drill5-statistics.png](16-drill5-statistics.png)

![17-drill5-fixed-stats.png](17-drill5-fixed-stats.png)

![18-drill5-verified.png](18-drill5-verified.png)

---

## Drill 6: "Websites won't load, but ping works"

**What the user reported:** Websites time out. The network otherwise seems fine.

**What I broke:** Added a pfSense firewall rule at the top of the LAN rules: Block, TCP/UDP, source LAN subnets, destination any, port 443 (HTTPS), description "DRILL6 block HTTPS". TCP/UDP so that QUIC (HTTP/3 over UDP 443) couldn't get around it.

**Symptom on the user's PC:**
- Edge: `https://www.microsoft.com` gave "took too long to respond", ERR_CONNECTION_TIMED_OUT.
- `ping microsoft.com` worked.
- `nslookup microsoft.com` worked.

**How I found the cause:**
1. The name resolved and ping worked, so DNS and the gateway were fine. The browser error was a timeout, not NXDOMAIN, meaning the connection was being dropped, not that the name was missing.
2. In PowerShell, `Test-NetConnection microsoft.com -Port 443`: PingSucceeded True, TcpTestSucceeded False. `-Port 80`: TcpTestSucceeded True. So only port 443 was blocked.
3. In pfSense, Firewall > Rules > LAN showed the block rule for 443 above the "Default allow LAN to any" rule. pfSense checks rules top to bottom and the first match wins.

**Root cause:** A firewall rule was blocking outbound HTTPS from the LAN.

**Fix:** Disabled the rule (rather than deleting it, so it stays on record) and applied the changes.

**Verified on the user's PC:** `Test-NetConnection microsoft.com -Port 443`: TcpTestSucceeded True, and https://www.microsoft.com loaded in Edge.

**What I'd tell the user:** "A security rule on our firewall was blocking secure websites. It's been switched off, so sites load again."

**Real-world notes:**
- Browser errors tell you where to look: NXDOMAIN means DNS (Drill 4), a timeout means something is blocking or dropping the connection.
- Ping doesn't use ports, so "ping works but the app doesn't" often means a firewall or filter on that app's port.
- `Test-NetConnection <host> -Port <n>` checks a specific port in seconds. It's useful for VPN, mail and app connection tickets.
- Help desk usually can't change firewall rules. Escalate to the Network team with the evidence: ping and DNS work, port 443 fails, when it started, and who is affected.

**Screenshots:**

![19-drill6-web-blocked.png](19-drill6-web-blocked.png)

![20-drill6-port-test.png](20-drill6-port-test.png)

![21-drill6-rule.png](21-drill6-rule.png)

![22-drill6-verified.png](22-drill6-verified.png)

---

## Drill 7: "My PC keeps acting up" (IP address conflict)

**What the user reported:** Internet stopped working, and soon the server had problems too.

**What I broke:** Gave WIN11-01 a static IP of 10.10.10.10, the same address as DC01.

**Symptom on the user's PC:**
- `ping microsoft.com` gave "Reply from 10.10.10.1: Destination host unreachable" four times, with a summary of "Received = 4, Lost = 0 (0% loss)". The summary looked fine, but every reply was an error message from the router.
- `ipconfig /all` showed 10.10.10.10(Preferred). Windows did not flag the duplicate, so the PC thought its address was fine.
- Logging in as admin to fix it failed, partly because of a typo in the username and partly because WIN11-01 couldn't reach the real domain controller.

**What made this one harder:** The VMs had been suspended overnight, and pfSense had also lost its internet connection (Troubleshooting log, Issue #9). So two faults overlapped: the planned IP conflict and an unplanned router failure.

**How I found the causes:**
1. Read who was replying: the "unreachable" answers came from 10.10.10.1 (pfSense), not from microsoft.com.
2. Tested from pfSense itself: ping 8.8.8.8 gave "No route to host". The router had no internet, which was a separate problem.
3. On DC01, internet names wouldn't resolve, because its DNS forwarder (pfSense) was down and the DNS server had cached the failures.
4. WIN11-01 and DC01 both claimed 10.10.10.10. WIN11-01's static IP was the conflict.

**Root causes:**
1. A manually set IP on WIN11-01 duplicated the domain controller's address.
2. pfSense's WAN connection went stale while the host was suspended.

**Fix, in order:**
1. Rebooted pfSense, which restored its internet (ping 8.8.8.8: 0% loss).
2. Reverted WIN11-01 to its last good snapshot (DHCP), which removed the duplicate IP.
3. On DC01: confirmed 10.10.10.10(Preferred), cleared its ARP cache (`arp -d *`) and the DNS server cache (`dnscmd /clearcache`).
4. On WIN11-01: `ipconfig /renew`.

**Verified:** DC01 pinged microsoft.com with real replies. WIN11-01 got a 10.10.10.1xx address from DHCP and reached microsoft.com.

**What I'd tell the user:** "Your computer had been set to the same address as one of our servers, so they kept getting in each other's way. I switched it back to automatic, and both are working now."

**Real-world notes:**
- Read every line of a ping, not just the summary. "0% loss" can hide replies that are all errors.
- IP conflicts don't always announce themselves. Windows didn't mark this one as Duplicate.
- A conflict with a server can take the server down too, and can stop you from fixing the PC remotely.
- When several things break at once, check the shared piece first (the router). Two problems can overlap.
- After an outage, DNS servers may remember failures for a while. `dnscmd /clearcache` clears them right away.
- To prevent this: don't set static IPs on user PCs. Keep fixed addresses outside the DHCP range and write them down.

**Screenshots:**

![23-drill7-conflict.png](23-drill7-conflict.png)

![23b-drill7-pfsense-no-route.png](23b-drill7-pfsense-no-route.png)

![24-drill7-dc01-fixed.png](24-drill7-dc01-fixed.png)

![25-drill7-verified.png](25-drill7-verified.png)

---

## Drill 8: Give a device a permanent address (DHCP reservation)

**The request:** Make sure a device (in a real office, usually a printer) always gets the same IP address.

**What I did:** On DC01, in the Office-LAN scope, created a reservation:
- Name: WIN11-01 (standing in for a printer)
- IP: 10.10.10.120
- MAC: 00-0C-29-54-D5-73 (WIN11-01's network card, taken from `ipconfig /all`)
- Supported types: Both (DHCP and BOOTP)

**Verified on the device:** `ipconfig /release` then `ipconfig /renew` gave IPv4 10.10.10.120 with gateway 10.10.10.1.

**Why a reservation and not a static IP on the device:**
- It's managed centrally, so every reserved device shows up in one list on the DHCP server.
- The DHCP server won't hand that address to anyone else, which prevents conflicts like Drill 7.
- The device still gets the gateway, DNS and domain settings from DHCP, so if those change, I update them in one place.

**What I'd tell the user:** "I've given the printer a permanent address on our network, so it won't drop off anymore."

**Real-world notes:**
- "The printer stopped working again" is often a printer whose address changed. A reservation is the standard fix.
- You need the device's MAC address. On a printer it's usually on the configuration page it can print, or on a label.

**Screenshots:**

![26-drill8-reservation.png](26-drill8-reservation.png)

![27-drill8-verified.png](27-drill8-verified.png)

---

## Module 1 summary

| # | User says | Real cause | Main tool |
|---|---|---|---|
| 1 | No internet | DHCP scope deactivated | `ipconfig` (169.254) |
| 2 | Server works, websites don't | No default gateway from DHCP | ping by IP vs by name |
| 3 | Internet works, company stuff doesn't | DHCP handing out public DNS (8.8.8.8) | `ipconfig /all`, `gpupdate` error |
| 4 | One server can't be reached | Missing DNS A record | `nslookup` (NXDOMAIN) |
| 5 | New PC can't get on the network | DHCP scope full | Display Statistics |
| 6 | Websites time out, ping works | Firewall blocking port 443 | `Test-NetConnection -Port` |
| 7 | PC and server acting up | Duplicate IP, plus router down after sleep | Read who replies, check the router |
| 8 | Printer needs a fixed address | (setup task) | DHCP reservation |

The big lessons:
- Troubleshoot in layers: own IP, then gateway, then DNS, then internet.
- The same symptom can have different causes (Drills 1 and 5), so check, don't assume.
- The first error you see isn't always the real cause (Drill 2).
- Read the whole output, not just the summary line (Drill 7).
