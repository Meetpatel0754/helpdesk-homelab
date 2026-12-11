# Module 5: Help desk ticketing with GLPI

**Goal:** run a real service desk for the lab: staff sign in with their Windows accounts, report problems as tickets, and IT works them with priorities, SLAs, escalation and automatic asset records.

## The setup

| Part | Detail |
|---|---|
| Server | GLPI01, Ubuntu Server 26.04 LTS, 10.10.10.20, DNS name `glpi` |
| App | GLPI (official `glpi/glpi` image) + MySQL 8.4 in Docker Compose |
| Sign-in | LDAP to Active Directory (DC01) using a least-privilege service account, `svc-glpi` |
| Users | 5 employees imported from AD (akhan, lramirez, mchen, pshah, sthompson) |
| Teams | Help Desk I (Tier 1) and Help Desk II (Tier 2) |
| SLA | Help Desk SLA: resolve in 4 hours, escalate to Help Desk II 1 hour before the deadline |
| Inventory | GLPI Agent on WIN11-01 reporting hardware, OS and software |

## What I did

### Server
1. Built the Ubuntu VM with a static IP, OpenSSH and the full disk, and managed it over SSH from WIN11-01.
2. Fixed a frozen installer (more memory), a clock three months off (enabled NTP), a hostname typo, and a root volume using only half the disk (extended LVM online).
3. Installed Docker and started GLPI and MySQL with Docker Compose. Fixed a crash loop from wrong folder ownership and a half-finished install (see the troubleshooting log).
4. Locked the default accounts (post-only, tech, normal) and changed the admin password.

### Active Directory integration
5. Created `svc-glpi` in AD: a normal user, password never expires, no admin rights.
6. Added the LDAP directory in GLPI (server 10.10.10.10:389, base DN DC=lab,DC=internal, login field samaccountname). All 5 connection tests passed.
7. Imported the 5 employees. Service and admin accounts were left out on purpose.

### Service desk
8. Created the Help Desk I and Help Desk II groups.
9. Built an SLA: time to resolve 4 hours, with an escalation level that adds Help Desk II 1 hour before the deadline.

### Tickets
10. As Priya (Self-Service view, no admin menus):
    - **Incident:** "VPN connects but the shared drive won't open" (urgency High)
    - **Service request:** "I forgot my password" (urgency Medium)
11. As the technician:
    - Assigned both to Help Desk I and set the resolve deadline.
    - Ticket 1: asked a follow-up question, added a private L1 note with what I'd checked, escalated to Help Desk II, added the solution (VPN profile missing DNS), closed. Resolved in about 19 minutes.
    - Ticket 2: documented identity verification before the reset, added the solution (unlock and reset with change at next logon), closed. Resolved in about 22 minutes.

### Asset inventory
12. Enabled inventory in GLPI and installed GLPI Agent 1.21 on WIN11-01 pointing at `http://glpi/`.
13. WIN11-01 appeared under Assets > Computers with manufacturer, model, serial number, OS and CPU, with nothing typed by hand.

## Decisions worth knowing

- **Service account, not domain admin**, for the LDAP bind. If GLPI were compromised, the attacker would only get a read-only account.
- **Incident vs service request.** Broken things are incidents with tighter targets. Routine needs (password reset, new account) are requests.
- **Identity check before any password reset.** Help desks are a social engineering target.
- **Private notes vs solutions.** Tech-to-tech notes stay private. The solution is written for the user and future techs.
- **Inventory authentication set to None for this isolated lab.** In production I'd use OAuth client credentials so only approved agents can submit inventory.

## Known limitation

The SLA picker (flag icon) didn't respond in this GLPI build, so ticket 1's deadline was entered by hand. The deadline timer works that way, but the automatic escalation only fires when the SLA itself is attached. I escalated ticket 1 manually, and the escalation rule is configured and shown in the screenshots.

## Problems I hit

From the [troubleshooting log](../troubleshooting-log.md):

- #13 Ubuntu installer froze and the server booted with no user account
- #14 Wrong clock, hostname typo, misleading welcome banner, half-size disk
- #15 GLPI container crash loop ("Permission denied"), then "Update failed" from a half-built database

## Real-world use

This is the day-to-day of a help desk: every call becomes a ticket, it gets an owner and a deadline, it's escalated with notes when needed, and it's closed with a solution the next tech can search. Asset records answer "what does this user have?" before you ask them.

## Skills

GLPI service desk · incident management · service requests · ITIL priority (impact x urgency) · SLAs and escalation · ticket documentation · LDAP / Active Directory integration · service accounts and least privilege · IT asset management · GLPI Agent · Ubuntu Server · SSH · Docker and Docker Compose · Linux troubleshooting (logs, permissions, LVM, NTP)

## Screenshots

![12-ldap-test](12-ldap-test.png)

![13-users-imported](13-users-imported.png)

![14-groups](14-groups.png)

![15-sla](15-sla.png)

![16a-priya-tickets](16a-priya-tickets.png)

![16-ticket-queue](16-ticket-queue.png)

![16b-ticket1-timeline](16b-ticket1-timeline.png)

![16c-ticket2](16c-ticket2.png)

![17-inventory](17-inventory.png)
