# Module 05: Group Policy Hardening & File Server Permissions

**Objective:** Deploy departmental SMB file shares (`HR` and `Finance`) on `DC-01`, enforce least-privilege NTFS permissions bound to Domain Local security groups, automate drive mapping (`H:` and `F:`) via User GPOs, harden `CLIENT-01` via a Computer GPO (local admin delegation and removable USB storage restriction), and verify effective permissions and Kerberos tokens.

---

## Policy & Share Architecture

| Component | Name / Path | Target / Scope | Function |
| :--- | :--- | :--- | :--- |
| **HR Share** | `C:\Shares\HR` (`\\DC-01\HR`) | `DL_HR_Folder_Modify` (Modify) | Departmental storage for HR staff and IT Admins |
| **Finance Share** | `C:\Shares\Finance` (`\\DC-01\Finance`) | `DL_Finance_Folder_Modify` (Modify) | Departmental storage for Finance staff and IT Admins |
| **HR Drive GPO** | `GPO_Map_HR_Drive` | Linked to `Departments\HR` | Auto-maps `\\DC-01\HR` as `H:` (`HR Share`) |
| **Finance Drive GPO** | `GPO_Map_Finance_Drive` | Linked to `Departments\Finance` | Auto-maps `\\DC-01\Finance` as `F:` (`Finance Share`) |
| **Workstation GPO** | `GPO_Workstation_Security` | Linked to `Core-Enterprise\Workstations` | Adds `DL_WorkStation_LocalAdmins` to local Admins & denies USB storage |

---

## Step 1: Create & Share Departmental Folders (`DC-01`)

### 1.1 Create `C:\Shares` Root and Departmental Subfolders
Open **File Explorer** on **`DC-01`**, navigate to **`C:\`**, and create a root directory named **`Shares`**.

![C:\Shares Root Folder Created](../assets/screenshots/155-dc01-c-shares-root-created.png)

Inside **`C:\Shares`**, create **`Finance`** and **`HR`** subfolders.

![HR and Finance Subfolders Created](../assets/screenshots/156-dc01-shares-hr-finance-folders.png)

---

### 1.2 Enable SMB Advanced Sharing on `C:\Shares\HR`
Right-click **`C:\Shares\HR`**, open **Properties > Sharing > Advanced Sharing...**, check **Share this folder**, and set the share name to **`HR`**.

![HR Advanced Sharing Enabled](../assets/screenshots/157-dc01-hr-advanced-sharing-enabled.png)

---

### 1.3 Configure SMB Share Permissions (`Authenticated Users`)
Click **Permissions**, remove **`Everyone`**, click **Add...**, type **`Authenticated Users`**, and click **Check Names** > **OK**.

![Select Authenticated Users for HR Share](../assets/screenshots/158-dc01-hr-share-select-authenticated-users.png)

Grant **Full Control**, **Change**, and **Read** at the SMB share layer so granular **NTFS** permissions strictly govern folder access.

![HR Share Permissions Full Control](../assets/screenshots/159-dc01-hr-share-permissions-full-control.png)

Click **OK** to save and confirm the **Sharing** tab displays the active network path (`\\Dc-01\hr` — Windows SMB share names are case-insensitive).

![HR Sharing Tab Network Path](../assets/screenshots/160-dc01-hr-sharing-tab-network-path.png)

---

### 1.4 Baseline NTFS Security Tab Before Lockdown
Switch to the **Security** tab of **`C:\Shares\HR`**. By default, Windows inherits **`Users (CORE\Users)`**, which would allow non-HR staff to browse HR data until inheritance is disabled.

![HR NTFS Security Before Lockdown](../assets/screenshots/161-dc01-hr-ntfs-security-before-lockdown.png)

---

## Step 2: Lock Down Departmental NTFS Permissions (`DC-01`)

### 2.1 Disable Inheritance on `C:\Shares\HR`
Open **`HR Properties > Security > Advanced`** and inspect the inherited `C:\` entries (`Users (CORE\Users)` and `CREATOR OWNER`). Click **Disable inheritance** and choose **Convert inherited permissions into explicit permissions on this object**.

![HR Advanced Security Inherited Entries](../assets/screenshots/162-dc01-hr-advanced-security-inherited.png)

Remove both **`Users (CORE\Users)`** entries and **`CREATOR OWNER`**, leaving only **`SYSTEM`** and **`Administrators (CORE\Administrators)`**.

![HR Advanced Security After Removing Inherited Users](../assets/screenshots/163-dc01-hr-advanced-security-inheritance-disabled.png)

---

### 2.2 Grant `Modify` to `DL_HR_Folder_Modify`
Click **Add > Select a principal**, resolve **`DL_HR_Folder_Modify (CORE\DL_HR_Folder_Modify)`**, keep **Applies to: This folder, subfolders and files**, check **Modify**, and click **OK**.

![HR Permission Entry DL_HR_Folder_Modify](../assets/screenshots/164-dc01-hr-permission-entry-dl-hr-modify.png)

Confirm **`SYSTEM`** (`Full control`), **`Administrators`** (`Full control`), and **`DL_HR_Folder_Modify`** (`Modify`) are the only entries listed, then click **OK** > **OK**.

![HR Advanced Security Final ACL](../assets/screenshots/165-dc01-hr-advanced-security-final.png)

---

### 2.3 Repeat SMB & NTFS Lockdown for `C:\Shares\Finance`
Share **`C:\Shares\Finance`** as **`Finance`** (`Authenticated Users` with Full Control at the share layer), disable NTFS inheritance, remove **`Users`**, and grant **`DL_Finance_Folder_Modify`** (`Modify`).

![Finance NTFS Security Final](../assets/screenshots/166-dc01-finance-ntfs-security-final.png)

---

## Step 3: Automate Drive Mapping with User GPOs (`gpmc.msc`)

### 3.1 Create & Link `GPO_Map_HR_Drive` to `Departments > HR`
Open **Group Policy Management (`gpmc.msc`)**, right-click **`Core-Enterprise > Departments > HR`**, and select **Create a GPO in this domain, and Link it here...** to create **`GPO_Map_HR_Drive`**.

![GPMC Create and Link GPO to HR OU](../assets/screenshots/167-dc01-gpmc-create-link-hr-gpo.png)

---

### 3.2 Configure `H:` Drive Mapping Preference
Edit **`GPO_Map_HR_Drive`**, navigate to **User Configuration > Preferences > Windows Settings > Drive Maps**, create a **New > Mapped Drive** with **Action: `Create`**, **Location: `\\DC-01\HR`**, **Reconnect: Checked**, **Label as: `HR Share`**, and **Drive Letter: `H:`**.

![GPO Map HR Drive Properties](../assets/screenshots/168-dc01-gpo-map-hr-drive-properties.png)

Confirm **`H:`** appears in the **Drive Maps** pane with **Order: `1`**, **Action: `Create`**, and **Path: `\\DC-01\HR`**. Repeat the same process on the **`Finance`** OU for **`GPO_Map_Finance_Drive`** (`\\DC-01\Finance`, Drive **`F:`**).

![GPO Map HR Drive Listed](../assets/screenshots/169-dc01-gpo-map-hr-drive-listed.png)

---

### 3.3 Verify `GPO_Map_Finance_Drive` (`F:`)
Confirm **`F:`** appears under **User Configuration > Preferences > Windows Settings > Drive Maps** with **Order: `1`**, **Action: `Create`**, and **Path: `\\DC-01\Finance`**.

![GPO Map Finance Drive Listed](../assets/screenshots/170-dc01-gpo-map-finance-drive-listed.png)

---

## Step 4: Harden Workstations with `GPO_Workstation_Security`

### 4.1 Create & Link `GPO_Workstation_Security` to `Core-Enterprise > Workstations`
In **`gpmc.msc`**, right-click **`Core-Enterprise > Workstations`**, choose **Create a GPO in this domain, and Link it here...**, and name it **`GPO_Workstation_Security`**.

![GPMC Workstation Security GPO Linked](../assets/screenshots/171-dc01-gpmc-workstation-security-linked.png)

---

### 4.2 Delegate Local Workstation Admin Rights (`DL_WorkStation_LocalAdmins`)
Edit **`GPO_Workstation_Security`** and navigate to **Computer Configuration > Preferences > Control Panel Settings > Local Users and Groups**. Right-click in the right pane and select **New > Local Group**.

![GPO New Local Group Menu](../assets/screenshots/172-dc01-gpo-new-local-group-menu.png)

Set **Action: `Update`**, choose **Group name: `Administrators (built-in)`**, click **Add...**, enter **`CORE\DL_WorkStation_LocalAdmins`**, and click **OK**.

![GPO Local Admins Properties](../assets/screenshots/173-dc01-gpo-local-admins-properties.png)

Confirm **`Administrators (built-in)`** is listed with **Order: `1`** and **Action: `Update`**.

![GPO Local Admins Listed](../assets/screenshots/174-dc01-gpo-local-admins-listed.png)

---

### 4.3 Block Removable USB Storage Devices
In **`GPO_Workstation_Security`**, navigate to **Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access** and locate **`All Removable Storage classes: Deny all access`**.

![GPO Removable Storage Policy List](../assets/screenshots/175-dc01-gpo-removable-storage-policy-list.png)

Double-click **`All Removable Storage classes: Deny all access`**, select **Enabled**, click **Apply** > **OK**, and close the editor.

![GPO Removable Storage Deny Enabled](../assets/screenshots/176-dc01-gpo-removable-storage-deny-enabled.png)

---

## Step 5: Refresh Group Policy & Verify Mapped Drives (`Client-01`)

### 5.1 Run `gpupdate /force` as `sara.khan`
Power on **`Client-01`**, sign in as **`CORE\sara.khan`**, open **Command Prompt**, and run `gpupdate /force`. Confirm both **Computer Policy** and **User Policy** updates complete successfully.

![Client-01 gpupdate /force Success](../assets/screenshots/177-client01-gpupdate-force-success.png)

---

### 5.2 Confirm `HR Share (H:)` Auto-Maps in File Explorer
Open **This PC** in File Explorer and verify **`HR Share (H:)`** appears under **Network locations**.

![Client-01 Sara Khan HR Share Mapped](../assets/screenshots/178-client01-sara-khan-hr-drive-mapped.png)

---

### 5.3 Verify Write Access to `HR Share (H:)`
After verifying `GG_HR_Staff` is nested inside `DL_HR_Folder_Modify` and refreshing **`sara.khan`**'s Kerberos login token, open **`HR Share (H:)`** and create a test file (`hr-file.txt`). Confirm write/modify access succeeds.

![Client-01 HR Share Write Verified](../assets/screenshots/179-client01-hr-share-write-verified.png)

---

### 5.4 Verify Cross-Department Access Is Blocked (`\\DC-01\Finance`)
In the File Explorer address bar as **`sara.khan`**, navigate to **`\\DC-01\Finance`**. Confirm Windows displays **You do not have permission to access `\\DC-01\Finance`**, validating strict departmental isolation.

![Client-01 Finance Share Access Denied](../assets/screenshots/180-client01-finance-share-access-denied.png)

---

### 5.5 Verify Applied User GPO (`gpresult /r`)
Open **Command Prompt** as **`sara.khan`** and run `gpresult /r`. Confirm **`GPO_Map_HR_Drive`** appears under **USER SETTINGS > Applied Group Policy Objects** from **`DC-01.core.local`**.

![Client-01 Sara Khan gpresult /r](../assets/screenshots/181-client01-sara-khan-gpresult-r.png)

---

### 5.6 Verify Delegated Local Admin Elevation (`ali.raza`)
Sign out, log in to **`Client-01`** as **`CORE\ali.raza`**, and launch **Command Prompt (Run as administrator)**. Confirm the title bar displays **`Administrator: Command Prompt`**, proving `DL_WorkStation_LocalAdmins` applied via **`GPO_Workstation_Security`**.

![Client-01 Ali Raza Elevated Command Prompt](../assets/screenshots/182-client01-ali-raza-elevated-cmd.png)

---

## Step 6: Create Cold Baseline Snapshots (`Client-01` & `DC-01`)

### 6.1 Take `Client-01` Snapshot (`03-GPO-Drives-Verified`)
Gracefully shut down **`Client-01`**, open **VM > Snapshot > Snapshot Manager**, and capture a cold checkpoint named **`03-GPO-Drives-Verified`**.

![Client-01 Snapshot 03-GPO-Drives-Verified](../assets/screenshots/183-client01-snapshot-03-gpo-drives-verified.png)

---

### 6.2 Take `DC-01` Snapshot (`05-GPO-File-Permissions`)
Gracefully shut down **`DC-01`**, open **VM > Snapshot > Snapshot Manager**, and capture a cold checkpoint named **`05-GPO-File-Permissions`**.

![DC-01 Snapshot 05-GPO-File-Permissions](../assets/screenshots/184-dc01-snapshot-05-gpo-file-permissions.png)