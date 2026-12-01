# # Windows Server File Server & Active Directory Integration

## Project Overview

Designed and deployed a centralized Windows Server 2022 file server integrated with an existing Active Directory domain. The project focused on implementing departmental file sharing, role-based access control, centralized drive mapping, access-based folder enumeration, and file recovery using Volume Shadow Copies.

The environment simulates a business network where employees access shared resources based on their department membership.

## Lab Environment

| Component | Configuration |
|---|---|
| File Server | Windows Server 2022 — FS01 |
| Domain Controller | DC01 |
| Active Directory Domain | companyx.local |
| Virtualization | Oracle VirtualBox |
| File System | NTFS |
| File Server Role | File and Storage Services |
| Shared Storage | C:\Shares |
| Client | Windows 11 |

## Implementation

### 1. Windows Server Deployment & Domain Integration
- Deployed a dedicated Windows Server 2022 virtual machine named FS01.
- Configured network connectivity and joined FS01 to the existing `companyx.local` Active Directory domain.
- Installed and configured Windows File Server services.
- Created a centralized directory structure for departmental file storage.

### 2. Departmental File Sharing & Access Control
Created six departmental folders under `C:\Shares`:

- HR
- IT
- Finance
- Accounting
- Engineering
- Payroll

Configured a consolidated SMB share accessible through `\\FS01\Departments`.

Implemented layered access controls using:
- Active Directory security groups.
- NTFS folder permissions.
- SMB share permissions.
- Least-privilege access principles.
- Access-Based Enumeration (ABE).

Configured department-specific Modify permissions while reserving administrative Full Control for designated administrators.

### 3. Group Policy Drive Mapping
Created and linked a Group Policy Object named `Department Network Drive Mapping`.

Configured Group Policy Preferences to automatically map departmental network drives based on Active Directory security group membership.

| Department | Drive | Network Path |
|---|---|---|
| HR | H: | `\\FS01\Departments\HR` |
| IT | I: | `\\FS01\Departments\IT` |
| Finance | F: | `\\FS01\Departments\Finance` |
| Accounting | A: | `\\FS01\Departments\Accounting` |
| Engineering | E: | `\\FS01\Departments\Engineering` |
| Payroll | P: | `\\FS01\Departments\Payroll` |

Used item-level targeting to ensure users received only the drive mappings associated with their department.

### 4. Access-Based Enumeration
Enabled Access-Based Enumeration on the consolidated SMB share.

Configured parent-folder traversal permissions and department-specific NTFS permissions to prevent unauthorized users from viewing departmental folders.

Tested with a dedicated HR account to verify that:
- The user could access the HR directory.
- Other departmental folders were hidden.
- Direct attempts to access unauthorized departmental paths were denied.

### 5. Volume Shadow Copies & File Recovery
Configured Windows Volume Shadow Copy Service (VSS) to provide recovery points for files stored on the file server.

Implementation included:
- Allocated a 5 GB Shadow Copy storage limit.
- Configured scheduled snapshots twice daily at 7:00 AM and 7:00 PM.
- Created and verified manual snapshots.
- Tested the Previous Versions recovery feature from a Windows client.

**Recovery validation:**

Created a test text file on the HR network drive, captured a snapshot, modified the file, and successfully restored its original contents using the Previous Versions tab.

## Testing & Validation

| Test | Result |
|---|---|
| Domain connectivity | Successful |
| SMB share access | Successful |
| Departmental NTFS permissions | Successful |
| SMB share permissions | Successful |
| Group Policy drive mapping | Successful |
| HR user access to HR folder | Successful |
| HR user access to Finance folder | Denied |
| Access-Based Enumeration | Successful |
| File creation from client | Successful |
| File visibility from another client | Successful |
| Shadow Copy creation | Successful |
| Previous Versions recovery | Successful |

## Skills Demonstrated

- Windows Server 2022 Administration
- Active Directory Domain Services
- Active Directory Security Groups
- NTFS Permissions and Access Control
- SMB File Sharing
- Group Policy Management
- Group Policy Preferences
- Access-Based Enumeration
- Volume Shadow Copy Service
- File Recovery and Troubleshooting
- PowerShell Administration
- Virtualized Infrastructure Management

## Future Improvements

Potential enhancements to expand the environment include:

- Configure centralized file access auditing.
- Integrate FS01 with Veeam backup infrastructure.
- Implement scheduled off-server backups.
- Explore Azure Arc for hybrid server management.
- Integrate cloud storage and hybrid infrastructure services.

**Note:** Shadow Copies provide local recovery points, not independent backups. A failure of the underlying storage could affect both the original files and their snapshots.
