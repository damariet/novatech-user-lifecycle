# Automated User Lifecycle Management
### PowerShell automation for Active Directory onboarding, offboarding, and compliance reporting

**NovaTech Solutions — IT Automation Lab Project**  
Built by Damarie Tholley | April 2026

---

## What This Project Does

This project automates the complete employee lifecycle for a simulated 20-person company using PowerShell scripts that integrate directly with Active Directory. It replaces a manual 30-45 minute process with a script-driven workflow that completes in under 3 seconds — with a full compliance audit trail built in.

| Before automation | After automation |
|---|---|
| Open AD Users and Computers manually | Drop CSV in folder, run one command |
| Type every field by hand | Script builds everything automatically |
| Remember which OU and groups | Auto-assigned by department |
| Documentation optional | Every action timestamped and logged |
| ~45 minutes per hire | ~3 seconds per hire |

---

## Scripts

### `Onboard-User.ps1`
Reads a CSV file provided by HR and automatically creates Active Directory accounts for every new hire.

**What it does automatically:**
- Builds username from first initial + last name (`Jordan Williams` → `jwilliams`)
- Places user in correct OU based on department
- Adds user to correct security group based on department
- Checks for duplicates — skips safely if account already exists
- Creates AD account with all attributes (name, title, department, manager, UPN)
- Sets temporary password and forces change at first logon
- Writes timestamped entry to audit log

**Usage:**
```powershell
# Use default CSV path
.\Onboard-User.ps1

# Specify a different CSV
.\Onboard-User.ps1 -CsvPath "C:\NovaTech\Onboarding\march_hires.csv"
```

**Input CSV format:**
```csv
FirstName,LastName,Department,JobTitle,Manager
Jordan,Williams,Engineering,Junior Developer,bjones
Lisa,Park,HR,HR Coordinator,slee
Marcus,Johnson,IT,IT Support Analyst,asmith
```

> Note: Manager field requires SAM account name (e.g. `bjones`) not display name

---

### `Offboard-User.ps1`
Reads a termination CSV and secures the departing employee's account through 5 sequential steps. Order is deliberate — most security-critical action happens first.

**The 5 steps in order:**

| Step | Action | Why this order |
|---|---|---|
| 1 | Disable account | Access cut immediately — even if rest fails |
| 2 | Remove all groups | No access rights even if re-enabled |
| 3 | Reset password | Old credentials can never be reused |
| 4 | Add description note | In-AD audit record visible to any admin |
| 5 | Move to Disabled_Users OU | Archived not deleted — data preserved |

**Usage:**
```powershell
# Use default CSV path
.\Offboard-User.ps1

# Specify a different CSV
.\Offboard-User.ps1 -CsvPath "C:\NovaTech\Offboarding\march_terminations.csv"
```

**Input CSV format:**
```csv
Username,FullName,Department,TerminationReason
jwilliams,Jordan Williams,Engineering,Voluntary Resignation
lpark,Lisa Park,HR,Contract End
```

---

### `Get-LifecycleReport.ps1`
Reads the shared audit log and generates a color-coded compliance report for any date range.

**Usage:**
```powershell
# Default — last 30 days
.\Get-LifecycleReport.ps1

# Custom date range
.\Get-LifecycleReport.ps1 -DaysBack 7

# Custom log path
.\Get-LifecycleReport.ps1 -LogPath "C:\NovaTech\Logs\lifecycle_audit.csv" -DaysBack 90
```

**Sample output:**
```
=== NovaTech Lifecycle Audit Report ===
Pulling records from the last 30 days...

--- ONBOARDED (5 users) ---
Timestamp           Username  FullName        Department  JobTitle
2026-04-15 18:54:32 jwilliams Jordan Williams Engineering Junior Developer
2026-04-15 18:54:32 lpark     Lisa Park       HR          HR Coordinator
...

--- OFFBOARDED (2 users) ---
Timestamp           Username  FullName        Department
2026-04-15 19:28:52 jwilliams Jordan Williams Engineering
2026-04-15 19:28:53 lpark     Lisa Park       HR

=== SUMMARY ===
Period:      Last 30 days
Onboarded:   5
Offboarded:  2
Errors:      7
Skipped:     8
Total:       22 log entries
```

---

## Project Structure

```
C:\NovaTech\
├── Scripts\
│   ├── Onboard-User.ps1
│   ├── Offboard-User.ps1
│   └── Get-LifecycleReport.ps1
├── Onboarding\
│   └── new_hires.csv
├── Offboarding\
│   └── terminations.csv
└── Logs\
    ├── lifecycle_audit.csv
    └── lifecycle_report.csv
```

---

## Active Directory Structure

This project builds on an existing hybrid identity lab with the following AD structure:

```
homelab.local
├── IT_Staff (OU)
│   ├── Alex Smith
│   ├── IT Admin
│   └── NovaTech-IT (Security Group)
├── Regular_Users (OU)
│   ├── Bob Jones
│   ├── Mike Chen
│   ├── Sara Lee
│   ├── NovaTech-Engineering (Security Group)
│   └── NovaTech-HR (Security Group)
└── Disabled_Users (OU)
    ├── Jordan Williams (offboarded)
    └── Lisa Park (offboarded)
```

Department → OU and group mapping:

| Department | OU | Security Group |
|---|---|---|
| IT | IT_Staff | NovaTech-IT |
| Engineering | Regular_Users | NovaTech-Engineering |
| HR | Regular_Users | NovaTech-HR |

---

## Audit Log

Both scripts write to a shared audit log at `C:\NovaTech\Logs\lifecycle_audit.csv`. Every action is recorded — successes, errors, skips, and retries.

**Sample audit log entries:**

| Timestamp | Action | Username | FullName | Department | Status |
|---|---|---|---|---|---|
| 2026-04-15 18:54:32 | ONBOARD | jwilliams | Jordan Williams | Engineering | Success |
| 2026-04-15 18:54:32 | ONBOARD | lpark | Lisa Park | HR | Success |
| 2026-04-15 19:28:52 | OFFBOARD | jwilliams | Jordan Williams | Engineering | Success |
| 2026-04-15 19:28:53 | OFFBOARD | lpark | Lisa Park | HR | Success |

The audit log is append-only — old entries are never overwritten. This gives you a complete history of every account action across every script run.

---

## Key Concepts Demonstrated

**Error handling** — every script uses `try/catch` blocks. One bad row in a CSV never crashes the entire run. Errors are logged and the script continues to the next person.

**Idempotency** — scripts can be run multiple times safely. The onboarding script checks for existing accounts before creating new ones. Reruns produce skipped entries not duplicates or errors.

**Security-first design** — the offboarding script disables accounts in step 1. Even if steps 2-5 fail, access is already cut. This is fail-safe design.

**Audit trail** — every action is logged with a timestamp regardless of success or failure. The log includes the original error message when things go wrong, giving you a complete troubleshooting and compliance record.

**Separation of concerns** — input files, scripts, and logs live in separate folders. HR interacts only with the CSV files. IT manages the scripts. Auditors access only the logs. No overlap.

---

## Prerequisites

- Windows Server 2022 with AD DS installed
- Active Directory module for PowerShell (`Import-Module ActiveDirectory`)
- Domain Controller configured with OUs: `IT_Staff`, `Regular_Users`, `Disabled_Users`
- Security groups: `NovaTech-IT`, `NovaTech-Engineering`, `NovaTech-HR`
- PowerShell 5.1 or later
- Run as Domain Administrator

---

## Part of a Larger Lab

This project is the third in a series of enterprise IT lab projects:

1. **Hybrid Identity** — Active Directory + Microsoft Entra ID + Entra Connect Sync
2. **Zero Trust Access Gateway** — Conditional Access policies, Named Locations, RBAC groups
3. **Automated User Lifecycle** — this project

Each project builds on the infrastructure from the previous one, mirroring how real enterprise environments are layered.

---

## Results

| Metric | Result |
|---|---|
| Users onboarded | 5 across IT, Engineering, and HR |
| Users offboarded | 2 with full 5-step archiving |
| Audit log entries | 22 across all runs |
| Script runtime per user | Under 1 second |
| Manual time replaced | ~45 minutes per hire |
| Errors caught and logged | 7 (all from incorrect manager SAM names — diagnosed and fixed) |

---

*Built as part of a hands-on enterprise IT homelab. All company names and user data are fictional.*
