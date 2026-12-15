# Module 03: DHCP Server Configuration & Windows 10 Client Domain Join

## Objective
Configure **`DC-01`** (`192.168.198.10`) as the authoritative **DHCP Server** for the `192.168.198.0/24` lab subnet (`Core-LAN-Pool`), provision a Windows 10 Pro/Enterprise workstation (**`Client-01`**), verify automated IP/DNS leasing, and join **`Client-01`** to the **`core.local`** Active Directory domain.

---

## Core Architecture & Network Parameters

| Parameter | Configuration Value | Purpose in Lab |
| :--- | :--- | :--- |
| **VMnet8 Built-in DHCP** | **Disabled** (`No`) | Prevents VMware's native NAT DHCP daemon from racing against `DC-01` and issuing conflicting leases. |
| **DHCP Scope Name** | `Core-LAN-Pool` | Identifies the primary IPv4 address pool for domain workstations on `192.168.198.0/24`. |
| **IPv4 Lease Range** | `192.168.198.50` – `192.168.198.150` | Reserves `.1`–`.49` for static infrastructure servers (`DC-01` at `.10`, gateway at `.2`) while dynamically leasing `.50`–`.150` to endpoints. |
| **DHCP Option 003 (Router)** | `192.168.198.2` | Configures VMware's NAT virtual gateway as the default route for internet access. |
| **DHCP Option 006 (DNS Server)** | `192.168.198.10` | Points all DHCP clients directly to `DC-01` for internal `core.local` SRV/A record resolution. |
| **DHCP Option 015 (Domain Name)** | `core.local` | Assigns the connection-specific DNS suffix so clients resolve single-label hostnames (`dc-01`) automatically. |

---

## Step 1: Disable VMware Built-in DHCP on `VMnet8`

### 1.1 Open VMware Virtual Network Editor
In VMware Workstation Pro's top menu bar, click **Edit > Virtual Network Editor** (click **Change Settings** in the bottom-right corner and approve the UAC elevation prompt).

![Open Virtual Network Editor](../assets/screenshots/70-edit-virtual-network-editor.png)

---

### 1.2 Inspect `VMnet8` NAT Settings
Select **`VMnet8`** (`NAT`, Subnet `192.168.198.0`) and note that **Use local DHCP service to distribute IP address to VMs** is enabled by default.

![VMnet8 Default DHCP Enabled](../assets/screenshots/71-vmnet8-dhcp-enabled-before.png)

---

### 1.3 Disable VMware's Local DHCP Service
Uncheck **Use local DHCP service to distribute IP address to VMs** and click **OK**. Confirm the **DHCP** column for `VMnet8` clears, guaranteeing that **`DC-01`** acts as the sole DHCP server on the subnet.

![VMnet8 Local DHCP Disabled](../assets/screenshots/72-vmnet8-dhcp-disabled-after.png)

---

## Step 2: Install & Authorize the DHCP Server Role on `DC-01`

### 2.1 Launch Add Roles and Features Wizard
Power on **`DC-01`**, sign in as **`CORE\Administrator`**, open **Server Manager > Manage > Add Roles and Features**, keep **Role-based or feature-based installation** selected, and click **Next >**.

![Select Installation Type for DHCP](../assets/screenshots/73-dhcp-select-installation-type.png)

---

### 2.2 Select Destination Server (`DC-01.core.local`)
Verify **`DC-01.core.local`** (`192.168.198.10`) is highlighted in the Server Pool and click **Next >**.

![Select Destination Server DC-01](../assets/screenshots/74-dhcp-select-destination-server.png)

---

### 2.3 Select the DHCP Server Role
Check **DHCP Server**, click **Add Features** when prompted to include the DHCP management console tools, and click **Next >** through the **Features** screen.

![Select DHCP Server Role](../assets/screenshots/75-dhcp-select-server-role.png)

---

### 2.4 Review DHCP Server Role Notes
Review the architectural prerequisites on the **DHCP Server** summary screen (confirming `DC-01` uses a static IPv4 address) and click **Next >**.

![DHCP Server Role Overview](../assets/screenshots/76-dhcp-role-overview.png)

---

### 2.5 Confirm Installation Selections
Check **Restart the destination server automatically if required** and click **Install**.

![Confirm DHCP Installation Selections](../assets/screenshots/77-dhcp-confirm-installation.png)

---

### 2.6 Complete DHCP Role Installation
Wait for the installation progress bar to display **`Configuration required. Installation succeeded on DC-01.core.local.`** and click **Close** (or click **Complete DHCP configuration** directly from the results pane).

![DHCP Installation Succeeded](../assets/screenshots/78-dhcp-installation-succeeded.png)

---

### 2.7 Launch DHCP Post-Install Configuration Wizard
Click the **Notifications** flag icon in the Server Manager command bar and click **Complete DHCP configuration**.

![Launch Post-Deployment DHCP Configuration](../assets/screenshots/79-dhcp-post-deploy-notification.png)

---

### 2.8 Review Security Groups & Authorization Scope
Review the post-install tasks (`DHCP Administrators` and `DHCP Users` security group creation plus Active Directory authorization) and click **Next >**.

![DHCP Post-Install Wizard Description](../assets/screenshots/80-dhcp-post-install-description.png)

---

### 2.9 Authorize `DC-01` Using Domain Administrator Credentials
Keep **Use the following user's credentials** set to **`CORE\Administrator`** and click **Commit** to register `DC-01` as an authorized DHCP server in Active Directory.

![Authorize DHCP Server in AD DS](../assets/screenshots/81-dhcp-post-install-authorization.png)

---

### 2.10 Verify Post-Install Summary
Confirm both **Creating security groups** and **Authorizing DHCP server** report **Done**, then click **Close**.

![DHCP Post-Install Summary Done](../assets/screenshots/82-dhcp-post-install-summary.png)

---

## Step 3: Create & Activate the `Core-LAN-Pool` IPv4 Scope

### 3.1 Open the DHCP Management Console
In Server Manager, click **Tools > DHCP** to launch the DHCP management console.

![Open DHCP Console from Server Manager Tools](../assets/screenshots/83-server-manager-tools-dhcp.png)

---

### 3.2 Restart the DHCP Server Service
Right-click **`dc-01.core.local`** and select **All Tasks > Restart** so the newly created `DHCP Administrators` and `DHCP Users` security groups take effect immediately.

![Restart DHCP Server Service](../assets/screenshots/84-dhcp-restart-service.png)

---

### 3.3 Launch the New Scope Wizard
Expand **`dc-01.core.local`**, right-click **IPv4**, and select **New Scope...**.

![Launch IPv4 New Scope Wizard](../assets/screenshots/85-dhcp-ipv4-new-scope-menu.png)

---

### 3.4 Define Scope Name (`Core-LAN-Pool`)
Enter **`Core-LAN-Pool`** as the scope name and click **Next >**.

![Configure DHCP Scope Name](../assets/screenshots/86-dhcp-scope-name.png)

---

### 3.5 Configure IPv4 Address Range
Set the lease pool from **`192.168.198.50`** to **`192.168.198.150`** with subnet mask **`255.255.255.0`** (Length **`24`**) and click **Next >**.

![Configure DHCP IPv4 Address Pool Range](../assets/screenshots/87-dhcp-scope-ip-range.png)

---

### 3.6 Skip Exclusions & Subnet Delay
Leave **Excluded address range** empty and **Subnet delay** at `0` ms, then click **Next >**.

![Skip DHCP Exclusions and Delay](../assets/screenshots/88-dhcp-scope-exclusions-delay.png)

---

### 3.7 Set DHCP Lease Duration
Keep the default lease duration of **`8` days** and click **Next >**.

![Set DHCP Lease Duration](../assets/screenshots/89-dhcp-scope-lease-duration.png)

---

### 3.8 Choose to Configure DHCP Options Now
Select **Yes, I want to configure these options now** and click **Next >**.

![Configure DHCP Scope Options Now](../assets/screenshots/90-dhcp-configure-options-now.png)

---

### 3.9 Configure Router (Default Gateway) — Option 003
Enter VMware's NAT gateway IP **`192.168.198.2`**, click **Add**, and click **Next >**.

![Configure DHCP Router Default Gateway](../assets/screenshots/91-dhcp-option-router-gateway.png)

---

### 3.10 Verify Domain Name & DNS Server — Options 015 & 006
Confirm **Parent domain** is pre-populated as **`core.local`** and **`192.168.198.10`** (`DC-01`) is listed under DNS servers, then click **Next >**.

![Verify DHCP Domain Name and DNS Server](../assets/screenshots/92-dhcp-option-domain-dns.png)

---

### 3.11 Skip Legacy WINS Servers
Leave **WINS Servers** blank and click **Next >**.

![Skip DHCP WINS Servers](../assets/screenshots/93-dhcp-option-wins-blank.png)

---

### 3.12 Activate the Scope Immediately
Select **Yes, I want to activate this scope now**, click **Next >**, and click **Finish**.

![Activate DHCP Scope Now](../assets/screenshots/94-dhcp-activate-scope-now.png)

---

### 3.13 Verify Active `Core-LAN-Pool` Scope in DHCP Console
Expand **`IPv4`** in the DHCP console and verify **`Scope [192.168.198.0] Core-LAN-Pool`** shows active green status badges with no down-arrow warnings.

![Verify Active Core-LAN-Pool Scope](../assets/screenshots/95-dhcp-scope-active-console.png)

---

## Step 4: Provision the Windows 10 Client VM (`Client-01`)

### 4.1 Launch New Virtual Machine Wizard
With **`DC-01`** running in the background, click **File > New Virtual Machine...** in VMware Workstation Pro, select **Custom (advanced)**, and click **Next >**.

![Client-01 VM Configuration Type](../assets/screenshots/96-client01-vm-config-type.png)

---

### 4.2 Select Hardware Compatibility
Keep **Workstation 17.5 or later** selected and click **Next >**.

![Client-01 Hardware Compatibility](../assets/screenshots/97-client01-hardware-compatibility.png)

---

### 4.3 Choose Deferred OS Installation
Select **I will install the operating system later** and click **Next >** so VMware creates a blank virtual disk without triggering Easy Install overrides.

![Client-01 Install OS Later](../assets/screenshots/98-client01-install-os-later.png)

---

### 4.4 Select Guest Operating System (`Windows 10 x64`)
Select **Microsoft Windows** with Version set to **Windows 10 x64** and click **Next >**.

![Client-01 Select Guest OS](../assets/screenshots/99-client01-select-guest-os.png)

---

### 4.5 Configure VM Name & Dedicated Storage Path
Name the VM **`Client-01`** and set its location to a dedicated subfolder **`D:\VMs\Client-01`**, then click **Next >**.

![Client-01 VM Name and Location](../assets/screenshots/100-client01-vm-name-location.png)

---

### 4.6 Select Firmware Type (`UEFI`)
Select **UEFI** (leaving Secure Boot unchecked for clean lab boot compatibility) and click **Next >**.

![Client-01 Firmware Type UEFI](../assets/screenshots/101-client01-firmware-type-uefi.png)

---

### 4.7 Allocate Processor Cores (`2` vCPUs)
Assign **1** processor with **2** cores per processor (`2` total cores) and click **Next >**.

![Client-01 Processor Configuration](../assets/screenshots/102-client01-processor-allocation.png)

---

### 4.8 Allocate Memory (`2048 MB`)
Set memory to **`2048 MB` (`2 GB`)** so both `DC-01` (`3 GB`) and `Client-01` (`2 GB`) run concurrently without host memory contention, then click **Next >**.

![Client-01 Memory Allocation](../assets/screenshots/103-client01-memory-allocation.png)

---

### 4.9 Select Network Connection (`NAT` on `VMnet8`)
Select **Use network address translation (NAT)** so `Client-01` attaches to `VMnet8` alongside `DC-01` and receives IP leases from `Core-LAN-Pool`, then click **Next >**.

![Client-01 Network Type NAT](../assets/screenshots/104-client01-network-type-nat.png)

---

### 4.10 Keep Default I/O Controller (`LSI Logic SAS`)
Keep **LSI Logic SAS (Recommended)** selected and click **Next >**.

![Client-01 I/O Controller Type](../assets/screenshots/105-client01-io-controller-type.png)

---

### 4.11 Select Virtual Disk Type (`NVMe`)
Keep **NVMe (Recommended)** selected and click **Next >**.

![Client-01 Virtual Disk Type](../assets/screenshots/106-client01-virtual-disk-type.png)

---

### 4.12 Create a New Virtual Disk
Select **Create a new virtual disk** and click **Next >**.

![Client-01 Select Create New Virtual Disk](../assets/screenshots/107-client01-select-create-disk.png)

---

### 4.13 Specify Disk Capacity (`40 GB` Single File)
Set **Maximum disk size (GB)** to **`40.0`**, select **Store virtual disk as a single file**, and click **Next >**.

![Client-01 Disk Capacity 40GB](../assets/screenshots/108-client01-disk-capacity-40gb.png)

---

### 4.14 Confirm Virtual Disk Filename (`Client-01.vmdk`)
Verify the disk filename **`Client-01.vmdk`** inside `D:\VMs\Client-01` and click **Next >**.

![Client-01 Virtual Disk Filename](../assets/screenshots/109-client01-disk-file-name.png)

---

### 4.15 Mount Windows 10 ISO via Customize Hardware
Click **Customize Hardware...**, select **New CD/DVD (SATA)**, choose **Use ISO image file**, browse to your Windows 10 ISO (`D:\W10PRO.OFF21.ENU.MAR2023.ISO`), confirm **Connect at power on** is checked, and click **Close**.

![Client-01 Mount Windows 10 ISO](../assets/screenshots/110-client01-customize-hardware-iso.png)

---

### 4.16 Review VM Summary & Finish Provisioning
Verify the final hardware summary (`40 GB` disk, `2048 MB` RAM, `2` CPU cores, `NAT` network adapter) and click **Finish**.

![Client-01 Ready to Create Summary](../assets/screenshots/111-client01-ready-to-create-summary.png)

---

### 4.17 Boot Windows 10 Setup & Confirm Regional Settings
Power on **`Client-01`**, boot from the mounted ISO, verify **Language**, **Time and currency format**, and **Keyboard** are set to **English (United States) / US**, and click **Next**.

![Client-01 Windows Setup Language](../assets/screenshots/112-client01-windows-setup-language.png)

---

### 4.18 Start Windows 10 Installation
Click **Install now** to launch the Windows 10 Pro installation routine.

![Client-01 Windows Setup Install Now](../assets/screenshots/113-client01-windows-setup-install-now.png)

---

### 4.19 Accept Microsoft Software License Terms
Check **I accept the license terms** and click **Next**.

![Client-01 Accept License Terms](../assets/screenshots/114-client01-license-terms.png)

---

### 4.20 Choose Custom Clean Installation
Select **Custom: Install Windows only (advanced)** to perform a clean installation on the unallocated virtual disk.

![Client-01 Custom Installation Type](../assets/screenshots/115-client01-custom-install-type.png)

---

### 4.21 Partition & Format Drive 0 (`40.0 GB`)
Select **Drive 0 Unallocated Space (40.0 GB)** and click **Next** to automatically initialize the GPT/EFI system partitions and begin copying Windows files.

![Client-01 Disk Partition Selection](../assets/screenshots/116-client01-disk-partition-selection.png)

---

### 4.22 Monitor Windows 10 Installation Progress
Wait for Windows Setup to complete **Copying Windows files**, **Getting files ready for installation**, **Installing features**, and **Installing updates** before automatic reboot.

![Client-01 Windows 10 Installation Progress](../assets/screenshots/117-client01-windows-installing-progress.png)

---

### 4.23 First Boot & Hardware Initialization
Allow Windows 10 to complete post-install device setup (**Getting ready**) and reboot into the Out-of-Box Experience (OOBE).

![Client-01 First Boot Getting Ready](../assets/screenshots/118-client01-first-boot-getting-ready.png)

---

### 4.24 Create Local Staging Account (`LocalAdmin`)
During OOBE, select **Domain join instead** (or offline account) and create a local administrator account named **`LocalAdmin`** to stage network settings before joining `core.local`.

![Client-01 OOBE LocalAdmin Account](../assets/screenshots/119-client01-oobe-local-admin-account.png)

---

### 4.25 Sign In to Windows 10 Desktop
Complete OOBE privacy prompts and verify **`Client-01`** loads cleanly to the Windows 10 Pro desktop.

![Client-01 Windows 10 Desktop Ready](../assets/screenshots/120-client01-windows-desktop-ready.png)

---

## Step 5: Verify DHCP Lease, DNS Resolution & Join `core.local`

### 5.1 Confirm Network Discovery on `core.local`
When Windows detects the `core.local` DHCP connection suffix and prompts for network discoverability, click **Yes** to set the network profile to Private/Domain-ready.

![Client-01 Network Profile core.local](../assets/screenshots/121-client01-network-profile-core-local.png)

---

### 5.2 Rename Host to `Client-01` & Verify DHCP / DNS via CLI
Rename the workstation to **`Client-01`** (rebooting if prompted), open Command Prompt, and run `ipconfig /all` and `nslookup core.local` to verify:
* **Host Name:** `Client-01`
* **IPv4 Address:** `192.168.198.50` (first lease from `Core-LAN-Pool`)
* **Subnet Mask:** `255.255.255.0`
* **Default Gateway:** `192.168.198.2`
* **DHCP Server & DNS Server:** `192.168.198.10`
* **`nslookup core.local`:** Resolves `core.local` directly via `dc-01.core.local` (`192.168.198.10`)

![Client-01 ipconfig and nslookup Verification](../assets/screenshots/122-client01-ipconfig-nslookup-verification.png)

---

### 5.3 Join `Client-01` to the `core.local` Domain
Open **System Properties** (`sysdm.cpl`), click **Change...**, select **Domain**, enter **`core.local`**, authenticate with **`CORE\Administrator`**, and confirm the **"Welcome to the core.local domain."** dialog before restarting.

![Client-01 Domain Join Welcome Dialog](../assets/screenshots/123-client01-domain-join-welcome.png)

---

### 5.4 Sign In with Domain Credentials & Verify `whoami`
After rebooting, click **Other user**, sign in as **`CORE\Administrator`**, open Command Prompt, and run `whoami` to verify active domain authentication (`core\administrator`).

![Client-01 Domain Administrator whoami Verification](../assets/screenshots/124-client01-domain-admin-whoami.png)

---

### 5.5 Verify `CLIENT-01` Computer Object in Active Directory (`DC-01`)
Switch back to **`DC-01`**, open **Active Directory Users and Computers** (`dsa.msc`), select the **`Computers`** container under **`core.local`**, and confirm **`CLIENT-01`** is registered as a domain-joined computer account.

![DC-01 ADUC Computers Container CLIENT-01](../assets/screenshots/125-dc01-aduc-computers-client01.png)

---

### 5.6 Verify Active DHCP Lease in `DC-01` DHCP Console
Open **DHCP Manager** (`dhcpmgmt.msc`) on **`DC-01`**, navigate to **IPv4 > Scope [192.168.198.0] > Address Leases**, and confirm **`192.168.198.50`** is actively leased to **`Client-01.core.local`**.

![DC-01 DHCP Address Leases Client-01](../assets/screenshots/126-dc01-dhcp-address-leases-client01.png)

---

## Step 6: Create Cold Baseline Snapshots (`DC-01` & `Client-01`)

### 6.1 Shut Down Both VMs & Take `DC-01` Snapshot (`03-DHCP-Client-Joined`)
Gracefully shut down both `Client-01` and `DC-01` so all Active Directory and DHCP database transactions flush cleanly to disk. Select **`DC-01`**, open **VM > Snapshot > Snapshot Manager**, and take a cold snapshot named **`03-DHCP-Client-Joined`**.

![DC-01 Snapshot 03-DHCP-Client-Joined](../assets/screenshots/127-dc01-snapshot-03-dhcp-client-joined.png)

---

### 6.2 Take `Client-01` Baseline Snapshot (`01-Domain-Joined-Baseline`)
Select **`Client-01`** while powered off, open **VM > Snapshot > Snapshot Manager**, and take its initial cold baseline snapshot named **`01-Domain-Joined-Baseline`**.

![Client-01 Snapshot 01-Domain-Joined-Baseline](../assets/screenshots/128-client01-snapshot-01-domain-joined-baseline.png)