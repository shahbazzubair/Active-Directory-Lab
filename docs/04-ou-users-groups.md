# Module 04: Organizational Units (OUs), Domain Users & Security Groups

**Objective:** Replace flat default Active Directory containers with a structured Organizational Unit (`OU`) hierarchy, provision departmental user accounts, implement Microsoft's **AGDLP** role-based access control (`RBAC`) model using nested security groups, delegate least-privilege Helpdesk permissions, and verify Kerberos group tokens and UAC boundaries on `Client-01`.

---

## Architecture & RBAC Blueprint

| Layer / Container | Object Name(s) | Scope / Role | Purpose |
| :--- | :--- | :--- | :--- |
| **Root OU** | `Core-Enterprise` | Top-Level OU | Separates enterprise objects from built-in AD containers |
| **Department OUs** | `IT`, `HR`, `Finance` | Under `Core-Enterprise\Departments` | Scopes user accounts for Group Policy and delegated administration |
| **Workstations OU** | `Workstations` (`CLIENT-01`) | Under `Core-Enterprise\Workstations` | Isolates client computers for workstation-level GPOs |
| **Global Groups** | `GG_IT_Admins`, `GG_IT_Helpdesk`, `GG_HR_Staff`, `GG_Finance_Staff` | Global / Security (`Groups\Global`) | Groups user accounts (`A`) by job role (`G`) |
| **Domain Local Groups** | `DL_Workstation_LocalAdmins`, `DL_HR_Folder_Modify`, `DL_Finance_Folder_Modify` | Domain Local / Security (`Groups\DomainLocal`) | Defines resource permissions (`DL` / `P`) for nested Global groups |

---

## Step 1: Build the Organizational Unit (OU) Hierarchy

### 1.1 Create `Core-Enterprise` and Sub-OUs (`dsa.msc`)
Open **Active Directory Users and Computers** (`dsa.msc`) on **`DC-01`**, right-click **`core.local`**, select **New > Organizational Unit**, and create **`Core-Enterprise`** (keeping **Protect container from accidental deletion** enabled). Inside `Core-Enterprise`, create three primary sub-OUs—**`Departments`**, **`Groups`**, and **`Workstations`**—and populate nested sub-OUs for **`IT`**, **`HR`**, **`Finance`**, **`Global`**, and **`DomainLocal`**.

![Create Organizational Unit Context Menu](../assets/screenshots/129-dc01-create-organizational-unit-menu.png)

---

### 1.2 Move `CLIENT-01` into `Core-Enterprise > Workstations`
Open the default **`Computers`** container, right-click **`CLIENT-01`**, select **Move...**, and relocate it into **`Core-Enterprise > Workstations`** so computer-targeted Group Policies can apply cleanly.

![OU Hierarchy and CLIENT-01 Moved to Workstations](../assets/screenshots/130-dc01-ou-hierarchy-client01-moved.png)

---

## Step 2: Provision Departmental Domain User Accounts

### 2.1 Create User Accounts (`IT`, `HR`, and `Finance` OUs)
Right-click **`Core-Enterprise > Departments > IT`**, select **New > User**, and provision **`Ali Raza`** (`ali.raza@core.local`) and **`Usman Tariq`** (`usman.tariq@core.local`). Repeat in **`HR`** for **`Sara Khan`** (`sara.khan@core.local`) and in **`Finance`** for **`Bilal Ahmed`** (`bilal.ahmed@core.local`).

![New User Wizard Ali Raza](../assets/screenshots/131-dc01-new-user-ali-raza.png)

---

### 2.2 Configure Lab Password Policy Flags
Set the standardized lab password, uncheck **User must change password at next logon**, and enable **Password never expires** so test credentials remain stable across modules.

![New User Password Options](../assets/screenshots/132-dc01-new-user-password-options.png)

---

### 2.3 Confirm User Object Summary
Review the user logon name and password flag summary on the final wizard screen and click **Finish**.

![New User Summary Screen](../assets/screenshots/133-dc01-new-user-summary-finish.png)

---

### 2.4 Verify Populated Department OUs
Select **`Core-Enterprise > Departments > IT`** and confirm both **`Ali Raza`** and **`Usman Tariq`** appear as active domain user objects (alongside `Sara Khan` in `HR` and `Bilal Ahmed` in `Finance`).

![IT OU Populated with Domain Users](../assets/screenshots/134-dc01-it-ou-users-populated.png)

---

## Step 3: Implement AGDLP Security Groups & Nesting

### 3.1 Create Global Security Groups (`Groups > Global`)
Navigate to **`Core-Enterprise > Groups > Global`**, select **New > Group**, choose **Group scope: Global** and **Group type: Security**, and create **`GG_IT_Admin`** (plus `GG_IT_Helpdesk`, `GG_HR_Staff`, and `GG_Finance_Staff`), adding each department's user(s) to their matching role group.

![New Global Security Group GG_IT_Admin](../assets/screenshots/135-dc01-new-global-group-gg-it-admin.png)

---

### 3.2 Verify Global Security Groups in `Groups > Global`
Select **`Core-Enterprise > Groups > Global`** and confirm all four role groups—**`GG_Finance_Staff`**, **`GG_HR_Staff`**, **`GG_IT_Admin`**, and **`GG_IT_Helpdesk`**—are created with **Security Group - Global** type.

![Global Security Groups Populated](../assets/screenshots/136-dc01-global-groups-populated.png)

---

### 3.3 Assign User Accounts to Global Role Groups (`GG_IT_Admin`)
Double-click **`GG_IT_Admin`** to open its **Properties** window and confirm **Group scope: Global** and **Group type: Security**.

![GG_IT_Admin Properties General Tab](../assets/screenshots/137-dc01-gg-it-admin-properties-general.png)

---

### 3.4 Resolve & Add User Object (`Ali Raza`)
Open the **Members** tab, click **Add...**, type **`ali.raza`**, click **Check Names** to resolve **`Ali Raza (ali.raza@core.local)`**, and click **OK**.

![Select Member Ali Raza](../assets/screenshots/138-dc01-gg-it-admin-select-member-ali-raza.png)

---

### 3.5 Verify Group Membership (`Members` & `Member Of` Tabs)
Confirm **`Ali Raza`** (`core.local/Core-Enterprise/Departments/IT`) is listed under the **Members** tab of **`GG_IT_Admin`**, and repeat for `Usman Tariq` (`GG_IT_Helpdesk`), `Sara Khan` (`GG_HR_Staff`), and `Bilal Ahmed` (`GG_Finance_Staff`).

![GG_IT_Admin Members Tab](../assets/screenshots/139-dc01-gg-it-admin-members-tab.png)

Opening **`Ali Raza Properties > Member Of`** confirms dual membership in **`Domain Users`** and **`GG_IT_Admin`**.

![Ali Raza Member Of Tab](../assets/screenshots/140-dc01-ali-raza-member-of-tab.png)

---

### 3.6 Create Domain Local Security Groups (`Groups > DomainLocal`)
Navigate to **`Core-Enterprise > Groups > DomainLocal`**, select **New > Group**, choose **Group scope: Domain local** and **Group type: Security**, and create **`DL_WorkStation_LocalAdmins`**, **`DL_HR_Folder_Modify`**, and **`DL_Finance_Folder_Modify`**.

![New Domain Local Group DL_WorkStation_LocalAdmins](../assets/screenshots/141-dc01-new-domain-local-group-workstation-admins.png)

---

### 3.7 Nest Global Groups Inside Domain Local Groups (AGDLP)
Open each Domain Local group's **Members** tab and nest the corresponding Global groups (`GG_IT_Admin` inside `DL_WorkStation_LocalAdmins`; `GG_HR_Staff` and `GG_IT_Admin` inside `DL_HR_Folder_Modify`; `GG_Finance_Staff` and `GG_IT_Admin` inside `DL_Finance_Folder_Modify`).

![DL_WorkStation_LocalAdmins Nested Members](../assets/screenshots/142-dc01-dl-workstation-localadmins-members.png)

Select **`Core-Enterprise > Groups > DomainLocal`** to verify all three Domain Local resource groups are present and active.

![Domain Local Security Groups Populated](../assets/screenshots/143-dc01-domain-local-groups-populated.png)

---

## Step 4: Delegate Least-Privilege Helpdesk Control

### 4.1 Select `GG_IT_Helpdesk` in Delegation of Control Wizard
Right-click **`Core-Enterprise > Departments`**, choose **Delegate Control...**, click **Add...**, type **`GG_IT_Helpdesk`**, click **Check Names**, and click **OK**.

![Delegate Control Select GG_IT_Helpdesk](../assets/screenshots/144-dc01-delegate-select-gg-it-helpdesk.png)

Confirm **`GG_IT_Helpdesk (CORE\GG_IT_Helpdesk)`** appears under **Selected users and groups**, then click **Next >**.

![Delegate Control Selected Users and Groups](../assets/screenshots/145-dc01-delegate-selected-users-groups.png)

---

### 4.2 Assign Scoped Password-Reset & Read Tasks
Select **Delegate the following common tasks**, check **Reset user passwords and force password change at next logon** and **Read all user information**, and click **Next >**.

![Delegate Control Common Tasks Selected](../assets/screenshots/146-dc01-delegate-common-tasks-selected.png)

---

### 4.3 Review Delegation Summary & Verify OU ACLs
Confirm the scope (`core.local/Core-Enterprise/Departments`) and delegate (`CORE\GG_IT_Helpdesk`), then click **Finish**.

![Delegation of Control Wizard Summary](../assets/screenshots/147-dc01-delegate-wizard-summary-finish.png)

Enable **View > Advanced Features** in `dsa.msc`, open **`Departments > Properties > Security`**, and verify **`GG_IT_Helpdesk (CORE\GG_IT_Helpdesk)`** is listed in the Access Control List (`ACL`).

![Departments OU Security ACL Verification](../assets/screenshots/148-dc01-departments-ou-security-permissions.png)

---

## Step 5: Verify Domain Logon & AGDLP Security Tokens (`Client-01`)

### 5.1 Sign In to `Client-01` as Standard HR User (`sara.khan`)
Boot **`Client-01`**, click **Other user**, and sign in with **`sara.khan`** (`CORE` domain) to verify standard workstation authentication.

![Client-01 Other User Sara Khan Logon](../assets/screenshots/149-client01-other-user-sara-khan-logon.png)

---

### 5.2 Inspect Active Kerberos Group Token (`whoami /upn` & `whoami /groups`)
Open Command Prompt as **`sara.khan`** and run `whoami /upn` alongside `whoami /groups | findstr /I "GG_ DL_"`. Confirm her token resolves **`sara.khan@core.local`** and inherits both **`CORE\GG_HR_Staff`** (Global Group) and **`CORE\DL_HR_Folder_Modify`** (Domain Local Group) automatically via AGDLP nesting.

![Client-01 Sara Khan whoami AGDLP Token](../assets/screenshots/150-client01-sara-khan-whoami-agdlp-token.png)

---

### 5.3 Verify Standard User UAC Elevation Block
Attempt to launch an elevated **Command Prompt (Run as administrator)** while signed in as a non-admin domain user (`sara.khan`). Confirm Windows intercepts the request with a **User Account Control (UAC)** administrator credential prompt (`Domain: CORE`), proving standard users cannot elevate privileges locally.

![Client-01 UAC Elevation Blocked](../assets/screenshots/151-client01-uac-elevation-blocked.png)

---

### 5.4 Verify Delegated Helpdesk Logon (`usman.tariq`)
Sign out, log in to **`Client-01`** as **`CORE\usman.tariq`**, and run `whoami /upn` and `whoami /groups | findstr /I "GG_ DL_"`. Confirm **`usman.tariq@core.local`** holds **`CORE\GG_IT_Helpdesk`** without inheriting Domain Local workstation admin or departmental file-share groups—validating strict least-privilege separation.

![Client-01 Usman Tariq whoami Helpdesk Token](../assets/screenshots/152-client01-usman-tariq-whoami-helpdesk-token.png)

---

## Step 6: Create Cold Baseline Snapshots (`DC-01` & `Client-01`)

### 6.1 Shut Down Both VMs & Take `DC-01` Snapshot (`04-OU-Users-Groups-RBAC`)
Gracefully shut down **`Client-01`** and **`DC-01`** so Active Directory database changes flush cleanly to disk. Select **`DC-01`**, open **VM > Snapshot > Snapshot Manager**, and capture a cold checkpoint named **`04-OU-Users-Groups-RBAC`**.

![DC-01 Snapshot 04-OU-Users-Groups-RBAC](../assets/screenshots/153-dc01-snapshot-04-ou-users-groups-rbac.png)

---

### 6.2 Take `Client-01` Snapshot (`02-Domain-Users-Verified`)
Select **`Client-01`** while powered off, open **VM > Snapshot > Snapshot Manager**, and capture a cold checkpoint named **`02-Domain-Users-Verified`**.

![Client-01 Snapshot 02-Domain-Users-Verified](../assets/screenshots/154-client01-snapshot-02-domain-users-verified.png)