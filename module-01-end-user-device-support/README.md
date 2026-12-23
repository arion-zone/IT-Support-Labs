# Module 1: End User Device Support

Took a PC apart and rebuilt it, imaged Windows 11 from a Ventoy USB, and handled the local user lifecycle, app installs, a network printer and remote support.

**Skills:** Hardware · Windows 11 · Ventoy · `lusrmgr.msc` · `sysdm.cpl` · `appwiz.cpl` · Ninite · AnyDesk · WizTree

**Lab setup:** class PC (Windows 11 Pro), local accounts only, USB boot disk (Ventoy)

## Lab notes

Each task is written like a ticket: what I did, the path or command, why it matters, and how I checked it.

<details>
<summary><b>Show all 16 tasks and shortcuts</b></summary>

## Tasks
1. Disassemble and reassemble the PC
   - **Order:** top cover > front panel > airflow guide > PSU > HDD > RAM > front-panel cables > heatsink (NOT the CPU) > motherboard
   - **Why:** know every part and how to replace it safely
   - **Verify:** PC posts and boots after reassembly

2. Image Windows 11 Pro from USB boot disk
   - **Path:** boot from USB (Ventoy) > install OS > first account "ITSupport" (lab default password)
   - **Why:** fresh standard build for a new/reused device
   - **Verify:** Windows boots to desktop, signs in as ITSupport

3. Admin user profile + rename the PC
   - **Path:** Win+R > SYSDM.CPL > Change > Computer name   (`hostname` shows the current name)
   - **Why:** names identify devices in tickets, AD and remote tools
   - **Verify:** `hostname` after restart

4. Install a remote access application (AnyDesk)
   - **Why:** support users without walking to their desk
   - **Verify:** connect from another PC

5. Onboard users: Ella Smith, Coco Jackson, Rob Blackwood
   - **Path:** Win+R > LUSRMGR.MSC > Users > right-click > New User
   - **Why:** every staff member needs their own login
   - **Verify:** sign in as each user

6. Make Coco Jackson an administrator
   - **Path:** Win+R > LUSRMGR.MSC > Groups > Administrators > Add
   - **Why:** least privilege - only admins install software / change settings
   - **Verify:** Coco can approve a UAC prompt

7. Offboard (disable) Rob Blackwood
   - **Path:** LUSRMGR.MSC > Users > Rob > Properties > tick "Account is disabled"
   - **Why:** disable, don't delete - keeps the profile and data if he returns
   - **Verify:** Rob can't sign in ("Your account has been disabled")

8. Onboard Jane Jackson and check she can sign in

9. Reset Jane's password
   - **Path:** LUSRMGR.MSC > Users > Jane > right-click > Set Password
   - **Verify:** Jane signs in with the new password

10. Update user info - Coco's surname to Thompson
   - **Path:** LUSRMGR.MSC > Users > Coco > Rename (username) / Properties > Full name (or double-click)
   - **Verify:** new name shows at sign-in

11. Reboard Rob
   - **Path:** Rob > Properties > untick "Account is disabled"
   - **Verify:** Rob signs in, old files still there

12. Install apps for Rob: Chrome, VLC, WizTree, Everything
   - **Path:** ninite.com > pick apps > run installer > enter ITSupport (admin) credentials at UAC
   - **Why:** Ninite installs several apps at once with no toolbars
   - **Verify:** apps open from Start

13. Add a network printer for Rob
   - **Path:** Settings > Printers & scanners > Add device > Add manually > "Add a printer using IP address or hostname" > 192.168.25.160 > Manufacturer: Microsoft > "Microsoft PCL6 Class Driver" (universal) > name > Finish
   - **Verify:** print a test page

14. Uninstall VLC for Jane
   - **Path:** Win+R > APPWIZ.CPL > VLC > Uninstall

15. Remote desktop support for Ella Smith via AnyDesk

16. Utility tools
   - **Task Manager:** Ctrl+Shift+Esc · WizTree: what is filling the disk · Everything: instant file search

## Shortcuts
hostname · sysdm.cpl · lusrmgr.msc · appwiz.cpl · Ctrl+Shift+Esc

</details>
