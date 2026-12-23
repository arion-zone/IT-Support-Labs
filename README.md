# IT Support Portfolio: Aayush Das

Hands-on labs and projects for **IT Support, Service Desk and Desktop Support** roles. Everything here was built in my own lab, with screenshots as evidence and notes written the way I would hand them to another technician.

## Featured project

### [StarTech Business College: IT setup](./projects/startech-business-college/)

A small college with 8 staff and 7 departments. I built the **Active Directory** domain (OUs, security groups, users), **department file shares** with group-based access, **password and lockout GPOs**, and a **Microsoft 365** tenant with licensed users, shared mailboxes, distribution lists and **MFA**, then tested it as a real user. Includes the network design, IP plan and costing.

[![Network topology](projects/startech-business-college/images/00-network-topology.png)](./projects/startech-business-college/)

## Screenshot highlights

<table>
<tr><td width="50%" valign="top"><a href="projects/startech-business-college/images/02-department-ous.jpg"><img src="projects/startech-business-college/images/02-department-ous.jpg" alt="Active Directory: department OUs"></a><br><sub>Active Directory: department OUs</sub></td><td width="50%" valign="top"><a href="projects/startech-business-college/images/19-other-share-denied.jpg"><img src="projects/startech-business-college/images/19-other-share-denied.jpg" alt="File shares: access denied to another department"></a><br><sub>File shares: access denied to another department</sub></td></tr>
<tr><td width="50%" valign="top"><a href="module-04-microsoft-365/images/04-assign-user-administrator-role.jpg"><img src="module-04-microsoft-365/images/04-assign-user-administrator-role.jpg" alt="Microsoft 365: least privilege admin role"></a><br><sub>Microsoft 365: least privilege admin role</sub></td><td width="50%" valign="top"><a href="module-04-microsoft-365/images/08-per-user-mfa-enabled.jpg"><img src="module-04-microsoft-365/images/08-per-user-mfa-enabled.jpg" alt="Entra ID: per-user MFA"></a><br><sub>Entra ID: per-user MFA</sub></td></tr>
</table>

More in [Module 3: Active Directory](./module-03-active-directory/) and [Module 4: Microsoft 365](./module-04-microsoft-365/).

## Skills and where to see them

| Skill | Evidence |
|---|---|
| Active Directory users, groups, OUs | [StarTech AD](./projects/startech-business-college/#2-active-directory-ous-groups-and-users), [Module 3](./module-03-active-directory/) |
| Group Policy (password and lockout) | [StarTech GPO](./projects/startech-business-college/#4-password-and-lockout-policy-gpo) |
| File shares and access control | [StarTech file shares](./projects/startech-business-college/#3-department-file-shares) |
| Microsoft 365, Exchange, Entra ID MFA | [Module 4 (20 screenshots)](./module-04-microsoft-365/), [StarTech Microsoft 365](./projects/startech-business-college/#6-microsoft-365) |
| Ticketing and RMM (Jira, Endpoint Central) | [Module 5](./module-05-rmm-ticketing/) |
| Remote support, printers, drivers | [Module 5](./module-05-rmm-ticketing/), [Module 1](./module-01-end-user-device-support/) |
| Windows Server setup | [Module 2](./module-02-windows-server/) |
| Hardware, imaging, local accounts | [Module 1](./module-01-end-user-device-support/) |

## Learning modules

| Module | What I did | Tools and keywords |
|---|---|---|
| [1. End User Device Support](./module-01-end-user-device-support/) | Took apart and rebuilt a PC, imaged Windows 11 from a Ventoy USB, onboarded, offboarded and reboarded local users, reset passwords, deployed apps with Ninite, added a network printer by IP, gave remote support with AnyDesk | Hardware, Windows 11, Ventoy, `lusrmgr.msc`, `appwiz.cpl`, AnyDesk, Ninite, WizTree |
| [2. Windows Server](./module-02-windows-server/) | Installed and post-configured a server (name, static IP, RDP, firewall, time zone), managed users from CMD and PowerShell, set lockout and password policy, added roles, cleaned malware, scheduled tasks | Windows Server, `net user`, PowerShell, `secpol.msc`, Server Manager, Malwarebytes |
| [3. Active Directory](./module-03-active-directory/) | Joined a client to the domain, built OUs and security groups, handled the user lifecycle (onboard, disable, delete and restore, rehire), logon hours and computer restrictions, password GPO, fixed a broken trust | AD DS, ADUC, ADAC, Recycle Bin, Group Policy, `dsa.msc`, `gpmc.msc` |
| [4. Microsoft 365](./module-04-microsoft-365/) | Onboarded, offboarded and reboarded users, shared mailboxes, distribution lists, forwarding, auto-replies, signatures, aliases, domains, MFA and RBAC, plus an AD revision lab with OUs, groups and password GPOs | Microsoft 365 admin center, Exchange admin center, Entra ID, MFA |
| [5. RMM, Ticketing and Remote Support](./module-05-rmm-ticketing/) | Worked 5 service requests in Jira (onboarding in AD and Microsoft 365, a printer driver over AnyDesk, a hardware quote) and deployed Endpoint Central RMM agents to a DC and a client | Jira Service Management, ManageEngine Endpoint Central, AnyDesk |
| [6. Networking](./module-06-networking/) | *Coming up* | TCP/IP, DHCP, DNS, `ipconfig`, `ping`, `tracert`, `nslookup` |

**Coming up:** virtualisation, printers, backup, Entra ID and Intune, troubleshooting, Azure.

## Help desk tickets

[Ticket log](./tickets/): service requests I worked in Jira, with a ticket template.

## Lab environment

- **Server:** Windows Server (`DC01`)
- **Clients:** Windows 11 PC and a domain-joined laptop
- **Cloud:** Microsoft 365 Business Premium tenant with a custom domain
- **Ticketing:** Jira Service Management

## About this portfolio

The write-ups, runbooks, scripts and troubleshooting notes are my own. Screenshots come from my own lab environment, with personal and course identifiers removed. The repo does **not** contain course materials, assessment briefs or submitted reports.
