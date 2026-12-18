# Day 1 — Implement and Manage User Identities (Microsoft Entra ID)

Hands-on identity and access management labs in my own Microsoft Entra ID test tenant, built while preparing for the **Microsoft SC-300: Identity and Access Administrator** exam.

> **Lab environment:** personal, non-production Entra ID tenant used only for training.
> No work, client, or production systems were involved. Tenant IDs, object IDs, and full usernames are redacted in all screenshots.

---

## Skills demonstrated

| Area | What I did |
|---|---|
| Delegated administration | Scoped a built-in admin role to an administrative unit instead of the whole tenant |
| Least privilege | Separated the configuring admin, the scoped helpdesk admin, and the emergency Global Admin |
| Identity lifecycle | Created, updated, disabled, and re-enabled a user; managed group membership and ownership |
| External identities | Invited and verified a B2B guest without granting admin roles |
| Hybrid identity | Built AD DS on Azure VMs and synchronized scoped identities to Entra ID with Cloud Sync |
| Verification | Confirmed every change from two independent views (object view and principal view) |

## Environment

| Item | Value |
|---|---|
| Tenant | Personal Entra ID test tenant (`<tenant>.onmicrosoft.com`) |
| Licensing | Microsoft Entra ID P2 (trial), assigned only to the test helpdesk account |
| Configuring admin | `SC300-Lab-Admin` — Privileged Role Administrator only (no Global Admin) |
| Test participant | `SC300-Lab-Helpdesk` — Member, P2 licensed, no tenant-wide admin roles |
| Emergency access | Separate cloud-only Global Administrator with MFA, used only for billing/licensing |
| Azure | One subscription, resource group `rg-sc300-lab`, monthly budget with 50/80/100% alerts |

**Tenant prep (Day 0):** before the labs I reviewed the existing directory, removed three stale accounts from earlier labs (including an unused break-glass admin with no recoverable credentials), confirmed my own Global Administrator assignment *before* deleting anything, and removed leftover Azure resource groups.

---

## Lab 1 — Tenant configuration and scoped role delegation

### Objective
Delegate the **Helpdesk Administrator** role to a test admin so it applies **only** to an administrative unit (AU), not the whole tenant.

### Why it matters
Tenant-wide helpdesk rights let a support account reset passwords for almost anyone. Scoping the role to an AU limits blast radius — a core least-privilege pattern for regional or departmental IT teams.

### What I configured
1. Signed in as the configuring admin and confirmed the tenant by **Tenant ID** (not just the display name).
2. Reviewed tenant properties read-only — no changes saved.
3. Verified the configuring account holds an **active, direct** Privileged Role Administrator assignment.
4. Reviewed the Helpdesk Administrator role's permissions before delegating it.
5. Created administrative unit **`SC300-Lab-IT`** (restricted management: No, membership: Assigned).
6. Opened Helpdesk Administrator **from inside the AU** and assigned it to `SC300-Lab-Helpdesk`.

### Validation
| Check | Expected | Result |
|---|---|---|
| AU exists once, ordinary management, Assigned membership | Pass | `<pass/fail>` |
| AU view: Helpdesk Administrator → user, Scope = *This resource* | Pass | `<pass/fail>` |
| User view: Assigned roles = Helpdesk Administrator → **SC300-Lab-IT** → Direct → Built-in | Pass | `<pass/fail>` |
| Test user has no conflicting tenant-wide admin roles | Pass | `<pass/fail>` |
| Test user's P2 license active | Pass | `<pass/fail>` |
| No unrelated users or roles changed | Pass | `<pass/fail>` |

### Evidence
![Helpdesk Administrator role permissions](https://github.com/user-attachments/assets/54992e47-2371-4b60-867c-6fa1355e9d19)
*Figure 1: Helpdesk Administrator is a privileged role that can reset passwords and invalidate refresh tokens for non-admin users only.*

<img width="794" alt="SC300-Lab-IT administrative unit" src="https://github.com/user-attachments/assets/8a3fd94e-40c5-45a7-a84d-f39e0a19842c" />

*Figure 2: Created the SC300-Lab-IT administrative unit with ordinary (non-restricted) management and assigned membership. It defines the scope for delegated helpdesk rights.*

<img width="795" height="173" alt="image" src="https://github.com/user-attachments/assets/cf030a6e-5937-4b07-8295-64d8b57c9a90" />

*Figure 3: Assigned Helpdesk Administrator from inside SC300-Lab-IT. Scope "This resource" confirms the role applies only to the administrative unit, not the whole tenant.*

<img width="801" height="205" alt="image" src="https://github.com/user-attachments/assets/2b289275-da1d-4cf6-aa01-283c9e1e05ca" />


*Figure 4: From the user's side, SC300-Lab-Helpdesk holds Helpdesk Administrator with Resource name SC300-Lab-IT (Direct, Built-in), which confirms the AU-scoped assignment independently.*

### In production I would
- Assign scoped admin roles through **PIM as eligible**, with approval and time limits, rather than permanent direct assignments.
- Use **restricted management AUs** for sensitive accounts (executives, other admins).
- Populate AUs with **dynamic membership rules** (e.g., by department) instead of manual membership.
- Review AU-scoped assignments on a regular **access review** schedule.

### Key takeaway
`<The same admin role can be safe or risky depending on **who it applies to**. Instead of letting the helpdesk account reset passwords for everyone in the company, I limited it to a small group (the SC300-Lab-IT administrative unit). I confirmed this by checking the role's "Resource name": it showed **SC300-Lab-IT** instead of **Directory** (the whole tenant). The group is empty for now, so this lab proves the limit is set up correctly, not that a password reset works.>`

**Control mapping:** NIST 800-53 AC-2 (Account Management), AC-5 (Separation of Duties), AC-6 (Least Privilege)

---

## Lab 2 — Users and groups lifecycle

### Objective
Manage the lifecycle of an ordinary user and practice group membership vs. ownership.

### What I configured
1. Created security group **`SC300-Lab-Access`** (Assigned membership, role-assignable: off) with `SC300-Lab-Helpdesk` as its only member.
2. Added a group **owner** separately and verified that membership and ownership are different relationships.
3. Created standard Member user **`SC300-Lab-User01`** with no admin roles.
4. **Disabled** and then **re-enabled** the account to practice the leaver/return workflow.
5. Created comparison group **`SC300-Lab-Users`** with `SC300-Lab-User01` as its only member.

### Validation
| Check | Result |
|---|---|
| `SC300-Lab-Access`: Security / Assigned / Cloud, exactly one direct member | `<pass/fail>` |
| Owner listed separately from members | `<pass/fail>` |
| `SC300-Lab-User01` created as Member with no admin roles | `<pass/fail>` |
| Account disabled, sign-in blocked, then re-enabled | `<pass/fail>` |
| `SC300-Lab-Users`: exactly one direct member | `<pass/fail>` |

### Evidence
<img width="701" height="208" alt="image" src="https://github.com/user-attachments/assets/2e81eeee-08f3-4084-a4c1-8de61bbe2eca" />

*Figure 5: SC300-Lab-Access is a cloud security group with assigned membership. SC300-Lab-Helpdesk is its only direct member, which grants access through the group but not the right to manage it.*

<img width="805" height="178" alt="image" src="https://github.com/user-attachments/assets/0dda7997-01ec-4a4c-87e2-3d81ef7b1abe" />

*Figure 6: SC300-Lab-Helpdesk was added as the group's owner. That lets it manage this one group's membership without any tenant-wide admin role.*

<img width="698" height="389" alt="image" src="https://github.com/user-attachments/assets/fcaddea3-4bda-430c-8d5c-b13aaa321430" />

*Figure 7: Disabled SC300-Lab-User01 to simulate an employee leaving. The account is blocked from signing in but not deleted, so it can be restored if needed. I then re-enabled it.*


### In production I would
- Drive joiner/mover/leaver through **HR-driven provisioning** and lifecycle workflows instead of manual creation.
- Use **dynamic groups** for attribute-based membership and keep role-assignable groups tightly controlled.
- On termination: disable sign-in, **revoke sessions**, remove licenses and access, then delete after a retention period.

### Key takeaway
`<Being a **member** of a group gives you its access; being an **owner** lets you manage who's in it. Those are two different things. When someone leaves, **disabling** their account blocks sign-in right away but keeps the account so it can be restored. **Deleting** is a later step. I also gave my admin account extra rights only for the time I needed them, then removed them.>`

**Control mapping:** NIST 800-53 AC-2 (Account Management), PS-4 (Personnel Termination), PS-5 (Personnel Transfer)

---

## Lab 3 — External identities (B2B guest)

### Objective
Invite an external user as a B2B guest and confirm they receive no privileged access by default.

### What I configured
1. Invited a separate mailbox I own as guest **`SC300-Lab-Guest01`**.
2. Redeemed the invitation privately from the external account.
3. Verified the guest's **User type = Guest**, invitation state = Accepted, and no admin roles.
4. Reviewed (without changing) the tenant's external collaboration settings.

### Validation
| Check | Result |
|---|---|
| Guest object shows User type Guest | `<pass/fail>` |
| Invitation state Accepted | `<pass/fail>` |
| No directory roles or unplanned app access | `<pass/fail>` |
| External collaboration settings unchanged | `<pass/fail>` |

### Evidence
<img width="732" height="461" alt="image" src="https://github.com/user-attachments/assets/75cb1b4c-4533-46ae-9a15-a0b9339bbcd1" />

*Figure 9: SC300-Lab-Guest01 accepted the B2B invitation. It's a Guest with no groups, apps, roles, or licenses, so it has no access to anything until it's explicitly granted.*

### In production I would
- Restrict who can invite guests and **limit allowed domains**.
- Require **MFA for guests** through Conditional Access.
- Run recurring **access reviews** on guest accounts and remove inactive guests.

### Key takeaway
`<A guest is an outside person who signs in with their own email but shows up in my directory. By default the guest got **nothing**: no apps, groups, or roles. Access has to be granted on purpose. My tenant's defaults are wide open (anyone can invite, to any domain), so in a real company I'd limit who can invite guests, restrict which domains they can come from, and review guest accounts regularly.>`

**Control mapping:** NIST 800-53 AC-2 (Account Management), AC-20 (Use of External Systems), IA-8 (Identification and Authentication — Non-Organizational Users)

---

## Lab 4 — Hybrid identity: AD DS on Azure + Entra Cloud Sync

### Objective
Build a small on-premises-style Active Directory in Azure, sync a **scoped** set of identities to Entra ID with Cloud Sync, and hybrid-join a domain member server.

### Why it matters
Most companies still run on-premises Active Directory alongside the cloud. Hybrid identity lets users keep one identity across both, but syncing everything is risky. Scoping sync to a single OU means only identities that need cloud access ever leave AD.

### Architecture
```
Azure subscription (rg-sc300-lab, East US 2)
└── SC300-Lab-VNet 10.30.0.0/16
    └── SC300-Lab-Subnet 10.30.1.0/24
        ├── sc300-dc01      Windows Server 2022 — AD DS + DNS (SC300.test), static 10.30.1.4
        └── sc300-member01  Windows Server 2022 — domain member + Entra hybrid-joined
No public IPs · browser access via Azure Bastion (Developer) · auto-shutdown on both VMs
                  │
     Entra Cloud Sync agent (on DC) ──► Microsoft Entra ID tenant
     scope: SC300-Lab-Sync OU only
```

### Licensing decision
The course uses a Windows 11 client VM. Microsoft requires Windows 11 multitenant hosting rights (for example, Windows Enterprise E3/E5 or Microsoft 365 E3/E5 per user) to run Windows 11 in Azure, and my pay-as-you-go subscription doesn't include them. Instead of ticking the license attestation box, I used **Windows Server 2022 Datacenter (Desktop Experience)** as the member machine. Its license is included in the VM price, and Microsoft supports hybrid join for Windows Server 2016–2022 (but not on a domain controller), so the lab outcome is the same.

### What I configured
1. Checked regional and VM-family **vCPU quota** before deploying.
2. Built a private VNet and two VMs with **no public IPs**, Standard SSD disks, and nightly **auto-shutdown**.
3. Connected through **Azure Bastion (Developer tier)** instead of exposing RDP to the internet.
4. Reserved the DC's IP as **static** in Azure so DNS for the domain stays stable.
5. Promoted the server to a domain controller for a new forest and added my tenant's UPN suffix.
6. Created a dedicated **sync OU** with a test user and group inside it.
7. Installed the Entra provisioning agent after **verifying its version and Microsoft signature**.
8. Configured **Cloud Sync scoped to the sync OU only**.
9. Domain-joined the member server, configured hybrid join, and confirmed device state.
10. Deallocated both VMs and checked costs.

### Validation
| Check | Result |
|---|---|
| Both regions/family quotas had ≥ 4 free vCPUs | `<pass/fail>` |
| No public IPs or public inbound ports on either VM | `<pass/fail>` |
| Auto-shutdown saved and read back on both VMs | `<pass/fail>` |
| Synced test user appears in Entra with source = Windows Server AD | `<pass/fail>` |
| Objects outside the sync OU **not** synced | `<pass/fail>` |
| `dsregcmd /status` on member server: DomainJoined YES, AzureAdJoined YES, AzureAdPrt YES | `<pass/fail>` |
| Both VMs **Stopped (deallocated)** after each session | `<pass/fail>` |
| Spend within monthly budget | `<pass/fail>` |

### Evidence
<img width="742" height="235" alt="Quota check" src="https://github.com/user-attachments/assets/1c704993-d8d1-443c-b903-68a3d1a21d6e" />

*Figure 1: Confirmed East US 2 had enough free vCPUs in both the regional and DASv4 family quotas before deploying two 2-vCPU VMs.*

<img width="904" height="368" alt="image" src="https://github.com/user-attachments/assets/4ffd05f9-0775-4a1f-8c9d-68e5715b84af" />

*Figure 2: Granted SC300-Lab-Admin only Virtual Machine Contributor and Network Contributor, scoped to the lab resource group rather than the whole subscription. Both are removed after the lab.*

![Cloud Sync configuration scoped to OU](screenshots/day-01/lab-04/03-cloud-sync-scope.png)

*Figure 3: Cloud Sync scoped to the SC300-Lab-Sync OU only, so nothing else in Active Directory reaches Entra ID.*

![Synced user in Entra](screenshots/day-01/lab-04/04-synced-user.png)

*Figure 4: The test user created in AD appears in Entra ID with its source shown as Windows Server AD.*

![dsregcmd hybrid join status](screenshots/day-01/lab-04/05-dsregcmd-status.png)

*Figure 5: `dsregcmd /status` on the member server shows it is joined to both the AD domain and Entra ID, with a Primary Refresh Token.*

![VMs deallocated](screenshots/day-01/lab-04/06-vms-deallocated.png)

*Figure 6: Both VMs stopped (deallocated) at the end of the session to stop compute charges.*

### Temporary role log (least privilege)
| Role | Scope | Assigned by | Removed after lab |
|---|---|---|---|
| Virtual Machine Contributor | rg-sc300-lab | Global Admin | `<yes/no>` |
| Network Contributor | rg-sc300-lab | Global Admin | `<yes/no>` |
| Hybrid Identity Administrator | Directory | Global Admin | `<yes/no>` |

### Cost
| Item | Estimate |
|---|---|
| Two Standard_D2as_v4 Windows Server VMs | ~`<$/hour>` while running |
| Two 128 GiB Standard SSD disks | ~`<$/month>` even when stopped |
| Azure Bastion Developer | Free tier |
| Actual spend for the lab | `<$>` |

### In production I would
- Run **at least two provisioning agents** for high availability.
- Protect domain controllers as **Tier 0** assets with restricted admin paths.
- Use **password hash sync** as a resilience fallback and monitor sync health and provisioning logs.
- Use **filtering by OU or group** so only identities that need cloud access are synchronized.
- Put VMs behind a NAT gateway or firewall instead of relying on default outbound access.

### Key takeaway
`<what surprised me, what I'd do differently, cost lessons>`

**Control mapping:** NIST 800-53 AC-2 (Account Management), IA-2 (Identification and Authentication), CM-7 (Least Functionality), SC-7 (Boundary Protection)

---

## Security and privacy notes
- No passwords, MFA codes, tokens, or recovery codes appear anywhere in this repository.
- Tenant IDs, object IDs, request IDs, IP addresses, and full UPNs are redacted in screenshots.
- Step-by-step instructions came from a paid course and are summarized in my own words, not reproduced.

## References
- [SC-300 exam study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/sc-300)
- [Microsoft Entra Cloud Sync](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/what-is-cloud-sync)
- [Microsoft Entra hybrid joined devices](https://learn.microsoft.com/entra/identity/devices/concept-hybrid-join)
- [Plan your Microsoft Entra hybrid join implementation](https://learn.microsoft.com/entra/identity/devices/hybrid-join-plan)
- [How to deploy Windows 11 on Azure (multitenant hosting rights)](https://learn.microsoft.com/azure/virtual-machines/windows/windows-desktop-multitenant-hosting-deployment)
