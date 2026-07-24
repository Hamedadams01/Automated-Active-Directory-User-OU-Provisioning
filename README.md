
## Automated Bulk User Provisioning with PowerShell and Active Directory

*CSV-driven account provisioning, OU routing, and security group automation*

Prepared by Hamed Adams

---

## Overview

This project replaced manual Active Directory account creation with an automated PowerShell provisioning workflow. New-hire records are maintained in a CSV file and consumed by a script that creates each account, places it in the correct department Organizational Unit, adds it to the corresponding security group, and writes every action to an audit log.

Development surfaced two defects — a parsing error caused by a missing statement break, and an unhandled exception on duplicate accounts — both diagnosed and resolved. A functional gap in the original design, missing department security group membership, was also identified and closed prior to final verification.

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

## Business Impact

- Reduced manual provisioning time by replacing one-at-a-time account creation with a single scripted run.
- Eliminated repetitive, error-prone manual data entry across three departments.
- Standardized OU placement and security group assignment, independent of administrator memory.
- Improved account security by issuing a unique password per user instead of one shared credential.
- Reduced provisioning errors through automated duplicate detection and department validation.
- Established an auditable, timestamped record of every provisioning action for troubleshooting and review.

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

## Architecture Overview

The provisioning workflow follows a linear pipeline: new-hire data is authored once as a CSV, consumed by a PowerShell script that creates each Active Directory account, routes it to the correct department OU, adds it to the matching security group, and records the outcome in a persistent audit log.

![Architecture pipeline diagram: NewUsers.csv → PowerShell Script → New-ADUser → Department OU → Security Group → ProvisionLog.csv]()
---

## Part 1 — Baseline Audit

Prior to provisioning, existing Active Directory users and the OU structure were audited to establish a duplicate-free baseline and confirm the target hierarchy.

![Active Directory Users and Computers showing six department OUs: Finance, Human Resources, Information Technology, Management, Marketing, and Sales](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-13%20081920%20(1).png?raw=true)

Department OU structure: six existing OUs — Finance, Human Resources, Information Technology, Management, Marketing, and Sales — confirmed as the routing targets for the provisioning script.

![Sales Department OU showing the #Sales_Department security group and existing pilot accounts](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-13%20081929.png?raw=true)

Sales Department OU prior to provisioning: the #Sales_Department security group and existing pilot accounts, establishing the pre-automation baseline for this department.

![Marketing Department OU showing the #Marketing security group and existing pilot accounts](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-13%20081935.png?raw=true)

Marketing Department OU prior to provisioning: the #Marketing security group and existing pilot accounts, establishing the pre-automation baseline for this department.

---

## Part 2 — Workspace and CSV Preparation

A dedicated working directory was created to hold the input CSV, the provisioning script, and the resulting audit log, keeping the project self-contained.

![PowerShell terminal showing New-Item creating the C:\AutoProvision directory](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-14%20153605.png?raw=true)

C:\AutoProvision created via New-Item as the working directory for the project.

New-hire records — first name, last name, department, and title — were compiled into a CSV file as the data source for the provisioning script.

![NewUsers.csv opened in Notepad showing 30 new-hire records across Sales, Finance, and Marketing](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-14%20154412.png?raw=true)

NewUsers.csv: 30 new-hire records across Sales, Finance, and Marketing. New hires can be added here without modifying script logic.

![PowerShell terminal showing Import-Csv piped to Format-Table confirming correct column parsing](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-14%20160211.png?raw=true)

Data integrity validated via Import-Csv | Format-Table prior to script development, confirming every field parsed into the correct column.

---

## Part 3 — Script Development and Defect Resolution

An initial version of Provision.ps1 was authored to import the CSV, iterate over each record, and resolve a target OU using a switch statement on the Department field.

![Notepad showing the first draft of Provision.ps1 being saved to C:\AutoProvision](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-14%20161016.png?raw=true)

First draft of Provision.ps1, saved to C:\AutoProvision.

Initial execution failed with a parsing error rather than provisioning any accounts.

![PowerShell terminal showing a parser error with the statement collapsed to a single line](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-14%20161212.png?raw=true)

Root cause: the Import-Csv assignment and the foreach loop were concatenated onto a single line during editing, causing PowerShell to misread the statement boundary. Resolved by separating the statements onto discrete lines.

---

## Part 4 — Duplicate Handling and Script Redesign

With the parsing defect resolved, execution halted on the first pre-existing account, raising an unhandled exception.

![PowerShell terminal showing an ADIdentityAlreadyExistsException alongside Get-ADUser -Filter * output](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-14%20162342.png?raw=true)

ADIdentityAlreadyExistsException, confirmed against Get-ADUser -Filter *. Root cause: the script had no existence check prior to account creation.

The script was redesigned around three changes: a SamAccountName lookup that skips existing accounts instead of raising an exception, a per-user randomly generated password in place of a shared credential, and a try/catch block around account creation and group assignment so errors are logged rather than terminating execution. The redesign also closed a functional gap in the original version, which placed accounts in the correct OU but never added them to the corresponding security group.

![PowerShell terminal showing the redesigned script with duplicate-skip logic, random password generation, and try/catch error handling](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-15%20145754.png?raw=true)

Redesigned script: Add-ADGroupMember added following New-ADUser, closing the group-membership gap. All actions are wrapped in try/catch and appended to a log object for export.

---

## Part 5 — Verification and Audit

The redesigned script was executed against the validated CSV, provisioning each account, assigning department security group membership, and issuing a unique password per user.

![PowerShell terminal showing execution output with each created account, its assigned group, and generated password](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-15%20150843.png?raw=true)

Execution output: each account created, its assigned group, and its generated password.

![Active Directory Users and Computers showing the Marketing Department OU with newly provisioned accounts alongside pre-existing pilot accounts](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-14%20161953.png?raw=true)

New accounts confirmed directly in Active Directory Users and Computers: the Marketing Department OU now lists the newly provisioned users alongside the pre-existing pilot accounts.

![PowerShell terminal showing Get-ADGroupMember -Identity "#Sales_Department" -Recursive output confirming ObjectClass = user for all members](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-15%20151950.png?raw=true)

Verified via Get-ADGroupMember -Identity "#Sales_Department" -Recursive: every returned object reports ObjectClass = user, confirming genuine group membership rather than OU placement alone.

![PowerShell terminal showing ProvisionLog.csv with timestamped Created and Skipped actions](https://github.com/Hamedadams01/Automated-Active-Directory-User-OU-Provisioning/blob/main/Screenshot%202026-07-15%20152402.png?raw=true)

ProvisionLog.csv: a timestamped audit trail distinguishing Created from Skipped actions, confirming idempotent behavior on repeat execution against the same CSV.

---

## Conclusion

The completed script provisions new-hire accounts from a single CSV input, routing each to its correct department OU and security group with a unique credential, while maintaining a full audit trail of every action taken. Two script defects and one functional gap identified during development were diagnosed and resolved prior to final verification, and the corrected workflow was confirmed to be idempotent and safely re-runnable against the same input.

