# Module 4: Microsoft 365

Ran the everyday Microsoft 365 admin a service desk does: joiners and leavers, licences, shared mailboxes, distribution lists, mail settings, a custom domain and MFA, plus an AD revision lab.

**Skills:** Microsoft 365 admin center · Exchange admin center · Entra ID · MFA · Outlook on the web · licensing

**Lab setup:** M365 tenant (admin.microsoft.com), Exchange Admin Center, Entra admin center; DC01 + Laptop for the AD revision

## Lab screenshots

20 screenshots from my own Microsoft 365 tenant, in the order I did the tasks. Click any image to open it full size. The admin account's tenant address is blurred.

### Users and access

<table>
<tr><td width="50%" valign="top"><a href="images/01-add-multiple-users.jpg"><img src="images/01-add-multiple-users.jpg" alt="1. Onboarded four users at once with Add multiple users"></a><br><sub>1. Onboarded four users at once with Add multiple users</sub></td><td width="50%" valign="top"><a href="images/02-active-users-licensed.jpg"><img src="images/02-active-users-licensed.jpg" alt="2. Active users with Business Premium licences"></a><br><sub>2. Active users with Business Premium licences</sub></td></tr>
<tr><td width="50%" valign="top"><a href="images/03-reset-password-mary.jpg"><img src="images/03-reset-password-mary.jpg" alt="3. Reset a user's password from the admin center"></a><br><sub>3. Reset a user's password from the admin center</sub></td><td width="50%" valign="top"><a href="images/04-assign-user-administrator-role.jpg"><img src="images/04-assign-user-administrator-role.jpg" alt="4. Gave John Smith the User Administrator role only (least privilege)"></a><br><sub>4. Gave John Smith the User Administrator role only (least privilege)</sub></td></tr>
<tr><td width="50%" valign="top"><a href="images/10-edit-contact-info.jpg"><img src="images/10-edit-contact-info.jpg" alt="5. Updated a user's name and contact details"></a><br><sub>5. Updated a user's name and contact details</sub></td><td width="50%" valign="top"><a href="images/11-user-card-tina-stone.jpg"><img src="images/11-user-card-tina-stone.jpg" alt="6. Checked the change on the user card"></a><br><sub>6. Checked the change on the user card</sub></td></tr>
</table>

### Security: block sign-in and MFA

<table>
<tr><td width="50%" valign="top"><a href="images/06-block-sign-in.jpg"><img src="images/06-block-sign-in.jpg" alt="7. Blocked sign-in for a possibly compromised account"></a><br><sub>7. Blocked sign-in for a possibly compromised account</sub></td><td width="50%" valign="top"><a href="images/09-unblock-sign-in.jpg"><img src="images/09-unblock-sign-in.jpg" alt="8. Unblocked the account once it was safe"></a><br><sub>8. Unblocked the account once it was safe</sub></td></tr>
<tr><td width="50%" valign="top"><a href="images/05-reset-password-bill.jpg"><img src="images/05-reset-password-bill.jpg" alt="9. Reset the password before handing the account back"></a><br><sub>9. Reset the password before handing the account back</sub></td><td width="50%" valign="top"><a href="images/08-per-user-mfa-enabled.jpg"><img src="images/08-per-user-mfa-enabled.jpg" alt="10. Enabled per-user MFA in Entra ID"></a><br><sub>10. Enabled per-user MFA in Entra ID</sub></td></tr>
</table>

### Mailboxes and mail flow

<table>
<tr><td width="50%" valign="top"><a href="images/12-shared-mailbox-members.jpg"><img src="images/12-shared-mailbox-members.jpg" alt="11. ProjectX shared mailbox with two members"></a><br><sub>11. ProjectX shared mailbox with two members</sub></td><td width="50%" valign="top"><a href="images/20-outlook-shared-with-me.jpg"><img src="images/20-outlook-shared-with-me.jpg" alt="12. Member sees the shared mailbox in Outlook (Shared with me)"></a><br><sub>12. Member sees the shared mailbox in Outlook (Shared with me)</sub></td></tr>
<tr><td width="50%" valign="top"><a href="images/15-distribution-list-basics.jpg"><img src="images/15-distribution-list-basics.jpg" alt="13. Created the PhoenixDL distribution list"></a><br><sub>13. Created the PhoenixDL distribution list</sub></td><td width="50%" valign="top"><a href="images/16-distribution-list-owners.jpg"><img src="images/16-distribution-list-owners.jpg" alt="14. Assigned the list owner"></a><br><sub>14. Assigned the list owner</sub></td></tr>
<tr><td width="50%" valign="top"><a href="images/18-email-forwarding.jpg"><img src="images/18-email-forwarding.jpg" alt="15. Forwarding set up with a copy kept in the mailbox"></a><br><sub>15. Forwarding set up with a copy kept in the mailbox</sub></td><td width="50%" valign="top"><a href="images/17-eac-manage-mailboxes.jpg"><img src="images/17-eac-manage-mailboxes.jpg" alt="16. Exchange admin center: managing mailboxes"></a><br><sub>16. Exchange admin center: managing mailboxes</sub></td></tr>
<tr><td width="50%" valign="top"><a href="images/19-convert-to-regular-mailbox.jpg"><img src="images/19-convert-to-regular-mailbox.jpg" alt="17. Converted a shared mailbox back to a user mailbox (reboarding)"></a><br><sub>17. Converted a shared mailbox back to a user mailbox (reboarding)</sub></td><td width="50%" valign="top"><a href="images/07-entra-user-profile.jpg"><img src="images/07-entra-user-profile.jpg" alt="18. Entra ID user profile: account status and licences"></a><br><sub>18. Entra ID user profile: account status and licences</sub></td></tr>
</table>

### End user settings in Outlook

<table>
<tr><td width="50%" valign="top"><a href="images/13-email-signature.jpg"><img src="images/13-email-signature.jpg" alt="19. Created a default email signature"></a><br><sub>19. Created a default email signature</sub></td><td width="50%" valign="top"><a href="images/14-automatic-replies.jpg"><img src="images/14-automatic-replies.jpg" alt="20. Set automatic replies for inside and outside the organisation"></a><br><sub>20. Set automatic replies for inside and outside the organisation</sub></td></tr>
</table>

### Same skills in a full project

I used these skills again to set up email, licences, shared mailboxes, distribution lists and MFA for a whole business: [StarTech Business College project](../projects/startech-business-college/#6-microsoft-365).

## Lab notes

Each task is written like a ticket: what I did, the path or command, why it matters, and how I checked it.

<details>
<summary><b>Show all 15 tasks and shortcuts</b></summary>

## Part A: M365 (cloud SaaS). Onboard/offboard happens in BOTH AD and M365
1. Onboard users in M365
   - **Path:** admin.microsoft.com > Users > Active users > Add a user (single / multiple / bulk CSV)
   - **Why:** AD = sign in to company PCs; M365 = email, Office, Teams
   - **Verify:** user signs in at portal.office.com

2. Reset a password: Active users > user > Reset password

3. Download and install Office apps: portal.office.com > Install apps (as the user)

4. Shared mailbox (e.g. receptionsmb@…)
   - **Path:** admin center > Teams & groups > Shared mailboxes > Add > + Members
   - **Why:** team inbox, no licence needed
   - **Verify:** member opens it in Outlook Web, sends a test: check which address it came from

5. Offboard a user
   - 1) EAC: convert user mailbox to shared mailbox (keeps mail active, data kept after licence removed)
   - 2) Admin center: remove licence  3) Sign out of all sessions  4) (optional) give a manager access to the mailbox

6. Reboard a user (no. 5 in reverse)
   - Remove members > assign licence > convert shared back to user mailbox (EAC) > reset password

7. Email forwarding (admin side and user side)
8. Automatic replies / out of office (admin side and user side)
9. Email signature (Outlook Web > Settings > Signatures)
10. Buy / add a domain
11. Aliases: update contact info; add a new address as alias and make it primary (changes username)
12. Distribution list (1-to-many broadcast)
   - **Path:** Teams & groups > Active teams & groups > Distribution list > Add
   - **Verify:** email the list, every member receives it
13. MFA: Entra admin center > enable then enforce. Lost phone: Temporary Access Pass, Require re-register MFA, Revoke sessions
14. Change domain
15. Role-based access control (RBAC): give admins only the roles they need

## Part B: AD revision
- OU "M365" with child OUs Reception / Accounts / Marketing; groups Rec-grp, Acc-grp, Markt-grp
- Onboard 9 users into their OUs and groups; offboard Jane Smith; reset Sarah Johnson's password; add Robert Green to Acc-grp too
- Join the laptop to the domain
- GPO on M365 OU: change password every 30 days, lock after 5 failed attempts
  Path: GPMC.MSC > M365 OU > Create a GPO and link > Edit > Computer Config > Policies > Windows Settings > Security Settings > Account Policies > Password Policy / Account Lockout Policy > `gpupdate /force`

## Shortcuts
admin.microsoft.com · admin.exchange.microsoft.com (EAC) · entra.microsoft.com · portal.office.com · gpmc.msc · gpupdate /force

</details>
