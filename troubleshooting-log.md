# Troubleshooting Log: Help Desk Home Lab

Real problems I hit while building the lab, and how I solved them.
Each entry covers the symptom, what I checked, the root cause, the fix, how I'd explain it to a user, and the lesson.

---

## Module 0: Router (pfSense) in front of the domain

### Issue #1: New virtual network created with the wrong default settings (caught before it caused problems)
**Date:** 2026-12-05
**Symptom:** After adding VMnet2 in VMware's Virtual Network Editor, it came up with a random subnet (192.168.213.0), VMware's DHCP on, and a host adapter connected.
**Investigation:** Compared the new network's settings with my network plan (10.10.10.0/24, DC01 as the only DHCP server, router at 10.10.10.1).
**Root cause:** VMware fills in its own defaults for every new network.
**Fix:** Changed the subnet to 10.10.10.0, unticked "Use local DHCP service" and unticked "Connect a host virtual adapter".
**Why it mattered:**
- Two DHCP servers on one network (VMware + DC01) would hand out conflicting addresses.
- The host adapter would have taken 10.10.10.1, which is the router's address, causing an IP conflict.
**Explain it to a user:** "The new network came with factory settings that didn't match ours, so I changed them before connecting anything."
**Real-world lesson:** New equipment ships with default settings. Check them against the network plan before plugging anything in. A second DHCP server (for example a home router plugged into the office network) is a well-known cause of outages.

---

### Issue #2: pfSense installer stopped and dropped to a command line
**Date:** 2026-12-05
**Symptom:** After the interface setup screens, the installer showed "Do you want to restart the installation?" and then left me at a `root@pfSense-installer:~ #` prompt. Pressing Enter only added new lines.
**Investigation:** Noted the last screen before the failure. On the second attempt, the same point showed a clear error (see Issue #3).
**Root cause:** Most likely the same internet problem as Issue #3. The installer couldn't reach Netgate's servers and exited.
**Fix:** Typed `reboot` to restart the VM and ran the installer again from the start.
**Explain it to a user:** "The setup got stuck, so I restarted it cleanly and watched for the exact error."
**Real-world lesson:** When something fails, write down the last screen or step before the failure. It's the first thing anyone helping you will ask for. A clean restart is a safe first step when nothing has been installed yet.

---

### Issue #3: "Cannot reach the Netgate Servers, please verify your network settings!"
**Date:** 2026-12-05
**Symptom:** The pfSense installer couldn't download its install files.
**Investigation:**
1. The WAN interface (em0) was set to DHCP (client), so it needed something on its network to give it an address.
2. Checked VMware's Virtual Network Editor: the VMnet8 (NAT) row showed DHCP: "-", meaning VMware's DHCP was turned off on that network.
3. So the WAN asked for an address, nobody answered, and it had no address and no internet.
**Root cause:** VMware's DHCP service was disabled on VMnet8. It had been turned off earlier because DC01 was handing out addresses on that network.
**Fix:** In Virtual Network Editor > VMnet8, ticked "Use local DHCP service" and clicked Apply. Kept DC01 and WIN11-01 powered off until they were moved to VMnet2, so the two DHCP servers would never be on the same network.
**Verified:** After the fix, the installer reached Netgate's servers and moved on to the edition screen (CE vs Plus).
**Explain it to a user:** "The router couldn't get an internet address because the service that hands out addresses on that network was switched off. I turned it on."
**Real-world lesson:** This is the router version of a PC showing 169.254.x.x (APIPA): the device asked for an address and got no answer. Always check "did it get an IP?" before anything else. Also, when you change who does DHCP on a network, check what else depended on it.

---

### Issue #4: "The installation has failed! The system is NOT installed." (but it was)
**Date:** 2026-12-05
**Symptom:** At the very end of the pfSense install, right after "pfSense Post Installation setup .. done", the installer showed "The installation has failed! The system is NOT installed. Please check the installation log in /tmp/install-log.txt."
**Investigation:**
1. Read the end of the log with `tail -n 30 /tmp/install-log.txt`. The last lines said "done", with no error.
2. Searched the whole log with `grep -i -e error -e fail -e abort /tmp/install-log.txt`. No matches.
3. Since the log showed no failure, I tested the result directly: ejected the installer ISO (VM > Settings > CD/DVD > untick Connected) and reset the VM so it had to boot from its hard disk.
**Result:** pfSense 2.9.2 booted normally from the disk with WAN = em0 (DHCP 192.168.163.128) and LAN = em1 (10.10.10.1/24). The install had succeeded, and the error message was false.
**Root cause:** Not confirmed. Most likely a problem in the installer's final cleanup step, after the system had already been written to disk.
**Small issue on the way:** the pipe key `|` didn't type in the VM console, so I rewrote the search without it (`-e` options instead of `"error|fail"`).
**Explain it to a user:** "The setup screen said it failed, but when I checked, everything had actually installed correctly."
**Real-world lesson:** Error messages can be wrong. When the logs don't support the error, verify the actual outcome (does it boot, does the service run?) before redoing work. Change one thing at a time so you know what made the difference.

---

### Issue #5: New DHCP scope was never created, even though the step was marked "done"
**Date:** 2026-12-05
**Symptom:** I finished the "create new DHCP scope" step and moved on. When I opened Scope Options to take a proof screenshot, the console showed only the old scope (192.168.163.0 LAB-Clients) and no new 10.10.10.0 scope.
**Investigation:** Refreshed the DHCP console (F5) and checked the IPv4 node. The new scope really wasn't there. The wizard had not been completed.
**Root cause:** Human error. The New Scope wizard wasn't finished, and I didn't check the result before moving on.
**Fix:** Ran the New Scope wizard again: Office-LAN, 10.10.10.100 to .150 /24, 003 Router = 10.10.10.1, 006 DNS = 10.10.10.10, 015 Domain = lab.internal, activated. Deactivated the old 192.168.163.0 scope.
**Verified:** Scope Options shows 003 Router 10.10.10.1, 006 DNS Servers 10.10.10.10, 015 DNS Domain Name lab.internal.
**What could have happened:** WIN11-01 would have joined the new network, found no DHCP scope, and got a 169.254.x.x address ("no internet").
**Explain it to a user:** "I double-checked my work before connecting your PC and caught a missing setting, so you never saw a problem."
**Real-world lesson:** Confirm a change actually took effect before closing the ticket. Tickets closed without checking are a common cause of repeat calls from users.

---

### Issue #6: nslookup shows "Server: UnKnown"
**Date:** 2026-12-05
**Symptom:** On WIN11-01, `nslookup dc01` answered correctly (dc01.lab.internal = 10.10.10.10), but the first lines said `Server: UnKnown` / `Address: 10.10.10.10`.
**Investigation:** The answer itself is right, so DNS works. "UnKnown" is about the name of the DNS server, not the lookup. nslookup tries to turn the server's address (10.10.10.10) back into a name, and that needs a reverse lookup zone (PTR record). The DC01 forwarder screen also showed "Unable to resolve" for 10.10.10.1, which is the same cause.
**Root cause:** No reverse lookup zone exists for the new 10.10.10.x network.
**Fix:** Created an AD-integrated reverse lookup zone (10.10.10.in-addr.arpa) with secure dynamic updates. Ran `ipconfig /registerdns` on DC01, which added its own PTR record. Added pfSense by hand (A record `pfsense` = 10.10.10.1, with the PTR record created at the same time), because routers don't register themselves in Windows DNS.
**Verified:** `nslookup dc01` on WIN11-01 now shows `Server: DC01.lab.internal` instead of UnKnown.
**Explain it to a user:** "Everything works. This is just a missing label in our address book, and I'm adding it."
**Real-world lesson:** Not every odd-looking message is a fault. Separate "is it working?" from "is it fully tidy?" Reverse DNS matters for some tools (logs, mail servers, security tools show names instead of numbers).

---

## Module 0 result
WIN11-01 (10.10.10.100) gets DHCP and DNS from DC01 (10.10.10.10) and reaches the internet through pfSense (10.10.10.1).
All 4 layered tests passed: own IP, gateway ping, internal DNS, internet.

---

## Side attempt: Azure for Students

### Issue #7 (open): Azure subscription landed in my school's tenant
**Date:** 2026-12-05
**Symptom:** After activating Azure for Students through the GitHub Student Pack, the portal showed my school account and the directory "SENECA (seneca.onmicrosoft.com)" at the top right.
**Investigation:** The subscription was created inside the school's Microsoft Entra tenant, where I'm only a regular user.
**Root cause:** I signed in with my school account instead of a personal Microsoft account during activation.
**Impact:** In the school's tenant I can't create users, assign Entra roles or sync my lab's AD, which cloud identity work needs. The $100 credit itself is fine.
**Fix (planned):** Create my own Entra tenant (Entra ID > Manage tenants > Create), where I'll be Global Administrator, then move the subscription to it (Subscription > Change directory). If the school blocks either step, use the new tenant for identity work and keep the subscription only for the Azure VM part.
**Explain it to a user:** "Your account got set up under the wrong organization. I'll move it to the right one."
**Real-world lesson:** Always check which account and which tenant you're signed into before making changes, using the top-right corner of the portal. People with several work, school and personal accounts make this mistake all the time, and in a company it can mean changing the wrong organization's settings.

---

### Issue #8: "The username or password is incorrect" in the UAC prompt
**Date:** 2026-12-05
**Symptom:** On WIN11-01, logged in as the normal user `pshah`, I ran Command Prompt as administrator. The UAC box asked for `LAB\admin`, and my password was rejected even though I was sure it was right.
**Investigation:** The account Windows pre-filled was `LAB\admin`. The domain admin account I actually use on DC01 is `LAB\Administrator`, so either `LAB\admin` didn't exist or it had a different password. I stopped retrying so I wouldn't lock an account.
**Root cause:** Wrong username, not a wrong password.
**Fix:** Clicked "Use a different account" and signed in as `LAB\Administrator`. The elevated Command Prompt opened.
**Explain it to a user:** "Your password was fine. The box was asking about a different account, so I picked the right one."
**Real-world lesson:** For "my password doesn't work" calls, check the username and domain, Caps Lock and keyboard layout before resetting anything. Don't let a user keep retrying, because repeated failures can lock the account.

---

## Day 2

### Issue #9: Router lost its internet after the laptop slept ("No route to host")
**Date:** 2026-12-06
**Symptom:** After suspending the VMs overnight and resuming them, WIN11-01 got "Reply from 10.10.10.1: Destination host unreachable" when pinging microsoft.com, and DC01 couldn't resolve internet names ("could not find host microsoft.com"). I first blamed the IP conflict I'd just created for Drill 7.
**Investigation:** Tested from the router itself: pfSense console option 7, ping 8.8.8.8 gave "ping: sendto: No route to host", 100% loss. The WAN still showed its old address (192.168.163.128), but pfSense had no working path to the internet. That one failure explained both symptoms: pfSense was the one answering "unreachable", and DC01's DNS forwarder (pfSense) couldn't reach the internet.
**Root cause:** pfSense's WAN connection to VMware's NAT network went stale while the host laptop was suspended.
**Fix:** Rebooted pfSense (console option 5) so it requested a fresh WAN connection. Backup plan if that hadn't worked: restart the VMware NAT Service and VMware DHCP Service on the host PC, then reboot pfSense again.
**Verified:** pfSense ping 8.8.8.8 got 3/3 replies, 0% loss.
**Explain it to a user:** "Our internet router lost its connection overnight. I restarted it and the connection is back."
**Real-world lesson:** When several things break at once, test the shared piece first (router, internet line, DNS server). Also, two problems can overlap: I had a planned IP conflict and an unplanned router failure at the same time, and the router failure was the one causing the "unreachable" error.

---

### Issue #10: UAC rejected my admin login during the IP conflict
**Date:** 2026-12-06
**Symptom:** While fixing the Drill 7 conflict on WIN11-01, the UAC box rejected my admin password with "The username or password is incorrect."
**Investigation:** The username in the box was misspelled: `LAB\Adminstratior`. Also, WIN11-01 was using DC01's IP address, so it couldn't reach the domain controller to check a password at all.
**Root cause:** A typo in the username, plus the IP conflict cutting WIN11-01 off from the domain controller.
**Fix:** Re-entered the username correctly as `LAB\Administrator`. The planned fallback if the login was still blocked was to revert WIN11-01 to its last good snapshot (M0-Done, which uses DHCP).
**Real-world lesson:** Check the spelling of the username before anything else. And a network problem can stop you from fixing that same network problem remotely, which is why techs sometimes have to visit the PC or roll back to a known good state.

---

## Module 2: VPN

### Issue #11: WireGuard app wouldn't open for a normal user
**Date:** 2026-12-06
**Symptom:** After installing WireGuard on WIN11-01 while signed in as the standard domain user `pshah`, opening the app showed: "WireGuard is running, but the UI is only accessible from desktops of the Builtin Administrators group."
**Investigation:** The install itself had worked. The message says only members of the local Administrators group can open the WireGuard window.
**Root cause:** By design, WireGuard only lets administrators view and change VPN settings. `pshah` is a normal user.
**Fix:** Signed out and signed in as `LAB\Administrator` (domain admins are members of every domain PC's local Administrators group) to set up the tunnel.
**Explain it to a user:** "The VPN settings are locked to IT on purpose. I'll set it up for you so you only have to click Connect."
**Real-world lesson:** Don't give users admin rights just to use a VPN. IT pre-configures the tunnel, or enables WireGuard's limited operator mode so members of the Network Configuration Operators group can connect and disconnect without editing settings. Users get only the access they need.

---

### Issue #12: VPN stuck on "Sending handshake initiation" (hand-typed key)
**Date:** 2026-12-06
**Symptom:** With LabVPN active on the "remote" laptop (WIN11-01 moved to the outside network, 192.168.163.129), `ping 10.10.10.10` failed 100%. The WireGuard log repeated "Sending handshake initiation to peer 1 (192.168.163.128:51820)" and "Handshake did not complete after 5 seconds, retrying."
**Investigation:**
1. No handshake, so the two sides never connected. Possible causes: wrong address, a firewall, or mismatched keys.
2. The pfSense console still showed WAN = 192.168.163.128, matching the laptop's Endpoint. Address was fine.
3. On pfSense, `tcpdump -ni em0 udp port 51820` showed the laptop's packets arriving every 5 seconds (192.168.163.129 > 192.168.163.128.51820). The path and the WAN rule were fine.
4. `wg show` on pfSense: peer transfer "0 B received". WireGuard was silently ignoring the packets, which happens when the key doesn't match.
5. I had typed the laptop's 44-character public key into pfSense by hand, because copy-paste didn't work between the two Windows sessions I was switching between.
**Root cause:** A typo in the hand-typed public key, so pfSense didn't recognize the laptop.
**Fix:** Did everything in one session (LAB\Administrator) so copy-paste worked. Pasted the laptop's real public key into the pfSense peer, re-pasted pfSense's public key into the laptop's config, applied, and reconnected.
**Verified:** From the outside network with the VPN active: `ping 10.10.10.10` got 4 replies (TTL 127, one hop through pfSense), and `nslookup dc01` answered from DC01.lab.internal.
**Explain it to a user:** "Your laptop's VPN ID didn't match what our server expected, so it was being turned away. I updated it and you're connected."
**Real-world lesson:** Never type keys by hand. IT sends VPN settings as a config file or QR code, or pushes them with tools like Intune. To troubleshoot "VPN stuck connecting", check in order: is there a handshake, are packets arriving at the server (tcpdump), and does the server receive anything (`wg show`)? Packets arriving with 0 B received points to the keys.

---

## Module 3: GLPI server (Ubuntu)

### Issue #13: Ubuntu installer froze, and the server booted with no user account
**Date:** 2026-12-06
**Symptom:** The Ubuntu Server 26.04 installer sat on "copying metadata from /cdrom" for over an hour. After forcing a reset, the VM booted to `localhost login:` and my user `meet` gave "Login incorrect".
**Investigation:**
1. The hostname was `localhost` instead of the name I'd entered, and my user didn't exist. So the installer had finished the disk, kernel and bootloader, but froze before its last steps (setting the hostname and creating the user).
2. The VM had 2 GB RAM. The Ubuntu installer runs entirely in memory, and 2 GB is tight for 26.04.
3. On the reinstall, the VM booted from the half-installed disk instead of the ISO. The BIOS boot order already had CD-ROM first, so the ISO simply wasn't connected ("Connected" can only be ticked while the VM is running).
**Root cause:** Most likely the installer ran short of memory. A wrong VM clock (Issue #14) may also have stalled the security-update download at the end of the install.
**Fix:** Powered off, raised memory to 4 GB for the install, connected the ISO while the VM was in the BIOS screen, and reinstalled. The second install finished normally.
**Real-world lesson:** "Installer stuck" can mean it already did most of the work. Check the result (does it boot, can you log in?) before deciding what to redo. Give installers more resources than the minimum, and remember that boot order only helps if the boot media is actually connected.

---

### Issue #14: New server had the wrong date, a typo in its name, and a misleading IP on the welcome screen
**Date:** 2026-12-06
**Symptom:** After logging in, the welcome banner showed hostname `glpi011`, "IPv4 address for eth0: 10.10.10.2", and a system date of Aug 26 2026, more than three months behind.
**Investigation and fixes:**
1. Clock: `timedatectl` confirmed the wrong time. Turned on NTP (`sudo timedatectl set-ntp true`) and set the time zone (`sudo timedatectl set-timezone America/Toronto`). Result: correct local time, "System clock synchronized: yes". A clock this far off breaks HTTPS certificate checks, so package downloads would have failed.
2. Hostname: A typo in the installer. Fixed with `sudo hostnamectl set-hostname glpi01` and updated `/etc/hosts` with `sed` so `sudo` could still resolve the name.
3. IP: The netplan file (`/etc/netplan/00-installer-config.yaml`) already said 10.10.10.20/24, and `ip a` confirmed ens33 had 10.10.10.20. The banner was just cut off at the edge of the screen. Also lowercased the search domain (`Lab.internal` to `lab.internal`).
**Real-world lesson:** A summary screen can be truncated or out of date. Check the actual config and the live output (`ip a`, `timedatectl`) before changing anything. And always check the clock on a new server first, because a wrong time breaks HTTPS, updates, logins and log timestamps.

**Add-on to Issue #14 (disk):** The second Ubuntu install again gave the root volume only half the disk (`Usage of /: 50.2% of 11.21GB`). Extended it live with `sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv` (the first attempt failed on a typo, `ubuntu-ug`, and the error message pointed to it). Result: `df -h /` showed 23G size, 16G free, with no reboot or downtime.

---

### Issue #15: GLPI container stuck restarting ("Permission denied"), then "Update failed"
**Date:** 2026-12-06
**Symptom:** After `docker compose up -d`, the database container was healthy but `glpi-glpi-1` showed "Restarting (1)" in a loop.
**Investigation:**
1. `docker compose logs glpi --tail 30` repeated: "mkdir: cannot create directory '/var/glpi/config': Permission denied".
2. Docker had created the `storage/glpi` folder on the host as root, but GLPI runs as the web user www-data, so it couldn't write there.
3. After fixing the owner (`sudo chown -R 33:33 storage/glpi`, uid 33 = www-data), the container stayed up longer but the log said: "GLPI is installed, and auto-update is enabled. Starting update... version 'FILLED AT INSTALL'... Update failed." The earlier crash loop had left a half-finished install in the database.
**Root cause:** Wrong folder ownership crashed the first install halfway, and the half-built database then blocked every later start.
**Fix:** Clean start in the right order: `docker compose down`, deleted the half-built data (`sudo rm -rf storage`), created `storage/glpi` and gave it to uid 33 before starting, then `docker compose up -d`.
**Verified:** The log showed "GLPI is not installed... Starting installation", then GLPI's background tasks running every 60 seconds. The login page loaded at http://glpi from WIN11-01.
**Real-world lesson:** "Service keeps restarting" is diagnosed with the logs first. "Permission denied" on Linux is usually fixed with the right owner (`chown`), not by opening permissions to everyone (`chmod 777`). And when an install fails halfway, clean up the partial state before retrying.

---

## Side attempt: Microsoft cloud tenant

### Issue #16: Couldn't create my own Entra tenant (blocked by school policy, no free alternative)
**Date:** 2026-12-11
**Symptom:** Signed in to entra.microsoft.com with my school account (where my Azure for Students subscription lives) to create a new tenant. The admin center showed "You do not have access."
**Investigation:**
1. The block comes from the school's tenant policy: students can't open the Entra admin center or create tenants. Nothing on my side (VMs, browser) can or should change that.
2. Checked free routes to a new tenant: a new Azure free account, the Microsoft 365 trial and the Entra P2 trial all need a credit card.
3. Tried the Microsoft 365 Developer Program (free sandbox tenant). The dashboard said: "You don't currently qualify for a Microsoft 365 Developer Program sandbox subscription."
4. Tried re-opening the GitHub Student Pack Azure offer with my personal Microsoft account in a private window. The portal still only listed the Seneca directory, and signing in with the personal account gave: "Selected user account does not exist in tenant 'Microsoft Services'... needs to be added as an external user." The personal account has no Azure directory of its own, and creating one needs a paid sign-up.
**Root cause:** No admin rights in the school tenant, and no free, card-free way to get a separate tenant.
**Decision:** Changed plan instead of trying to get around the school's security controls:
- Hands-on Entra identity skills (users, groups, roles, MFA, password reset) through Microsoft Applied Skills, which provides a real Entra tenant inside its assessment lab and gives a Microsoft-verified credential.
- Azure basics (budget alert, resource group, access control) in my student subscription.
- Entra Connect sync and the offboarding test documented as a designed next step, ready to run when a tenant is available.
**Real-world lesson:** Admin portals and tenant creation are restricted on purpose (least privilege). When you don't have the access you need, use an approved route or escalate. Never bypass a security control.
