# StarTech Business College: IT Setup Project

**Scenario.** StarTech Business College is a small college with 8 staff across 7 departments and two classrooms of 30 student PCs. I planned the IT setup, built the identity and file services in a Windows Server lab, and set up Microsoft 365 for staff email, MFA and collaboration.

**What a recruiter should know in 30 seconds**

| | |
|---|---|
| **Built** | Active Directory domain with department OUs, security groups and 8 staff accounts; department file shares with group-based access; password and lockout policy by GPO; a Microsoft 365 tenant with licensed users, shared mailboxes, distribution lists and MFA |
| **Tested** | Staff open their own department share and are refused another; domain password and lockout policy confirmed with `net accounts /domain`; MFA registration and number-match sign-in as a staff user |
| **Planned** | Network design and IP plan for 96 data points, plus a costed hardware and licence list (AUD 141,866.58 up front, about AUD 684 per month) |
| **Tools** | Windows Server, AD DS, ADUC, Group Policy Management, file sharing, Microsoft 365 admin center, Exchange, Entra ID, Outlook on the web |

> **Home lab project.** The domain, users, shares, policies and Microsoft 365 tenant are real and were built by me. The college and its staff are fictional. The network design and costing are a plan, not a physical build.

## Contents

1. [Network design](#1-network-design)
2. [Active Directory: OUs, groups and users](#2-active-directory-ous-groups-and-users)
3. [Department file shares](#3-department-file-shares)
4. [Password and lockout policy (GPO)](#4-password-and-lockout-policy-gpo)
5. [Client testing](#5-client-testing)
6. [Microsoft 365](#6-microsoft-365)
7. [What I would do differently](#7-what-i-would-do-differently)

## Environment

| Item | Detail |
|---|---|
| Domain controller | `DC-AAYUSH`, Windows Server, AD DS, DNS and file server |
| Domain | `AAYUSH.LOCAL` |
| Client | Windows 11 PC on the lab network (`192.168.0.x`, DC at `192.168.0.101`) |
| Cloud | Microsoft 365 Business Premium tenant with the custom domain `aayushdas.live` |
| Staff | 8 users, one or two per department, usernames in `First.L` format |

| Name | Department | AD logon | Microsoft 365 |
|---|---|---|---|
| Rina Smith | Reception | `AAYUSH\Rina.S` | `Rina.S@aayushdas.live` |
| Mehak Singh | Admin | `AAYUSH\Mehak.S` | `Mehak.S@aayushdas.live` |
| Rabin Williams | Admin | `AAYUSH\Rabin.W` | `Rabin.W@aayushdas.live` |
| Amit Sharma | Teachers | `AAYUSH\Amit.S` | `Amit.S@aayushdas.live` |
| Karan Patel | Teachers | `AAYUSH\Karan.P` | `Karan.P@aayushdas.live` |
| Mohan Jung | Marketing | `AAYUSH\Mohan.J` | `Mohan.J@aayushdas.live` |
| Ruby Rana | Accountant | `AAYUSH\Ruby.R` | `Ruby.R@aayushdas.live` |
| Ratan Khan | Director | `AAYUSH\Ratan.K` | `Ratan.K@aayushdas.live` |

## 1. Network design

One router and firewall, two 48-port PoE switches in a UPS-protected rack in the Admin room, and 96 Cat6 data points back to the rack.

| Item | Plan |
|---|---|
| LAN | `192.168.10.0/24`, gateway `.1` |
| Server | DC, DNS, DHCP and files at `192.168.10.10` |
| Switches | SW1 `.2`, SW2 `.3` |
| DHCP pool | `.100` to `.250` for PCs and the Director laptop |
| Printers | `.20` to `.29` (one per department plus colour at Reception) |
| Wi-Fi access points | `.30` to `.39` (4 APs) |
| IP phones | `.40` to `.59` (8 phones) |
| Cloud | Microsoft 365 for email, Exchange and Entra ID |

*Network topology and IP plan.*

![Network topology](images/00-network-topology.png)

**Costing:** AUD 141,866.58 up front (68 desktops, server, switches, rack, UPS, Wi-Fi, printers, phones, cabling and a design fee) plus about AUD 684 per month for nbn, Microsoft 365 Business Premium, hosted phones and the domain.

## 2. Active Directory: OUs, groups and users

A parent OU `STBC` holds one OU per department. Each department has a Global Security group, and each user sits in their department OU and group.

*Creating a department OU inside STBC.*

![Create OU](images/01-create-department-ou.jpg)

*STBC with all seven department OUs.*

![Department OUs](images/02-department-ous.jpg)

*Creating `Reception-Grp` as a Global Security group in the Reception OU.*

![Create group](images/03-create-security-group.jpg)

*Onboarding Rina Smith with the `Rina.S` logon name.*

![New user](images/04-new-user.jpg)

*Initial password and account options.*

![Password options](images/05-new-user-password-options.jpg)

*Rina Smith and Reception-Grp in the Reception OU.*

![User and group](images/06-user-and-group-in-ou.jpg)

*Rina Smith is a member of Reception-Grp.*

![Member of](images/07-member-of-reception-grp.jpg)

*Teachers-Grp holds both teachers.*

![Teachers group](images/08-teachers-grp-members.jpg)

## 3. Department file shares

`C:\STBC DATA` on the DC has one folder per department. Each folder is shared to its own department group and `Director-Grp` with Read/Write, so the Director can reach every department and staff see only their own.

*Department folders and the Sharing tab.*

![Folders](images/09-department-folders.jpg)

*Marketing shared at `\\DC-AAYUSH\Marketing`.*

![Marketing shared](images/10-marketing-shared.jpg)

*Marketing share: Marketing-Grp and Director-Grp with Read/Write. Every department folder follows the same pattern.*

![Share groups](images/11-marketing-share-groups.jpg)

## 4. Password and lockout policy (GPO)

| Setting | Value |
|---|---|
| Lockout threshold | 5 invalid attempts |
| Lockout duration and reset counter | 10 minutes |
| Maximum password age | 30 days |
| Minimum password age | 12 days |
| Minimum password length | 6 characters |

*Account Lockout Policy GPO.*

![Lockout GPO](images/12-account-lockout-gpo.jpg)

*Password Policy GPO.*

![Password GPO](images/13-password-policy-gpo.jpg)

*Both GPOs linked to STBC and enforced.*

![Linked to STBC](images/14-gpos-linked-to-stbc.jpg)

*`gpupdate /force` on the DC.*

![gpupdate](images/15-gpupdate-force.jpg)

Password and lockout settings for domain accounts are read only from GPOs linked at the **domain root**, not from an OU. So both GPOs are also linked to `AAYUSH.LOCAL` (left of the tree below).

![Linked at domain root](images/16-gpos-linked-domain-root.jpg)

## 5. Client testing

*Client DNS pointed at the DC (`192.168.0.101`) before joining `AAYUSH.LOCAL`.*

![Client DNS](images/17-client-dns.jpg)

*Signed in as Rina.S, she opens `\\DC-AAYUSH\Reception` from Run.*

![Own share](images/18-user-opens-own-share.jpg)

*Rina.S is refused `\\DC-AAYUSH\Marketing`, as designed.*

![Access denied](images/19-other-share-denied.jpg)

*`net accounts /domain` on the DC confirms the domain policy: lockout after 5 attempts for 10 minutes, minimum length 6, maximum age 30 days, minimum age 12 days.*

![net accounts](images/20-net-accounts-domain.jpg)

*After 5 wrong passwords, Rina Smith's account is locked out at the client (phone photo of the sign-in screen).*

![Account locked out](images/38-account-locked-out.jpg)

| Test | Expected | Result |
|---|---|---|
| Rina.S opens her department share | Opens | Pass |
| Rina.S opens Marketing | Access denied | Pass |
| Domain password and lockout policy | 5 / 10 min / 6 / 30 / 12 | Pass |
| 5 wrong passwords as Rina.S | Account locked out | Pass |

## 6. Microsoft 365

**Domain.** I searched for a college domain and recommended `startechcollege.com.au` (not purchased). The lab tenant uses my own domain, `aayushdas.live`.

![Domain search](images/21-domain-search.jpg)

**Onboarding.** Staff were added in bulk with the `First.L` username format and all licensed with Microsoft 365 Business Premium.

![Add multiple users](images/22-add-multiple-users.jpg)

![Users licensed](images/23-users-licensed.jpg)

**Shared mailboxes.** `admin@` for Mehak and Rabin, `teachers@` for Amit and Karan.

![Admin shared mailbox](images/24-admin-shared-mailbox.jpg)

![Teachers shared mailbox](images/25-teachers-shared-mailbox.jpg)

**Distribution lists.** One per department plus All Staff and Students, owned by ITSUPPORT and the Director.

![Reception DL](images/26-reception-dl.jpg)

![All distribution lists](images/27-all-distribution-lists.jpg)

**MFA.** Per-user MFA enabled for the staff accounts in Entra ID, then tested by signing in as Rabin.W: registration prompt, then an Authenticator number-match sign-in.

![Per-user MFA](images/28-entra-per-user-mfa.jpg)

![Enable MFA](images/29-enable-mfa.jpg)

![MFA registration](images/30-mfa-registration.jpg)

![Number match](images/31-authenticator-number-match.jpg)

**As the user (Rabin.W).** Installed the Microsoft 365 apps, set a signature, added the Admin shared mailbox in Outlook, forwarded mail to Mehak with a copy kept, and set automatic replies for the holiday break.

![Install apps](images/32-install-m365-apps.jpg)

![Signature](images/33-email-signature.jpg)

![Add shared mailbox](images/34-add-shared-mailbox-outlook.jpg)

![Shared mailbox added](images/35-shared-mailbox-added.jpg)

![Forwarding](images/36-forwarding.jpg)

![Automatic replies](images/37-automatic-replies.jpg)

## 7. What I would do differently

| What I noticed | Why it matters | In production I would |
|---|---|---|
| "Password never expires" was ticked on the new users | It overrides the 30-day maximum age for those accounts | Untick it and tick "User must change password at next logon" |
| The client's alternate DNS was the router | A domain PC that falls back to the router cannot find the domain | Use only domain controllers for DNS on domain PCs |
| Password GPOs were first linked to an OU | Domain account policy only comes from the domain root | Edit the Default Domain Policy or link at the root, and use Fine-Grained Password Policies for exceptions |
| A 6-character minimum and 12-day minimum age | Short passwords are weak, and a long minimum age blocks a user who needs a reset | 12+ characters and a 1-day minimum age |
| Per-user MFA | Microsoft recommends Conditional Access or Security Defaults | Use Conditional Access with Business Premium |
| Share permissions only | NTFS permissions are the real control | Set NTFS by group and turn on access-based enumeration |

**Evidence notes:** the domain join itself is not screenshotted (the client DNS step is shown instead), and `net accounts /domain` was run on the DC, so it shows the domain policy rather than a per-user result.

## Skills shown

Active Directory · OU design · security groups · user onboarding · Group Policy · account lockout and password policy · file shares and group-based access · DNS for domain clients · Microsoft 365 admin center · bulk user creation and licensing · shared mailboxes · distribution lists · Entra ID per-user MFA · Microsoft Authenticator · Outlook on the web · network and IP planning · IT costing
