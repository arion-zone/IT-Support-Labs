# Module 2: Windows Server Hardware, OS and Cloning

Installed and post-configured Windows Server, managed users from CMD and PowerShell, set lockout and password policy, added roles and handled malware clean-up and scheduled tasks.

**Skills:** Windows Server · Server Manager · `net user` · PowerShell · `secpol.msc` · Malwarebytes · Task Scheduler

**Lab setup:** Windows Server (Standard Evaluation, Desktop Experience) as DC01; Windows client PC

## Lab notes

Each task is written like a ticket: what I did, the path or command, why it matters, and how I checked it.

<details>
<summary><b>Show all 17 tasks and shortcuts</b></summary>

## Tasks
1. Install Windows Server 20xx Standard Evaluation (Desktop Experience)
   - **Why:** Desktop Experience gives the GUI (Server Manager)

2. Rename the server to DC01
   - **Path:** Win+R > SYSDM.CPL > Change > Computer name   (or Server Manager > Local Server > name)
   - **Why:** name by role (DC = domain controller, e.g. WEB01 for a web server)
   - **Verify:** `hostname`

3. Enable File and Printer Sharing (Echo Request)
   - **Path:** Win+R > WF.MSC > Inbound Rules > "File and Printer Sharing (Echo Request - ICMPv4-In)" > Enable Rule
   - **Why:** lets clients ping the server (must be on the same network)
   - **Verify:** `ping <server IP>` from the client gets replies

4. Enable Remote Desktop
   - **Path:** Win+R > SYSDM.CPL > Remote > "Allow remote connections to this computer" > Apply   (or Server Manager > Local Server > Remote Desktop)
   - **Why:** manage the server without being in the room
   - **Verify:** connect with mstsc from the client

5. Configure a static IP and test internet
   - **Path:** `ipconfig` (note IP, mask, gateway) > Win+R > NCPA.CPL > Ethernet > Properties > IPv4 > "Use the following IP address"
   - Preferred DNS = server's own IP · Alternate DNS = default gateway
   - **Why:** a server (and DNS/DC) must keep the same address
   - **Verify:** `ipconfig /all`, `ping 8.8.8.8`, browse a website

6. Update drivers (Ethernet controller, chipset)
   - **Path:** Device Manager > right-click device > Update driver

7. IE Enhanced Security Configuration > Off (admins + users)
   - **Path:** Server Manager > Local Server > IE Enhanced Security Configuration
   - **Why:** lets you browse/download tools on the server (only applies to pre-2019 servers)

8. Time zone (UTC+10:00) Canberra, Melbourne, Sydney
   - **Path:** Server Manager > Local Server > Time zone
   - **Why:** wrong time breaks Kerberos logins and log timestamps

9. Create users from the command line (Simon, Michael Smith)
   - **CMD (Run as administrator):** `net user "Simon" <password> /add`

10. Change a password from CMD: `net user "Simon" <newpassword>`

11. Elevate privileges from CMD
   - `net localgroup "Administrators" "Simon" /add`
   - `net localgroup "Remote Desktop Users" "Michael Smith" /add`

12. Enable / disable an account: `net user "Simon" /active:no` (yes to re-enable)

13. Account lockout after 3 wrong passwords
   - **Path:** Win+R > SECPOL.MSC > Account Policies > Account Lockout Policy > Account lockout threshold = 3
   - **Verify:** 3 bad logins lock the account

14. Minimum password length 10
   - **Path:** SECPOL.MSC > Account Policies > Password Policy > Minimum password length

15. Install AnyDesk, Everything, WizTree on the server - which users get access? (installed for all users vs per user)

16. Install roles & features: File Server, Hyper-V, Print and Document Services
   - **Path:** Server Manager > Manage > Add Roles and Features > Next… > tick roles

17. Monitor real-time performance
   - Task Manager, Performance Monitor (search "perfmon"), or an RMM tool (e.g. N-able N-sight)

## Extra tasks
- Create users 3 ways: Computer Management (Jill), Command Line (Tina), PowerShell (Mary); reset passwords the same 3 ways
  PowerShell: `New-LocalUser "Mary" -Password (Read-Host -AsSecureString)` · `Set-LocalUser "Mary" -Password (Read-Host -AsSecureString)`
- Install VLC, CutePDF, Everything, Revo; uninstall 4 ways (Control Panel, Start menu, app's own uninstaller, Revo)
- Update apps 4 ways (built-in updater, Microsoft Store, manual, Ninite)
- Virus clean-up with Malwarebytes: update > full scan > quarantine
- Shut down 5 ways (Start, Alt+F4, Ctrl+Alt+Del, `shutdown /s /t 60`, power button)
- USB printer not recognised: Windows Update > driver update > Device Manager manual install
- Task Scheduler: run Calculator at 11:30am

## Shortcuts
sysdm.cpl · wf.msc · ncpa.cpl · secpol.msc · lusrmgr.msc · perfmon · net user · net localgroup

</details>
