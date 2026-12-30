# SAG Active Directory Consolidation Framework (SADCF)

*A tool-agnostic framework for consolidating Active Directory domains and forests.*

SADCF is a tool-agnostic framework from [SAG Business Group](https://www.sagbusinessgroup.com) for consolidating Active Directory domains and forests, including collapsing domains, migrating between forests, merging environments after an acquisition and separating a divested business. It organizes the work into six consolidation models, eight stages with evidence gates, a thirteen-check computer migration runbook, four offsite user patterns, and 45 patterns across 10 domains.

SADCF comes from SAG's practitioner experience with Active Directory migrations, including field notes on computer migration, user migration and merging, and offsite user challenges. It complements vendor documentation and migration-tool guidance and does not replace it. For consolidation into Microsoft Entra ID instead of another domain, see [SDTF](https://github.com/SAGBusinessGroup/SDTF). SADCF is also a companion to [SIAF](https://github.com/SAGBusinessGroup/SIAF).

**Version:** 1.0 | **Maintained by:** SAG Business Group | **Edition in this repository:** SADCF Free

## Contents

- [Highlights](#highlights)
- [What is in SADCF Free](#what-is-in-sadcf-free)
- [Getting started](#getting-started)
- [Core principles](#core-principles)
- [Six consolidation models](#six-consolidation-models)
- [Stages and evidence gates](#stages-and-evidence-gates)
- [Computer migration runbook](#computer-migration-runbook)
- [Offsite and VPN users](#offsite-and-vpn-users)
- [Pattern catalog](#pattern-catalog)
- [SADCF Free and SADCF Pro](#sadcf-free-and-sadcf-pro)
- [License](#license)
- [How to cite](#how-to-cite)
- [Feedback and contributing](#feedback-and-contributing)
- [About SAG Business Group](#about-sag-business-group)

## Highlights

- Chooses a consolidation model first, from collapse, migrate, merge, separate, coexist and hand off.
- Treats trusts, SID history, SID filtering and name resolution as a designed coexistence state.
- Applies thirteen computer readiness checks whichever migration tool is used.
- Gives every offsite user a specific option, because cached credentials clear when domain membership changes.
- Ends each stage with an evidence gate and requires a tested rollback.
- Removes SID history, trusts and the source domain only after telemetry shows no remaining use.

![45 patterns across 10 domains](docs/images/sadcf-5-domains.png)

## What is in SADCF Free

- **Consolidation register workbook** (`SADCF-Consolidation-Register.xlsx`): a domain register, a computer readiness sheet with the thirteen checks and a readiness formula, offsite user options, a wave tracker, a gate checklist, a summary and a pattern index.
- **Pattern index with summaries** for all 45 patterns, listed below.
- This documentation of the models and terms.

Detailed pattern designs, validation gates, evidence-based assessment and customer-specific deliverables are part of SADCF Pro. See [SADCF Free and SADCF Pro](#sadcf-free-and-sadcf-pro).

## Getting started

1. Open `SADCF-Consolidation-Register.xlsx` and read the Instructions sheet.
2. Record each source and target domain on the Domain_Register sheet and choose a consolidation model.
3. List computers on the Computer_Readiness sheet and record each of the thirteen checks.
4. For offsite users, choose an offsite option. An offsite computer without an option shows Blocked.
5. After migration, record the default domain reset and the profile result.
6. Use Wave_Tracker and Gate_Checklist to manage waves, and Summary to review progress.

## Core principles

- **Decide the model before the tool.** Choose collapse, migrate, merge, separate, coexist or hand off first. The tool follows the model, not the other way around.
- **Tool-agnostic preparation.** The readiness checks, sequencing and validation apply whichever migration tool is used.
- **Coexistence is a designed state.** Trusts, SID history, SID filtering and name resolution are designed and tested, and they are removed on a plan.
- **No computer migrates until it is ready.** Each computer passes the thirteen readiness checks, or has a recorded exception.
- **Offsite users get their own plan.** Users who rely on cached credentials need a specific pattern, chosen before their computer is touched.
- **Keep access, then clean up.** Preserve access during migration with SID history, then remove it once nothing references the old identities.
- **Evidence before decommission.** Trusts, SID history and the source domain are removed only after telemetry shows no remaining use.

## Six consolidation models

![Six consolidation models](docs/images/sadcf-1-consolidation-models.png)

| Model | Meaning | Use when |
|---|---|---|
| Collapse | Merge a domain into another domain in the same forest | Objects stay within one forest boundary |
| Migrate | Move users, groups, computers and resources from a source forest to a target forest | Separate forests with a coexistence period |
| Merge | Combine environments after a merger or acquisition, often several forests | Overlapping names, policies and applications |
| Separate | Carve a divested business out into its own directory | Divestiture or spin-off |
| Coexist | Keep both environments with trusts and controlled access | Migration is not yet justified |
| Hand off | Move the target state to a cloud-first design | Consolidating into the cloud, not into another domain |

## Stages and evidence gates

![Consolidation stages with evidence gates](docs/images/sadcf-2-stages-gates.png)

| Stage | Gate |
|---|---|
| 1. Discover | Inventory and dependencies evidenced |
| 2. Decide | Model chosen and approved |
| 3. Design | Target, waves and rollback designed |
| 4. Prepare | Trusts, name resolution and permissions verified |
| 5. Pilot | Pilot group passes acceptance |
| 6. Migrate | Each wave passes its gate |
| 7. Validate | Access, profiles and applications verified |
| 8. Retire | SID history, trusts and source removed |

## Computer migration runbook

A computer is ready only when every check passes or is not applicable. The checks apply whichever migration tool is used.

![Computer migration runbook](docs/images/sadcf-3-computer-runbook.png)

| ID | Check | What to confirm | Phase |
|---|---|---|---|
| CR1 | Admin share access | Migration service account can reach Admin$ or C$ | PreMig1 |
| CR2 | Network reachability | Computer answers from the migration console at the correct IP address. ICMP may be disabled, and bad WINS or name resolution can return the wrong address | PreMig1 |
| CR3 | Pre-migration restart | Computer restarted so profiles are not locked and users are not logged on | PreMig2 |
| CR4 | Name resolution | NetBIOS and FQDN names resolve; DNS suffix search order list contains all domain names | Readiness |
| CR5 | Local administrator access | Migration account has local admin rights, for example through a Restricted Groups GPO or a script | Readiness |
| CR6 | Remote Registry service | Running; required when domain membership changes | Readiness |
| CR7 | Server service | Running | Readiness |
| CR8 | Workstation service | Running | Readiness |
| CR9 | Netlogon service | Running | Readiness |
| CR10 | File and Print | Enabled in the TCP/IP properties of the workstation | Readiness |
| CR11 | Firewall | Disabled during migration if possible, otherwise an exception rule exists | Readiness |
| CR12 | Wireless and extra NICs | Second NIC and wireless disabled before migration | Readiness |
| CR13 | Power management | Disabled so the computer does not shut down during migration | Readiness |

### After migration

- **Default domain reset (PostMig1).** Tools do not always update the default domain, so reset it after migration.
- **Workstation profile migration.** After the resource update and re-ACL, some users receive a new profile, for example because the old one is corrupt or locked. Reassign the old profile to the migrated user.

## Offsite and VPN users

Offsite users usually sign in with cached credentials. Those credentials are cleared when domain membership changes, so the user cannot sign in after the computer is migrated. Moving a computer to a workgroup does not clear them. Approaches that try to cache the target credentials beforehand, such as a runas command, a scheduled job or a custom service, did not preserve them in lab testing. SADCF therefore requires a specific option for every offsite user.

![Offsite and VPN users](docs/images/sadcf-4-offsite-users.png)

| Option | Description | Requires |
|---|---|---|
| Pre-logon VPN | The VPN client can connect before the domain login, for example a 'log on using dial-up connection' option | VPN software supports pre-logon connection and it is enabled |
| Local account bridge | The user can sign in locally, connect the VPN and authenticate to a resource with the target account to cache credentials | A local account is provided and the VPN is configured for all profiles, including local profiles |
| Tool-supported migration | The migration tool provides VPN user migration | Tool capability confirmed; ADMT does not provide it |
| In-office migration | The user can come into the office during the migration | Schedule and support coverage |

## Pattern catalog

SADCF organizes 45 patterns into 10 domains. Each pattern names a business risk, a proposed design, prerequisites, an accountable owner and a validation gate. SADCF Free lists each pattern with a summary. Full designs and validation gates are part of SADCF Pro.

### DSC: Discovery and due diligence

Establish what exists in each forest and domain, and what depends on it, before any model is chosen.

- **DSC1** Forest, domain and trust inventory. Document forests, domains, functional levels, trusts and naming for source and target.
- **DSC2** Object and hygiene inventory. Count users, groups, computers and servers, and flag stale, duplicate and orphaned objects.
- **DSC3** Application and service dependency discovery. Find applications and services that depend on domain names, SIDs, groups or service accounts.
- **DSC4** Policy and infrastructure inventory. Inventory Group Policy, DNS, legacy name resolution and supporting services in each domain.
- **DSC5** Migration history and SID history baseline. Record earlier migrations, existing SID history and ADMT-era artifacts.

### MDL: Model and design

Choose the consolidation model and design the target.

- **MDL1** Consolidation model decision. Choose collapse, migrate, merge, separate, coexist or hand off, with a recorded reason.
- **MDL2** Target structure and naming. Design the target domain, naming and conflict-resolution rules.
- **MDL3** Delegation and OU design. Define administrative boundaries and the target OU structure.
- **MDL4** Policy rationalization. Decide which policies move, merge or retire, and resolve conflicts.
- **MDL5** Wave and sequence design. Group users, groups, resources, computers and applications into ordered waves.

### TRU: Trust and coexistence

Keep both environments working while objects move.

- **TRU1** Trust design. Design the trusts needed for coexistence and migration, and plan their removal.
- **TRU2** SID filtering and SID history strategy. Decide how SID history is used and how SID filtering interacts with it, including access-denied failures.
- **TRU3** Name resolution. Make NetBIOS and FQDN resolution work in both directions, including a DNS suffix search order list covering all domains and legacy WINS remnants.
- **TRU4** Cross-domain resource access. Keep resources reachable by migrated and not-yet-migrated users during coexistence.
- **TRU5** Coexistence with SSO and provisioning. Align single sign-on and HR-driven provisioning that pre-create target accounts.

### IDM: Identity migration

Move users, groups and service accounts without breaking access.

- **IDM1** User migration. Migrate users in waves with defined rollback and verification.
- **IDM2** Account merging with SID history. Merge pre-created target accounts with the source account while keeping SID history intact.
- **IDM3** Group migration and nesting. Migrate groups in an order that preserves membership and nesting.
- **IDM4** Service account migration. Migrate service accounts and the permissions the migration tool's own service account needs.
- **IDM5** Password and credential strategy. Decide how passwords are carried over and how users receive credentials.

### RES: Resources and permissions

Update access to resources after identities move.

- **RES1** File and share re-ACL. Update permissions on files and shares to reference migrated identities.
- **RES2** Server migration. Change domain membership of member servers with dependency checks.
- **RES3** Resource update sequence. Order the resource update step relative to user and computer migration.
- **RES4** Printers and other shared resources. Identify and update other shared resources that carry permissions.

### CMP: Computer and profile migration

Prepare, migrate and finish workstation moves, whatever tool is used.

- **CMP1** Connectivity and admin share check. Confirm the migration service account can reach Admin$ or C$ and that the computer answers at the correct address.
- **CMP2** Pre-migration restart. Restart before migration so profiles are not locked and users are not logged on.
- **CMP3** Name resolution and service readiness. Verify NetBIOS and FQDN resolution, local admin access and that the Remote Registry, Server, Workstation and Netlogon services run.
- **CMP4** Network and environment readiness. Enable File and Print on TCP/IP, handle the firewall, disable extra NICs and wireless, and disable power management.
- **CMP5** Post-migration default domain reset. Reset the default domain, because tools do not always update it.
- **CMP6** Workstation profile migration. Check profiles after re-ACL, and reassign the old profile if the user received a new one.

### OFF: Offsite and VPN users

Migrate users who sign in with cached credentials and cannot come into the office.

- **OFF1** Cached-credential impact assessment. Identify offsite users and confirm that cached credentials clear when domain membership changes.
- **OFF2** Pre-logon VPN pattern. Use a logon option that connects the VPN before the domain login.
- **OFF3** Local account bridge. Sign in locally, connect the VPN and authenticate to a resource with the target account to cache credentials.
- **OFF4** Tool-supported or in-office migration. Use a migration tool with offsite support, or migrate when the user is in the office.

### APP: Application dependencies

Find and fix applications that break silently.

- **APP1** Hardcoded domain and SID references. Find paths, SIDs and group logic hardcoded to the source domain.
- **APP2** Service and scheduled task identity. Update identities used by services, tasks and scripts.
- **APP3** Application owner validation. Get owner sign-off that the application works after the move.

### CUT: Cutover and decommission

Switch safely and remove the source environment.

- **CUT1** Wave cutover and rollback. Define cutover steps and a tested rollback for each wave.
- **CUT2** Validation and hypercare. Verify sign-in, access, profiles and applications and watch support tickets.
- **CUT3** SID history cleanup. Remove SID history once no resource references the old SIDs.
- **CUT4** Trust removal. Remove trusts after telemetry shows no remaining cross-domain use.
- **CUT5** Domain decommission. Decommission domain controllers and the source domain after evidence gates pass.

### GOV: Governance and security

Make ownership, risk and evidence explicit.

- **GOV1** Ownership and sign-off. Record who approves each wave.
- **GOV2** Privileged access during consolidation. Control migration service accounts and administrative rights during and after the project.
- **GOV3** Evidence, exceptions and metrics. Track exceptions, residual dependencies and progress against evidence.

## SADCF Free and SADCF Pro

| Consideration | SADCF Free (this repository) | SADCF Pro |
|---|---|---|
| Purpose | Education and self-service planning | Architecture assessment and professional services |
| Audience | Practitioners and organizations | Organizations working with SAG Solutions |
| Assessment | Self-completed registers and checklists | Consultant-led evidence review |
| Patterns | Pattern index with summaries | Full pattern designs and validation gates |
| Recommendations | General next steps | Actions specific to the organization |
| Deliverables | Registers, readiness checks, wave tracker and checklist | Agreed reports and architecture deliverables |
| Support | Public resources | Engagement support |

SADCF Pro is the proprietary framework SAG Solutions uses to structure consulting engagements. Typical deliverables include a forest, domain and trust inventory, a dependency map, a consolidation model decision, a target design, a policy rationalization plan, a trust, SID history and name resolution plan, a wave plan with rollback, computer readiness and offsite user plans, a validation plan and decommission readiness criteria.

[Learn about SADCF](https://www.sagbusinessgroup.com/sadcf.html) | [Contact SAG Solutions](https://www.sagbusinessgroup.com/contact.html)

## License

SADCF Free is licensed under [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). See [LICENSE](LICENSE) for the terms. Commercial use requires separate written permission from SAG Business Group. SADCF Pro materials are proprietary and are not included in this repository. SAG Business Group names and logos are not licensed.

## How to cite

GitHub reads the [CITATION.cff](CITATION.cff) file and shows a "Cite this repository" option.

> SAG Business Group. *SAG Active Directory Consolidation Framework (SADCF)*, version 1.0.

## Feedback and contributing

- Open an [issue](../../issues) for questions, corrections or suggestions.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for the kinds of changes SAG accepts and how to submit them.
- For consulting questions, contact SAG Solutions instead of opening an issue.

## About SAG Business Group

SAG Business Group is an identity and security consulting and education firm. SAG Solutions delivers assessments, design reviews and modernization planning.

- Website: [www.sagbusinessgroup.com](https://www.sagbusinessgroup.com)
- Related frameworks: [SIAF](https://www.sagbusinessgroup.com/siaf.html), [SDTF](https://www.sagbusinessgroup.com/sdtf.html) and [SAMF](https://www.sagbusinessgroup.com/samf.html)

---

*SADCF complements vendor guidance and does not replace it. Tool behavior and product capabilities change, so validate designs against current vendor documentation. SADCF is not a compliance standard or certification, and an assessment does not replace a formal audit. SAG Business Group provides technical and advisory services and is not a law firm. Nothing in this repository is legal advice.*
