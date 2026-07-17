## JML Automation: Bulk User Provisioning with PowerShell
 
## Overview
 
Building on the manually-created OU/department structure in the [Active Directory lab](../Active-Directory/README.md), this project automates the **Joiner** stage of the Joiner-Mover-Leaver lifecycle: bulk-provisioning new hires from a CSV export directly into the correct departmental OU and security group, with unique passwords and a full audit log — instead of creating each account by hand.
 
## Objectives
 
- Import a CSV of new hires (First Name, Last Name, Department, Title) and provision each as an AD user
- Route each user into the correct departmental OU automatically based on their `Department` field
- Add each user to the matching departmental security group
- Generate a unique random password per user instead of one shared password
- Validate department values up front and flag anything unrecognized, rather than silently mis-filing it
- Skip (not error on) users who already exist, so the script is safe to re-run
- Log every action — created, skipped, or failed — to a CSV audit trail with timestamps
## Process
 
### 1. Starting state: departmental OUs and existing users
 
Before automating new hires, the domain already had the departmental OU structure in place from the AD lab build-out (Sales, Finance, Marketing, HR, IT, Management), each with its own security group.
 
![Department OU structure](screenshots/01-department-ou-structure.png)
![Existing Sales Department users](screenshots/02-sales-department-existing.png)
![Existing Finance Department users](screenshots/03-finance-department-existing.png)
![Existing HR Department users](screenshots/04-hr-department-existing.png)
![Existing Marketing Department users](screenshots/05-marketing-department-existing.png)
 
### 2. The new-hire CSV
 
New hires are exported to `NewUsers.csv` in `C:\AutoProvision`, with one row per user: First Name, Last Name, Department, Title.
 
![NewUsers.csv content](screenshots/06-newusers-csv-content.png)
![Import-Csv output confirming parsed data](screenshots/07-import-csv-verified.png)
 
### 3. First attempt: script fails to parse
 
The first version of `Provision.ps1` was pasted into Notepad through a screenshot/clipboard path, which silently converted straight quotes into curly quotes. PowerShell's parser choked on them:
 
```
Unexpected token 'in' in expression or statement.
Missing closing ')' in expression.
```
 
![Parse error from curly-quote corruption](screenshots/08-parse-error-curly-quotes.png)
 
**Fix:** wrote the script directly into the file using a PowerShell here-string instead of pasting through Notepad's GUI, which eliminates the character-encoding path entirely:
 
```powershell
@'
... script contents ...
'@ | Set-Content -Path C:\AutoProvision\Provision.ps1
```
 
![Here-string method used to write the script cleanly](screenshots/09-heredoc-fix.png)
 
### 4. Final script logic
 
The rewritten script adds several safeguards beyond the original bulk-create loop:
 
- **Upfront department validation** — warns on any department not in the known list instead of silently defaulting
- **Per-user random password generation** (`New-RandomPassword` function) instead of one shared password across all accounts
- **Skip-if-exists check** via `Get-ADUser -Filter "SamAccountName -eq..."` so re-running the script is safe
- **try/catch around `New-ADUser`** so a bad row logs an error instead of halting the whole batch
- **`Add-ADGroupMember`** to place the new user in their departmental security group
- **CSV audit log** (`ProvisionLog.csv`) recording timestamp, user, action (Created/Skipped/Error), and detail for every row processed
![Provision.ps1 — validation and password generation](screenshots/10-script-validation-logic.png)
![Provision.ps1 — skip-if-exists and try block](screenshots/11-script-skip-and-try.png)
![Provision.ps1 — catch block and log export](screenshots/12-script-catch-and-log.png)
 
### 5. Running the script
 
![Script run showing duplicate-account handling](screenshots/13-script-run-output.png)
 
### 6. Validating results in Active Directory
 
Confirmed new users landed in the correct security groups:
 
![Get-ADGroupMember confirming Sales Department membership](screenshots/14-adgroupmember-sales.png)
![Get-ADGroupMember confirming Marketing membership](screenshots/15-adgroupmember-marketing.png)
![Get-ADGroupMember -Recursive confirming clean group membership](screenshots/16-adgroupmember-recursive-clean.png)
 
### 7. Audit trail
 
`ProvisionLog.csv` captures every action taken, including per-user generated passwords and which rows were skipped as duplicates on re-run:
 
![ProvisionLog.csv showing Created entries with unique passwords](screenshots/17-provisionlog-created.png)
![ProvisionLog.csv showing Skipped entries for duplicate rows](screenshots/18-provisionlog-skipped.png)
 
## Lessons Learned
 
- **Paste path matters.** A script that looks identical on screen can fail to parse if it was pasted through a GUI app (Notepad) that silently smart-quotes straight characters. Writing scripts via `Set-Content` with a here-string avoids the problem entirely and is now my default for anything copied from documentation or notes.
- **Silent defaults hide bugs.** An earlier version of this script had a `default` branch pointing to a nonexistent OU, which would only surface the first time a department outside Sales/Finance/Marketing showed up in the CSV. Validating input up front — and failing loudly — catches this before it silently misfiles a real user.
- **Idempotency is a feature, not an afterthought.** Building the skip-if-exists check in from the start means this script can be re-run safely against the same CSV without needing to manually dedupe it first, which matters a lot for a process meant to run repeatedly.
