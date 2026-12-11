# Module 3: Microsoft cloud identity (planned, blocked by tenant permissions)

**Goal:** connect the on-premises domain to Microsoft Entra ID, so one account works in the office and in the cloud, and prove that disabling a user once blocks them everywhere.

## What happened

My only Azure access is an Azure for Students subscription inside my school's Entra tenant, where I'm a regular student.

| Attempt | Result |
|---|---|
| Create my own tenant from the Entra admin center | "You do not have access" (school policy blocks the admin center and tenant creation) |
| Microsoft 365 Developer Program sandbox (free tenant) | "You don't currently qualify for a sandbox subscription" |
| Re-activate the student offer with a personal Microsoft account | The personal account has no Azure directory; creating one needs a paid sign-up |
| Azure free account, Microsoft 365 or Entra P2 trial | All require a credit card |

I didn't try to work around the school's controls. Full write-up: [troubleshooting log, Issue #16](../troubleshooting-log.md).

## The design, ready to run when a tenant is available

1. **Tenant:** create a workforce tenant and a cloud-only Global Administrator (needed by Entra Connect; a guest account won't work).
2. **Least privilege:** give a help desk user the Helpdesk Administrator role, then check that they can reset a normal user's password but not an admin's.
3. **MFA:** turn on security defaults and register Microsoft Authenticator.
4. **Hybrid identity:** install Microsoft Entra Connect Sync on DC01 (express settings, password hash sync) and run `Start-ADSyncSyncCycle -PolicyType Delta`. AD users appear in Entra ID as synced from on-premises.
5. **Offboarding test:** disable a user in AD, sync, and confirm cloud sign-in is refused. Then re-enable.

## How I'm covering the skills instead

- **Microsoft Applied Skills: "Get started with identities and access using Microsoft Entra."** It provides a real Entra tenant inside its hands-on assessment (users, groups, roles, MFA, self-service password reset, Conditional Access) and gives a Microsoft-verified credential. One learning module is already complete.
- **Azure subscription work** I can do as Owner (servers, backup, monitoring, cost control) is planned as a separate lab.

## Real-world use

Admin portals and tenant creation are locked down on purpose. Running into that from the user's side, documenting it, and choosing an approved route is the same thing an IT support tech does when they don't have the access a task needs.

## Skills

Microsoft Entra ID concepts (tenants, roles, hybrid identity, Entra Connect, offboarding) · least privilege · recognizing policy blocks · escalation and alternative planning

## Screenshots

![01-entra-no-access](01-entra-no-access.png)

![02-devprogram-not-eligible](02-devprogram-not-eligible.png)

![03-personal-account-no-tenant](03-personal-account-no-tenant.png)
