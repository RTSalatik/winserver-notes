
# Windows Server & Active Directory Troubleshooting Notes

Quick reference for diagnosing and fixing common issues in Windows Server 2019/2022, Active Directory (AD DS), DNS, and GPO.

## 1. Client Fails to Join Domain ("The specified domain either does not exist or could not be contacted")

**Cause:** The client cannot reach the Domain Controller via DNS or points to an external DNS server instead of the local DC.

**Fix:**
1. Check network configuration (`ipconfig /all`). Make sure the DNS Servers field contains only the Domain Controller IP address (no `8.8.8.8` or router IP).
2. Test domain name resolution:
   ```cmd
   nslookup corp.local
   ```
3. Flush DNS cache and re-register records:
   ```cmd
   ipconfig /flushdns
   ipconfig /registerdns
   ```
4. Verify required AD ports (53, 88, 389, 445) via PowerShell:
   ```powershell
   Test-NetConnection -ComputerName dc01.corp.local -Port 389
   ```

## 2. Group Policy (GPO) Not Applying

**Cause:** SYSVOL replication issues, policy cache problems, or incorrect Security Filtering / WMI scope.

**Fix:**
1. Force policy update on the client:
   ```cmd
   gpupdate /force
   ```
2. Check applied policies and see which GPO failed:
   ```cmd
   gpresult /r
   ```
   Or generate a full HTML report:
   ```cmd
   gpresult /h C:\gpo_report.html
   ```
3. Verify access to `\\corp.local\SYSVOL` from the client machine. If unreachable, check the Netlogon service and DNS.

## 3. Active Directory Replication or Directory Service Errors

**Cause:** Time drift between Domain Controllers and clients (more than 5 minutes breaks Kerberos) or stuck AD services.

**Fix:**
1. Check time offset and force time sync:
   ```cmd
   w32tm /query /status
   w32tm /resync /force
   ```
2. Run built-in Domain Controller diagnostics:
   ```cmd
   dcdiag /v /c /d /e /s:DC01
   ```
3. Check the status of core AD services (`NTDS`, `DNS`, `Netlogon`, `Kdc`):
   ```powershell
   Get-Service NTDS, DNS, Netlogon, Kdc
   ```

## 4. Access Denied to SMB Shared Folder Despite Permissions

**Cause:** Conflict between Share Permissions and NTFS Security Permissions. Windows always enforces the most restrictive setting between the two.

**Fix:**
1. In folder properties (Sharing -> Advanced Sharing -> Permissions), grant `Full Control` or `Change` to `Authenticated Users` or the target security group.
2. Configure granular access rules strictly on the Security (NTFS) tab using security groups (e.g. `IT-Admins`), not individual user accounts.
3. Verify final permissions via Security -> Advanced -> Effective Access.

## 5. High Memory or 100% Disk Usage on Windows Server

**Cause:** Windows Update background tasks (`TrustedInstaller` / `TiWorker`), search indexing, or a memory leak inside a specific service (`svchost`).

**Fix:**
1. Open Resource Monitor (`resmon`), go to the Disk or Memory tab, and sort processes by `Total (B/sec)` or `Commit (KB)`.
2. Identify the exact service running inside `svchost.exe` by PID:
   ```cmd
   tasklist /svc /fi "imagename eq svchost.exe"
   ```
3. Check Event Viewer (`eventvwr.msc` -> Windows Logs -> System) for disk errors (Event ID 7, 51, 153) or service crashes (Event ID 7031, 7034).
