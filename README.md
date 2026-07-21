
# Automated Bulk User Provisioning with PowerShell and Active Directory

**Houtech IT Case Study**
*CSV-driven account provisioning, OU routing, and security group automation*
Prepared by Hamed Adams

> **Note for GitHub setup:** Create an `images/` folder in the same directory as this README, and add your 14 screenshots there using the filenames referenced below (e.g. `images/01-ou-structure.png`). Once the files are named to match, GitHub will render them automatically wherever you see an `![...]` line.

---

## Overview

This project replaced manual Active Directory account creation with an automated PowerShell provisioning workflow. New-hire records are maintained in a CSV file and consumed by a script that creates each account, places it in the correct department Organizational Unit, adds it to the corresponding security group, and writes every action to an audit log.

Development surfaced two defects — a parsing error caused by a missing statement break, and an unhandled exception on duplicate accounts — both diagnosed and resolved. A functional gap in the original design, missing department security group membership, was also identified and closed prior to final verification.

---

## Objectives

- Audit existing Active Directory users and OU structure to establish a duplicate-free baseline.
- Build and validate a CSV data source containing new-hire name, department, and title fields.
- Author a PowerShell script to import the CSV and provision each account programmatically.
- Route each account to the correct department OU based on the Department field.
- Implement duplicate detection to skip existing accounts without raising errors.
- Diagnose and resolve script defects, including a parsing error and an unhandled exception.
- Add each account as a verified member of its department security group.
- Generate a unique password per account instead of a shared credential.
- Log every provisioning action with a timestamp for audit purposes.
- Confirm results directly in Active Directory Users and Computers.

---

## Business Impact

- Reduced manual provisioning time by replacing one-at-a-time account creation with a single scripted run.
- Eliminated repetitive, error-prone manual data entry across three departments.
- Standardized OU placement and security group assignment, independent of administrator memory.
- Improved account security by issuing a unique password per user instead of one shared credential.
- Reduced provisioning errors through automated duplicate detection and department validation.
- Established an auditable, timestamped record of every provisioning action for troubleshooting and review.

---

## Key Metrics

| Metric | Value |
|---|---|
| User accounts provisioned | 30 |
| Departments routed | 3 (Sales, Finance, Marketing) of 6 OUs in domain |
| Security groups populated | 3 |
| Script execution time | ~4 seconds for 30 accounts |
| Duplicate-account errors on re-run | 0 (verified idempotent — all logged as Skipped) |
| Defects diagnosed and resolved | 2 (parsing error, unhandled duplicate exception) |
| Functional gaps closed | 1 (missing security group membership) |

---

## Architecture Overview

The provisioning workflow follows a linear pipeline: new-hire data is authored once as a CSV, consumed by a PowerShell script that creates each Active Directory account, routes it to the correct department OU, adds it to the matching security group, and records the outcome in a persistent audit log.

```
NewUsers.csv
  (New-hire records: name, department, title)
        │
        ▼
PowerShell Script
  (Import-Csv → loop → validate department)
        │
        ▼
New-ADUser
  (Create account, unique random password)
        │
        ▼
Department OU
  (Route account to Sales / Finance / Marketing)
        │
        ▼
Security Group
  (Add-ADGroupMember — department group)
        │
        ▼
ProvisionLog.csv
  (Timestamp, user, action, detail)
```

---

## Part 1 — Baseline Audit

Prior to provisioning, existing Active Directory users and the OU structure were audited to establish a duplicate-free baseline and confirm the target hierarchy.

**Department OU structure:** six existing OUs — Finance, Human Resources, Information Technology, Management, Marketing, and Sales — confirmed as the routing targets for the provisioning script.

![Active Directory OU structure showing six department OUs](images/01-ou-structure.png)

**Sales Department OU (pre-provisioning):** contained the `#Sales_Department` security group and existing pilot accounts, establishing the pre-automation baseline for this department.

![Sales Department OU before provisioning](images/02-sales-ou-baseline.png)

**Marketing Department OU (pre-provisioning):** contained the `#Marketing` security group and existing pilot accounts, establishing the pre-automation baseline for this department.

![Marketing Department OU before provisioning](images/03-marketing-ou-baseline.png)

---

## Part 2 — Workspace and CSV Preparation

A dedicated working directory was created to hold the input CSV, the provisioning script, and the resulting audit log, keeping the project self-contained.

`C:\AutoProvision` created via `New-Item` as the working directory for the project.

![C:\AutoProvision working directory created via New-Item](images/04-working-directory.png)

New-hire records — first name, last name, department, and title — were compiled into a CSV file (`NewUsers.csv`) as the data source for the provisioning script: 30 new-hire records across Sales, Finance, and Marketing. New hires can be added here without modifying script logic.

![NewUsers.csv with 30 new-hire records](images/05-newusers-csv.png)

Data integrity was validated via `Import-Csv C:\AutoProvision\NewUsers.csv | Format-Table -AutoSize` prior to script development, confirming every field parsed into the correct column.

![Import-Csv output validating CSV field parsing](images/06-csv-validation.png)

---

## Part 3 — Script Development and Defect Resolution

An initial version of `Provision.ps1` was authored to import the CSV, iterate over each record, and resolve a target OU using a switch statement on the Department field.

![First draft of Provision.ps1 saved to C:\AutoProvision](images/07-provision-ps1-draft.png)

**Defect #1 — Parsing error**

Initial execution failed with a parsing error rather than provisioning any accounts.

![Parser error: statement collapsed to a single line](images/08-parsing-error.png)

- **Root cause:** the `Import-Csv` assignment and the `foreach` loop were concatenated onto a single line during editing, causing PowerShell to misread the statement boundary.
- **Resolution:** separated the statements onto discrete lines.

---

## Part 4 — Duplicate Handling and Script Redesign

With the parsing defect resolved, execution halted on the first pre-existing account, raising an unhandled exception.

**Defect #2 — Unhandled duplicate exception**

- **Error:** `ADIdentityAlreadyExistsException`, confirmed against `Get-ADUser -Filter *`.
- **Root cause:** the script had no existence check prior to account creation.

![ADIdentityAlreadyExistsException confirmed against Get-ADUser -Filter *](images/09-duplicate-exception.png)

**Redesign**

The script was redesigned around three changes:

1. A `SamAccountName` lookup that skips existing accounts instead of raising an exception.
2. A per-user randomly generated password in place of a shared credential.
3. A try/catch block around account creation and group assignment so errors are logged rather than terminating execution.

The redesign also closed a functional gap in the original version: the script placed accounts in the correct OU but never added them to the corresponding security group. `Add-ADGroupMember` was added following `New-ADUser` to close the group-membership gap. All actions are wrapped in try/catch and appended to a log object for export.

![Redesigned script with duplicate-skip, unique password, and Add-ADGroupMember logic](images/10-redesigned-script.png)

---

## Part 5 — Verification and Audit

The redesigned script was executed against the validated CSV, provisioning each account, assigning department security group membership, and issuing a unique password per user.

**Execution output:** confirmed each account created, its assigned group, and its generated password.

![Execution output showing each account created with assigned group and password](images/11-execution-output.png)

**AD confirmation:** new accounts were confirmed directly in Active Directory Users and Computers — the Marketing Department OU listed the newly provisioned users alongside the pre-existing pilot accounts.

![Marketing Department OU showing newly provisioned users](images/12-ad-confirmation.png)

**Group membership verification:** verified via `Get-ADGroupMember -Identity "#Sales_Department" -Recursive`; every returned object reported `ObjectClass = user`, confirming genuine group membership rather than OU placement alone.

![Get-ADGroupMember -Recursive confirming genuine group membership](images/13-group-membership-verification.png)

**Audit trail:** `ProvisionLog.csv` provided a timestamped audit trail distinguishing "Created" from "Skipped" actions, confirming idempotent behavior on repeat execution against the same CSV.

![ProvisionLog.csv audit trail: Created vs. Skipped](images/14-audit-log.png)

---

## Conclusion

The completed script provisions new-hire accounts from a single CSV input, routing each to its correct department OU and security group with a unique credential, while maintaining a full audit trail of every action taken. Two script defects and one functional gap identified during development were diagnosed and resolved prior to final verification, and the corrected workflow was confirmed to be idempotent and safely re-runnable against the same input.
