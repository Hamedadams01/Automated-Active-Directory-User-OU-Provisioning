
 # Automated Bulk User Provisioning with PowerShell and Active Directory

A PowerShell-based workflow for provisioning new Active Directory user accounts in bulk from a CSV file — routing each user into the correct department OU, adding them to the correct security group, generating a unique password, skipping duplicates, and logging every action.

## Overview

Previously, users were added to Active Directory by hand across five departments (Finance, Sales, Marketing, HR, IT). This project replaces that manual process with a script that reads a CSV of new hires and provisions them automatically — while checking for existing accounts, routing users to the right OU, and keeping an audit trail.

## Environment

- Windows Server 2019
- Active Directory Domain Services (domain: `Houtech.local`)
- PowerShell (ActiveDirectory module)
- VirtualBox

## Objectives

- Audit existing users per department before making changes
- Build and verify a clean CSV data source
- Route new users into the correct department OU automatically
- Add new users to the correct department security group
- Generate a unique password per account and force a password change at first login
- Skip existing users instead of creating duplicates or erroring out
- Log every action taken for auditability

## Process

### Phase 1: Pre-Provisioning Audit
1. Reviewed existing users in each department OU (Finance, HR, IT, Management, Marketing, Sales) in Active Directory Users and Computers.
2. Identified a duplicate account caused by manual entry ("Mattew Tylor" vs. "Matthew Taylor"), confirming the need for a duplicate check in the script.

### Phase 2: Building and Verifying the Data Source
3. Created a CSV file (`NewUsers.csv`) listing FirstName, LastName, Department, and Title for 33 new hires.
4. Verified the CSV with `Import-Csv | Format-Table -Autosize` to confirm all rows and columns read back correctly before scripting.

### Phase 3: Writing and Debugging the Script
5. Wrote a PowerShell script to import the CSV, loop through each user, and route them to the correct OU using a switch statement.
6. Hit a parsing error after the script collapsed into a single line during a rebuild; diagnosed it from the "Unexpected token" errors pointing to line 1.
7. Rewrote the script with proper line breaks and reran it — all 33 users processed with no errors.

### Phase 4: Verification
8. Ran the script against the full list, triggering expected "already exists" errors for users created manually earlier — confirming the duplicate check worked.
9. Checked Active Directory Users and Computers directly to confirm new users landed in the correct department OUs (Sales, Finance, etc.).

### Phase 5: Reviewing and Improving the Script
10. Reviewed the finished script for gaps and found three: new users weren't added to their department security group, all accounts shared one password, and there was no record of what the script did.
11. Added a config section (CSV path, log path, valid-department list) and a function to generate a random password per user.
12. Added `Add-ADGroupMember` after `New-ADUser` so accounts are placed in the correct security group, not just the OU — wrapped in try/catch to log real errors without halting the script.
13. Cleared the original 33 test accounts to reset to a clean baseline.
14. Reran the updated script — CREATED lines confirmed new users and their group assignments; SKIP lines confirmed existing users were correctly bypassed.
15. Validated group membership with `Get-ADGroupMember -Identity "#Sales_Department" -Recursive`.
16. Reviewed `ProvisionLog.csv` to confirm every user touched by the script was logged with a timestamp and action (Created/Skipped).

## Files

| File | Purpose |
|---|---|
| `NewUsers.csv` | Source data: FirstName, LastName, Department, Title for each new hire |
| `Provision.ps1` | Main script — imports CSV, creates users, assigns OU/group, logs results |
| `ProvisionLog.csv` | Audit log of every user processed and the action taken (Created/Skipped) |

## Key Lessons

- Validate source data (CSV) before wrapping automation around it.
- A script that "runs without errors" isn't the same as a script that does everything it's supposed to — reviewing for silent gaps (e.g., missing group membership) caught issues a clean run didn't surface.
- Logging and per-user random passwords turn a one-off script into something closer to a production-ready tool.

## Possible Next Steps

- Move department-to-OU and department-to-group mappings out of hardcoded switch statements and into a config file
- Add a `-WhatIf` / dry-run mode for safer testing against production-like environments
- Email generated passwords securely to a manager instead of storing them in plaintext during creation
