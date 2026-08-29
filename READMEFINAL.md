# Windows Server 2022 Administration Lab

Hands-on lab deploying and administering Windows Server 2022 in a Hyper-V lab environment: member server deployment and domain join, Active Directory user/group management, NTFS + share permissions, storage quotas (FSRM), print management, and a Server Core deployment.

## Lab Infrastructure

| Machine | Role | IPv4 | IPv6 | Domain |
|---|---|---|---|---|
| ASSIGN1-DC1 | Domain Controller | 172.16.0.15/16 | FD00:1::172:16:0:15/64 | assign1.local |
| ASSIGN1-CLIENT | Windows 11 Domain Client | 172.16.0.100/16 | FD00:1::172:16:0:100/64 | assign1.local (joined) |
| S-MEMBER01 | Member Server (Server 2022, Desktop Experience) | 172.16.0.20/16 | fd00:1::172:16:0:20/64 | assign1.local (joined) |
| C-CORE01 | Core Server (Server 2022, Server Core) | 172.16.0.21/16 | fd00:1::172:16:0:21/64 | assign1.local (joined) |

All VMs run on Hyper-V, on an isolated static virtual switch (`Isolated 1 (STATIC)`), with dynamic memory (1024 MB startup / 512 MB min / 4096 MB max) and 2 virtual CPUs.

## Objectives

1. Deploy a Windows Server 2022 member server in Hyper-V and join it to an existing AD domain
2. Manage local vs. domain user accounts and identity (`whoami`, UPNs, password resets)
3. Design and implement a shared-folder structure with layered share + NTFS permissions, security groups, and access-based enumeration
4. Enforce storage limits with FSRM hard quotas and validate usage reporting
5. Deploy and secure a shared network printer through Print Management
6. Deploy a Server Core instance and administer it entirely from the command line / PowerShell

---

## 1. Deploy a Member Server

Created a new Hyper-V VM (`S-MEMBER01`), installed Server 2022 Datacenter (Desktop Experience), and configured it as a domain-joined member server.

**Hyper-V VM config:**
- 2 virtual processors
- Dynamic memory: 1024 MB startup / 512 MB min / 4096 MB max
- Network: `Isolated 1 (STATIC)` virtual switch
- Static IPv4: `172.16.0.20/16`, gateway `172.16.0.1`
- Static IPv6: `fd00:1::172:16:0:20/64`, gateway `fd00:1::172:16:00:1`
- DNS pointed at the domain controller (both IPv4 and IPv6) so the domain join could resolve

Static IP + DNS is set on the adapter *after* Windows is installed, not in the Hyper-V VM settings.

Once networking was in place, the server was renamed and joined to `assign1.local` via **Server Manager → Local Server → Workgroup → Change**.

**Verification (screen capture requirements):**
- `ipconfig /all` — confirmed IPv4, IPv6, gateway, and DNS
- `hostname` — confirmed the server name matches `S-MEMBER01`
- Server Manager → Local Server — confirmed domain membership + OS version
- Active Directory Users and Computers on the DC — confirmed the computer object appears under `assign1.local`

---

## 2. User Accounts

Compared local vs. domain identity using `whoami` and `whoami /upn` across two accounts:

- **Larry Baker (local account)** — logged in as `.\lbaker`. `whoami` shows the local machine account; `whoami /upn` doesn't return a real UPN since local accounts aren't domain identities.
- **Anna Johnson (domain account)** — logged in as `assign1\ajohnson`. `whoami` returns `assign1\ajohnson`; `whoami /upn` returns `ajohnson@assign1.com`.

Also handled account lifecycle tasks from the DC (AD Users and Computers):
- **Password reset** on Anna Johnson's account with **"User must change password at next logon"** enforced
- **Account disable** on Anna Johnson's account

---

## 3. Shared Folders and Permissions

Built a two-tier share structure on the member server following least-privilege, using **share permissions = `Everyone: Full Control`** and letting **NTFS permissions do the real access control** (the standard best practice when share and NTFS permissions overlap).

**Shares created:**
| Path | Share name | Notes |
|---|---|---|
| `C:\CorporateFiles` | `Files` | Access-based enumeration enabled |
| `C:\PrivateFiles` | `Private$` | Hidden share (`$` suffix), not enumerable via normal browsing |

**Security groups (nested):**
- `All Staff` ← `Sales`, `Marketing`, `IT Services` (nested membership for root-level "list only" access)

**NTFS permission layout:**
| Folder | Group | Access |
|---|---|---|
| `CorporateFiles` (root) | All Staff | List folder / read data only, this folder only |
| `CorporateFiles` (root) | IT Services | Modify + Change Permissions, this folder/subfolders/files |
| `CorporateFiles` (root) | Administrators / SYSTEM | Full Control |
| `CorporateFiles\Sales` | Sales | Modify |
| `CorporateFiles\Sales` | IT Services | Modify + Change Permissions |
| `CorporateFiles\Marketing` | Marketing | Modify |
| `PrivateFiles` | IT Services, Administrators, SYSTEM only | Full Control |

Access-based enumeration was turned on for the `Files` share so users only ever see the folders they actually have permission to.

NTFS Advanced Permissions were reviewed to confirm principal, scope ("Applies to"), and effective permissions at the root level.

**Client-side verification:**
- Logged into the domain client as a Sales user → opened `\\S-MEMBER01\Files` via UNC path, confirmed with `whoami /upn`
- Logged in as an IT Services user → opened the hidden `\\S-MEMBER01\Private$` via direct UNC path (hidden shares don't show up in normal browsing), confirmed with `whoami /upn`

---

## 4. Storage Quotas (FSRM)

Installed the **File Server Resource Manager** role, then created a hard quota template and applied it to the `Sales` folder:

- **Template:** `Quota 2GB-Hard-Limit` — 2 GB space limit
- **Type:** Hard quota (**"Do not allow users to exceed limit"**) — blocks writes once the limit is hit, vs. a soft quota which only warns
- **Applied to:** `C:\CorporateFiles\Sales`

Tested by logging in as a Sales user on the client and adding 1+ MB of files into the Sales share, then ran a **Storage Reports → Quota Usage** report against the folder to confirm the assignment and usage.

---

## 5. Print Management

Installed **Print and Document Services**, then set up a shared printer for the Sales team using a **Local Port** pointed at a text file — a simple way to simulate print output without physical hardware:

- Port: **Local Port** → `C:\PrintQueue\Sales.txt`
- Printer: `Sales Printer`, shared

**Permissions on the printer's Security tab** (delegated separately from NTFS/share permissions):

| Group | Access |
|---|---|
| Sales | Print only |
| IT Services | Manage this printer + Manage documents |
| Administrators | Manage this printer + Manage documents |
| Everyone / Authenticated Users | Removed |

**Test:** Logged into the client as a Sales user, connected to `\\S-MEMBER01\Sales Printer`, printed a test page from Notepad, then verified the job landed in `C:\PrintQueue\Sales.txt` on the member server.

---

## 6. Deploy a Core Server

Deployed a second VM (`C-CORE01`) running **Server 2022 Datacenter — Server Core** (no GUI), administered entirely through PowerShell and `sconfig`:

- Renamed via `sconfig` → Computer Name
- Static IPv4 via:
  ```powershell
  New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 172.16.0.21 -PrefixLength 16 -DefaultGateway 172.16.0.1
  ```
- Static IPv6 via:
  ```powershell
  New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress fd00:1::172:16:0:21 -PrefixLength 64 -DefaultGateway fd00:1::172:16:0:1
  ```
- DNS pointed at the DC (both stacks):
  ```powershell
  Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.0.15,fd00:1::172:16:0:15
  ```
- Joined to the domain:
  ```powershell
  Add-Computer -DomainName assign1.local
  Restart-Computer
  ```

**Verification (screen capture requirements):**
- `ipconfig /all` — IPv4, IPv6, gateway, DNS
- `hostname` + `Test-Path "$env:windir\explorer.exe"` → returns `False`, proving no Explorer/GUI shell is present (the defining trait of Server Core vs. Desktop Experience)
- `systeminfo` — confirmed hostname, OS version, and domain membership (`assign1.local`)

---

## Skills Demonstrated

- Hyper-V virtual machine provisioning and network isolation
- Windows Server domain join, static dual-stack (IPv4/IPv6) networking, DNS configuration
- Active Directory user/group administration, local vs. domain identity, credential lifecycle (reset/disable)
- Layered share + NTFS permission design, nested security groups, hidden shares, access-based enumeration
- File Server Resource Manager (FSRM) storage quota templates and usage reporting
- Print Management: shared printers, local ports, delegated print-queue permissions
- Server Core administration via PowerShell and `sconfig` with no GUI

## Resume Bullet Points

- Deployed and administered a Windows Server 2022 environment in Hyper-V, including domain-joined member and Server Core instances with dual-stack static networking
- Designed a least-privilege file share structure using nested AD security groups, layered NTFS/share permissions, and access-based enumeration across departmental folders
- Implemented hard storage quotas via File Server Resource Manager (FSRM) and validated enforcement with usage reporting
- Configured and secured a shared network printer with delegated print-queue management permissions via Print Management
