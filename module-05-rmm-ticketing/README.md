# Module 5: RMM, Ticketing and Remote Support

**Home lab.** I ran a small service desk in **Jira Service Management** for a fictional customer organisation, BYD. Each request came in as a ticket, I did the work in Active Directory, Microsoft 365 or on the device, recorded it in an internal note, and replied to the user before resolving.

**Skills shown:** Jira Service Management · ManageEngine Endpoint Central (RMM) · service requests · priority · internal notes vs customer replies · user onboarding in AD and Microsoft 365 · printer driver install · remote support with AnyDesk · hardware quoting

## Ticket log

| Ticket | Request | What I did | Status |
|---|---|---|---|
| IT-3 | Onboard Avicii Williams (Sales Manager) and set a password | Created the AD account in the Sales department OU, set the password, added to `Syd-Sales` | Done |
| IT-4 | Register email for Avicii Williams | Created `Avicii.W@aayushdas.live` in Microsoft 365 with a Business Premium licence, no admin role | Done |
| IT-5 | Set up a Lexmark printer | Installed the Lexmark Universal v2 driver, confirmed a test print, replied and resolved | Resolved |
| IT-6 | Onboard Thomas Shelby as Helpdesk Analyst (email, printer, admin access) | Created the account, email and printer, added him to the IT and department groups | Done |
| IT-7 | Laptop and headset quote for 3 new staff | Two priced options in AUD with supplier links, sent for manager approval before a PO | Awaiting approval |

## IT-3: Onboard a new user in AD

*Service request logged in Jira.*

![Create request](images/01-it3-create-onboarding-request.jpg)

*New user created in `SYDNEY > NORTH STRATHFIELD > SALES DEPARTMENT`.*

![AD new user](images/02-it3-ad-new-user.jpg)

*Added to the `Syd-Sales` group.*

![Added to group](images/03-it3-added-to-syd-sales.jpg)

*Work recorded as an internal note, so the next technician can see what was done.*

![Internal note](images/04-it3-internal-note.jpg)

## IT-4: Create the user's mailbox

*Email request logged as its own ticket.*

![Email request](images/05-it4-create-email-request.jpg)

*Microsoft 365 user created with a Business Premium licence and no admin role.*

![M365 add user](images/06-it4-m365-add-user.jpg)

## IT-5: Printer setup with remote access

*Remote session to the machine over AnyDesk.*

![AnyDesk](images/07-anydesk-remote-session.jpg)

*Lexmark Universal v2 print driver installed.*

![Lexmark driver](images/08-it5-lexmark-driver-installed.jpg)

*Plain-language reply to the user, then the ticket resolved.*

![Resolved reply](images/09-it5-resolved-reply.jpg)

## IT-6: Onboard a Helpdesk Analyst

*Request for email, printer and admin access.*

![IT-6 request](images/10-it6-helpdesk-analyst-request.jpg)

*Group membership in AD.*

![Group membership](images/11-it6-ad-group-membership.jpg)

## IT-7: Hardware quote

*Two options with Australian prices and supplier links, sent to the requester for approval before a purchase order.*

![Hardware quote](images/12-it7-hardware-quote.jpg)

## RMM: ManageEngine Endpoint Central MSP

*Endpoint Central agents installed on the domain controller (`DC-Aayush`) and a Windows client (`CLient01`) in the `AAYUSH` domain, both reporting in under the customer's remote office.*

![Endpoint Central managed computers](images/13-endpoint-central-managed-computers.jpg)

## What I would do differently

| What I noticed | Better practice |
|---|---|
| "Admin access across all platforms" for IT-6 was met by adding him to **Domain Admins** | A Helpdesk Analyst needs least privilege: a delegated group that can reset passwords and unlock accounts, plus the Entra **Helpdesk Administrator** role. Confirm the scope with the manager first. |
| The IT-6 reply included the username and a (masked) password | Never send passwords in a ticket. Give a temporary password by phone or in person, with "User must change password at next logon". |
| "User cannot change password" was ticked for the new Sales user | That suits service accounts, not staff. Staff should change their password at first sign-in. |
| Tickets had no request type | Set up request types (onboarding, access, hardware, printer) so tickets route and report properly. |
