# Windows Server 2022 Enterprise Active Directory & Network Lab

A hands-on System and Network Administration lab built in **VMware Workstation Pro 17** using **Windows Server 2022** and **Windows 10 Pro** (`core.local`). Each module includes step-by-step GUI walkthroughs with visual verification, architectural rationale, and troubleshooting notes.

---

## Lab Network Architecture

| Hostname | Role | OS | IPv4 Address | Subnet Mask | Default Gateway | DNS Servers |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`DC-01`** | Primary Domain Controller, DNS, DHCP, File Server | Windows Server 2022 Standard | `192.168.198.10` (Static) | `255.255.255.0` | `192.168.198.2` | `127.0.0.1`, `8.8.8.8` |
| **`Client-01`** | Domain-Joined Enterprise Workstation | Windows 10 Pro (`x64`) | `192.168.198.50` (DHCP) | `255.255.255.0` | `192.168.198.2` | `192.168.198.10` |

---

## Lab Modules

| Module | Topic | Documentation | Status |
| :--- | :--- | :--- | :--- |
| **Module 01** | VM Provisioning, Static IP & Server Baseline | [01-server-baseline.md](./docs/01-server-baseline.md) | Completed |
| **Module 02** | Active Directory Domain Services (AD DS) & DNS Setup | [02-adds-dns-setup.md](./docs/02-adds-dns-setup.md) | Completed |
| **Module 03** | DHCP Server Configuration & Windows 10 Client Domain Join | [03-dhcp-client-join.md](./docs/03-dhcp-client-join.md) | Completed |
| **Module 04** | Organizational Units (OUs), Domain Users & Security Groups (AGDLP) | [04-ou-users-groups.md](./docs/04-ou-users-groups.md) | Completed |
| **Module 05** | Group Policy Hardening & File Server Permissions | [05-gpo-file-permissions.md](./docs/05-gpo-file-permissions.md) | Completed |

---

## Repository Structure

```text
Active-Directory-Lab/
├── README.md                  # Lab overview, network table, and module index
├── assets/
│   └── screenshots/           # Step-by-step verification screenshots
└── docs/
    ├── 01-server-baseline.md
    ├── 02-adds-dns-setup.md
    ├── 03-dhcp-client-join.md
    ├── 04-ou-users-groups.md
    └── 05-gpo-file-permissions.md
```