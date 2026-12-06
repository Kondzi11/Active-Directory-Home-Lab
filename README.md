# Active Directory Home Lab (KG.LAB1)

A home lab built in VMware Workstation to simulate a small corporate Windows domain environment.

The goal of this project was to practice core Helpdesk and junior system administration tasks: deploying a Domain Controller, organizing Active Directory objects, configuring role-based file permissions, and automating network drive mapping through Group Policy.

## Lab Setup

- **Virtualization:** VMware Workstation
- **Domain:** `KG.LAB1`
- **Server:** Windows Server 2022 (AD DS, DNS, File Services)
- **Client:** Windows 11 (domain-joined)

### Deployment screenshots

<details>
<summary>Show screenshots</summary>

<img src="screenshots/01-vmware-network-and-server-vm/01-custom-network-adapter-dc.png" alt="DC VM network adapter set to a custom host-only network (VMnet1)." width="720">

*DC VM network adapter set to a custom host-only network (VMnet1).*

<img src="screenshots/01-vmware-network-and-server-vm/02-vmnet1-host-only-config.png" alt="Virtual Network Editor: VMnet1 host-only, subnet 192.168.10.0/24." width="720">

*Virtual Network Editor: VMnet1 host-only, subnet 192.168.10.0/24.*

<img src="screenshots/01-vmware-network-and-server-vm/03-windows-server-installation.png" alt="Windows Server 2022 setup in progress." width="720">

*Windows Server 2022 setup in progress.*

<img src="screenshots/01-vmware-network-and-server-vm/04-install-vmware-tools.png" alt="Installing VMware Tools on the server." width="720">

*Installing VMware Tools on the server.*

<img src="screenshots/01-vmware-network-and-server-vm/05-static-ip-and-dns.png" alt="Static IPv4 configuration on the server (192.168.10.10) with DNS pointing to itself." width="720">

*Static IPv4 configuration on the server (192.168.10.10) with DNS pointing to itself.*

<img src="screenshots/01-vmware-network-and-server-vm/06-rename-server-to-dc.png" alt="Server renamed to DC (System > About)." width="720">

*Server renamed to DC (System > About).*

<img src="screenshots/02-active-directory-and-dc-promotion/01-add-ad-ds-role.png" alt="Adding the Active Directory Domain Services role via Server Manager." width="720">

*Adding the Active Directory Domain Services role via Server Manager.*

<img src="screenshots/02-active-directory-and-dc-promotion/02-promote-to-domain-controller.png" alt="Promoting the server: new forest deployment configuration." width="720">

*Promoting the server: new forest deployment configuration.*

<img src="screenshots/02-active-directory-and-dc-promotion/03-dc-in-domain-proof.png" alt="System Properties showing the DC as a member of the new domain." width="720">

*System Properties showing the DC as a member of the new domain.*

<img src="screenshots/03-client-vm-and-domain-join/01-client-network-adapter.png" alt="Client VM network adapter set to the same custom host-only network." width="720">

*Client VM network adapter set to the same custom host-only network.*

<img src="screenshots/03-client-vm-and-domain-join/02-windows-11-installation.png" alt="Windows 11 client installation in progress." width="720">

*Windows 11 client installation in progress.*

<img src="screenshots/03-client-vm-and-domain-join/03-install-vmware-tools-client.png" alt="Installing VMware Tools on the client." width="720">

*Installing VMware Tools on the client.*

<img src="screenshots/03-client-vm-and-domain-join/04-client-static-ip-and-dns.png" alt="Client static IP (192.168.10.20) with DNS set to the DC." width="720">

*Client static IP (192.168.10.20) with DNS set to the DC.*

<img src="screenshots/03-client-vm-and-domain-join/05-ipconfig-and-ping-dc.png" alt="ipconfig and a successful ping to the DC (192.168.10.10)." width="720">

*ipconfig and a successful ping to the DC (192.168.10.10).*

<img src="screenshots/03-client-vm-and-domain-join/06-joining-domain.png" alt="Joining the client to the domain with domain admin credentials." width="720">

*Joining the client to the domain with domain admin credentials.*

<img src="screenshots/03-client-vm-and-domain-join/07-client-visible-in-aduc.png" alt="The client computer account visible in Active Directory Users and Computers." width="720">

*The client computer account visible in Active Directory Users and Computers.*

</details>

## Active Directory Structure

All custom objects are organized under a main `LabCorp` Organizational Unit (OU). This keeps administration organized and makes Group Policy targeting straightforward.

```text
KG.LAB1
└── LabCorp
    ├── Computers
    │   └── Workstations       # Domain-joined Windows 11 machines
    ├── Groups                 # Global Security Groups
    └── Users
        ├── IT_Department
        ├── Sales_Department
        └── HR_Department
```

User accounts include job titles in the `Description` field to reflect standard directory documentation practices.

### Screenshots

<img src="screenshots/04-ou-users-and-groups/01-move-pc-to-company-computers-ou.png" alt="Moving the client computer object into the company Computers OU." width="720">

*Moving the client computer object into the company Computers OU.*

<img src="screenshots/04-ou-users-and-groups/02-create-user.png" alt="Creating a new domain user inside a department OU." width="720">

*Creating a new domain user inside a department OU.*

<img src="screenshots/04-ou-users-and-groups/03-ou-structure.png" alt="Resulting OU structure: Computers, Users (IT / Sales / HR departments), Groups." width="720">

*Resulting OU structure: Computers, Users (IT / Sales / HR departments), Groups.*

<img src="screenshots/04-ou-users-and-groups/04-add-users-to-security-group.png" alt="Adding Sales users to the SG_Sales_Department security group." width="720">

*Adding Sales users to the SG_Sales_Department security group.*

## Permissions & File Shares

Instead of assigning permissions to individual users, access is managed through Global Security Groups:

- `SG_IT_Department`
- `SG_Sales_Department`
- `SG_HR_Department`
- `SG_Managers`

On the server, I created a root folder (`C:\Company_Shares`) with departmental subfolders. Inheritance was disabled on the subfolders, and default `Users` access was removed so that each department can access only its permitted data.

SMB Share permissions were configured as `Everyone - Full Control`, while access restrictions are enforced through NTFS permissions.

### NTFS permissions by folder

- **`Company_Shares` (root):**
  - `SG_IT_Department` — Full Control
  - `SG_Sales_Department` — Read & Execute
  - `SG_HR_Department` — Read & Execute
  - `SG_Managers` — Read & Execute

- **`IT_Data`:**
  - `SG_IT_Department` — Full Control
  - `SG_Sales_Department`, `SG_HR_Department`, `SG_Managers` — No Access

- **`Sales_Data`:**
  - `SG_IT_Department` — Full Control
  - `SG_Sales_Department` — Modify
  - `SG_HR_Department`, `SG_Managers` — No Access

- **`HR_Data`:**
  - `SG_IT_Department` — Full Control
  - `SG_HR_Department` — Modify
  - `SG_Sales_Department`, `SG_Managers` — No Access

- **`Management_Only`:**
  - `SG_IT_Department` — Full Control
  - `SG_Managers` — Modify
  - `SG_Sales_Department`, `SG_HR_Department` — No Access

### Screenshots

<img src="screenshots/05-file-shares-and-ntfs-permissions/01-company-shares-folder.png" alt="Company_Shares root folder created on C:." width="720">

*Company_Shares root folder created on C:.*

<img src="screenshots/05-file-shares-and-ntfs-permissions/02-department-subfolders.png" alt="Per-department data folders (HR, IT, Management, Sales)." width="720">

*Per-department data folders (HR, IT, Management, Sales).*

<img src="screenshots/05-file-shares-and-ntfs-permissions/03-disable-inheritance.png" alt="Disabling permission inheritance on a department folder." width="720">

*Disabling permission inheritance on a department folder.*

<img src="screenshots/05-file-shares-and-ntfs-permissions/04-remove-default-users-permission.png" alt="Removing the broad default Users entry from the folder ACL." width="720">

*Removing the broad default Users entry from the folder ACL.*

<img src="screenshots/05-file-shares-and-ntfs-permissions/05-add-department-groups-to-acl.png" alt="Department security groups granted access (HR: Modify, IT: Full control)." width="720">

*Department security groups granted access (HR: Modify, IT: Full control).*

## Group Policy (GPO)

To avoid users having to enter UNC paths manually, I configured a Group Policy Preference named `Map_Sales_Drive`, linked to the `Sales_Department` OU.

- **Path:** `User Configuration > Preferences > Windows Settings > Drive Maps`
- **Action:** Update
- **Location:** `\\WIN-SERVER\Sales_Data` *(replace `WIN-SERVER` with your server hostname if different)*
- **Drive letter:** `S:`
- **Reconnect:** Enabled

This maps the Sales department's shared folder automatically when a Sales user signs in.

### Screenshots

<img src="screenshots/07-gpo-drive-mapping/01-gpo-drive-map-sales.png" alt="Group Policy Preferences: Drive Maps entry mapping S: to \\DC\Company_Shares\Sales_Data." width="720">

*Group Policy Preferences: Drive Maps entry mapping S: to \\DC\Company_Shares\Sales_Data.*

<img src="screenshots/07-gpo-drive-mapping/02-drive-map-confirmed.png" alt="Sales Data (S:) mapped automatically on the client." width="720">

*Sales Data (S:) mapped automatically on the client.*

## Testing & Issues Resolved

I tested the configuration from the Windows 11 client using accounts from different departments.

### Access verification

- Signed in as a Sales user (`Ethan`) and confirmed that the `S:` drive was mapped automatically under **This PC**.
- Confirmed that the Sales user had read/write access to the `Sales_Data` share.
- Confirmed that attempts to access `HR_Data` and `Management_Only` were denied, as intended by the NTFS permissions.

### Screenshots

<img src="screenshots/07-gpo-drive-mapping/02-drive-map-confirmed.png" alt="Sales Data (S:) mapped automatically on the client." width="720">

*Sales Data (S:) mapped automatically on the client.*

<img src="screenshots/06-client-access-testing/01-first-login-password-change.png" alt="First login of a domain user, forced password change." width="720">

*First login of a domain user, forced password change.*

<img src="screenshots/06-client-access-testing/02-shares-visible-from-client.png" alt="Shares on \\DC visible from the client." width="720">

*Shares on \\DC visible from the client.*

<img src="screenshots/06-client-access-testing/03-sales-user-browses-company-shares.png" alt="Sales user browsing \\DC\Company_Shares." width="720">

*Sales user browsing \\DC\Company_Shares.*

<img src="screenshots/06-client-access-testing/04-sales-user-opens-sales-data.png" alt="Sales user opens Sales_Data successfully (access allowed)." width="720">

*Sales user opens Sales_Data successfully (access allowed).*

<img src="screenshots/06-client-access-testing/05-sales-user-denied-management-data.png" alt="Sales user denied access to Management Data (access denied, as intended)." width="720">

*Sales user denied access to Management Data (access denied, as intended).*

### Group membership and access-token refresh

After adding a user to a new security group, running `gpupdate /force` alone did not immediately update that user's access to protected folders. This is because the user's existing sign-in session may still contain an access token created before the group membership changed.

Signing out and signing back in refreshes the user's logon token and allows the updated group membership to be applied. This was an important troubleshooting lesson during the lab.

## Skills Practiced

- Windows Server 2022 administration
- Active Directory Domain Services (AD DS)
- Organizational Units (OUs)
- User and Global Security Group management
- Group Policy Management and Group Policy Preferences
- SMB file sharing
- NTFS permissions and access control
- Windows 11 domain joining and troubleshooting
- Network drive mapping
- Basic Windows domain troubleshooting

## Project Purpose

This lab was created as a practical learning project while transitioning into IT Support. It provided hands-on experience with common tasks involved in managing users, groups, policies, and shared resources in a Windows domain environment.
