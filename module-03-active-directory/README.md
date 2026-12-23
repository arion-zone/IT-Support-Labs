# Module 3: Active Directory

Built and ran an Active Directory domain: OUs and security groups per department, the full user lifecycle (onboard, disable, delete and restore, rehire), logon restrictions, password and lockout GPOs, and domain-joined clients.

**Skills:** AD DS · ADUC · ADAC · AD Recycle Bin · Group Policy · `dsa.msc` · `gpmc.msc` · `gpupdate` · domain join

**Lab setup:** DC01 (Windows Server, AD DS + DNS), Laptop joined to the domain; OU tree Sydney > North Strathfield

## Lab screenshots

Screenshots from my Active Directory build for a small business (StarTech Business College). Click any image to open it full size.

### OUs, groups and users

<table>
<tr><td width="50%" valign="top"><a href="../projects/startech-business-college/images/02-department-ous.jpg"><img src="../projects/startech-business-college/images/02-department-ous.jpg" alt="1. One OU per department under a parent OU"></a><br><sub>1. One OU per department under a parent OU</sub></td><td width="50%" valign="top"><a href="../projects/startech-business-college/images/03-create-security-group.jpg"><img src="../projects/startech-business-college/images/03-create-security-group.jpg" alt="2. Global security group for each department"></a><br><sub>2. Global security group for each department</sub></td></tr>
<tr><td width="50%" valign="top"><a href="../projects/startech-business-college/images/04-new-user.jpg"><img src="../projects/startech-business-college/images/04-new-user.jpg" alt="3. Onboarding a user with a First.L logon name"></a><br><sub>3. Onboarding a user with a First.L logon name</sub></td><td width="50%" valign="top"><a href="../projects/startech-business-college/images/05-new-user-password-options.jpg"><img src="../projects/startech-business-college/images/05-new-user-password-options.jpg" alt="4. User must change password at next logon"></a><br><sub>4. User must change password at next logon</sub></td></tr>
<tr><td width="50%" valign="top"><a href="../projects/startech-business-college/images/06-user-and-group-in-ou.jpg"><img src="../projects/startech-business-college/images/06-user-and-group-in-ou.jpg" alt="5. User and group kept together in the department OU"></a><br><sub>5. User and group kept together in the department OU</sub></td><td width="50%" valign="top"><a href="../projects/startech-business-college/images/07-member-of-reception-grp.jpg"><img src="../projects/startech-business-college/images/07-member-of-reception-grp.jpg" alt="6. User added to their department group"></a><br><sub>6. User added to their department group</sub></td></tr>
</table>

### File shares and permissions

<table>
<tr><td width="50%" valign="top"><a href="../projects/startech-business-college/images/09-department-folders.jpg"><img src="../projects/startech-business-college/images/09-department-folders.jpg" alt="7. One folder per department on the server"></a><br><sub>7. One folder per department on the server</sub></td><td width="50%" valign="top"><a href="../projects/startech-business-college/images/11-marketing-share-groups.jpg"><img src="../projects/startech-business-college/images/11-marketing-share-groups.jpg" alt="8. Share access given to groups, not single users"></a><br><sub>8. Share access given to groups, not single users</sub></td></tr>
<tr><td width="50%" valign="top"><a href="../projects/startech-business-college/images/18-user-opens-own-share.jpg"><img src="../projects/startech-business-college/images/18-user-opens-own-share.jpg" alt="9. Test: user opens their own department share"></a><br><sub>9. Test: user opens their own department share</sub></td><td width="50%" valign="top"><a href="../projects/startech-business-college/images/19-other-share-denied.jpg"><img src="../projects/startech-business-college/images/19-other-share-denied.jpg" alt="10. Test: access denied to another department's share"></a><br><sub>10. Test: access denied to another department's share</sub></td></tr>
</table>

### Group Policy: password and lockout

<table>
<tr><td width="50%" valign="top"><a href="../projects/startech-business-college/images/13-password-policy-gpo.jpg"><img src="../projects/startech-business-college/images/13-password-policy-gpo.jpg" alt="11. Password policy GPO"></a><br><sub>11. Password policy GPO</sub></td><td width="50%" valign="top"><a href="../projects/startech-business-college/images/12-account-lockout-gpo.jpg"><img src="../projects/startech-business-college/images/12-account-lockout-gpo.jpg" alt="12. Account lockout policy GPO"></a><br><sub>12. Account lockout policy GPO</sub></td></tr>
<tr><td width="50%" valign="top"><a href="../projects/startech-business-college/images/16-gpos-linked-domain-root.jpg"><img src="../projects/startech-business-college/images/16-gpos-linked-domain-root.jpg" alt="13. Policy linked at the domain root so it applies to domain accounts"></a><br><sub>13. Policy linked at the domain root so it applies to domain accounts</sub></td><td width="50%" valign="top"><a href="../projects/startech-business-college/images/15-gpupdate-force.jpg"><img src="../projects/startech-business-college/images/15-gpupdate-force.jpg" alt="14. gpupdate /force to apply it straight away"></a><br><sub>14. gpupdate /force to apply it straight away</sub></td></tr>
</table>

### Checking it worked

<table>
<tr><td width="50%" valign="top"><a href="../projects/startech-business-college/images/20-net-accounts-domain.jpg"><img src="../projects/startech-business-college/images/20-net-accounts-domain.jpg" alt="15. net accounts /domain confirms the policy"></a><br><sub>15. net accounts /domain confirms the policy</sub></td><td width="50%" valign="top"><a href="../projects/startech-business-college/images/38-account-locked-out.jpg"><img src="../projects/startech-business-college/images/38-account-locked-out.jpg" alt="16. Account locks after 5 wrong passwords"></a><br><sub>16. Account locks after 5 wrong passwords</sub></td></tr>
</table>

Full walkthrough with every step and what I would do differently: [StarTech Business College project](../projects/startech-business-college/#2-active-directory-ous-groups-and-users).

## Lab notes

Each task is written like a ticket: what I did, the path or command, why it matters, and how I checked it.

<details>
<summary><b>Show all 20 tasks and shortcuts</b></summary>

## Tasks
1. Join the client to the domain
   - **Path (on client):** Win+R > NCPA.CPL > Ethernet > Properties > IPv4 > Preferred DNS = DC IP, Alternate DNS = gateway
   - then Win+R > SYSDM.CPL > Change > Domain = <domain>.local > enter domain admin credentials > restart
   - **Why:** a client finds the domain through DNS - wrong DNS = can't join
   - **Verify:** sign in as a domain user; `whoami` shows DOMAIN\user

2. Create OUs HR and Finance under Sydney > North Strathfield, with security groups Syd-HR and Syd-Finance
   - **Path:** Win+R > DSA.MSC > right-click OU > New > Organizational Unit / Group
   - **Why:** OUs organise objects and take GPOs; groups grant access

3. Onboard Robert Stone, Tim Smith (HR) and Julie Smith, Jay Dark (Finance)
   - **Path:** DSA.MSC > OU > New > User; add to the department group

4. Enable the AD Recycle Bin
   - **Path:** Win+R > DSAC.EXE (ADAC) > domain > Enable Recycle Bin
   - **Why:** restore deleted users with all their attributes

5. Jay Dark tries to install Brave - UAC asks for admin credentials
   - **Fix:** IT enters admin credentials (standard users can't install software)

6. Promote Tim Smith to System Admin
   - Create OU "NS IT" under North Strathfield, move Tim there, add him to Domain Admins

7. Sign in as Tim, set the Brave home page

8. Onboard Lisa Smith (Sales Assistant) with full HR details (mobile, email, office, IP phone, extension) in the user's General/Telephones tabs

9. Delete Robert Stone and Tim Smith > try to sign in as Robert > note the error

10. Restore them from Deleted Objects (ADAC) > sign in works again

11. Disable Robert (he left) > sign in shows "account disabled"

12. Reset Tim's password (DSA.MSC > right-click > Reset Password)

13. Lisa Smith's surname > Trump, username > Lisa.T
   - **Path:** right-click > Rename, then Account tab > user logon name

14. GPO: Marketing must change passwords every 90 days
   - **Path:** Win+R > GPMC.MSC > Marketing OU > Create a GPO and link it > Edit > Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy > Maximum password age = 90
   - Then `gpupdate /force`

15. Rehire Robert part time: enable, reset password, "User must change password at next logon", logon hours Mon-Tue 9:00am-2:00pm
   - **Path:** Properties > Account > Logon Hours

16. Rename the laptop to Robert-Laptop; find it in the "Computers" container in ADUC

17. Robert full time: may log on only to Robert-Laptop
   - **Path:** Properties > Account > Log On To > "The following computers" > Robert-Laptop

18. Delete Robert-Laptop from Computers > try to sign in as Robert > note the trust error

19. Sign in with a local admin account (.\username) to get back in

20. Remove the laptop from the domain (SYSDM.CPL > Workgroup) and restart

## Shortcuts
dsa.msc (ADUC) · dsac.exe (ADAC) · gpmc.msc · gpupdate /force · whoami · ncpa.cpl · sysdm.cpl

</details>
