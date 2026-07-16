# Automated Active Directory User OU Provisioning

## Overview

In this project I set up user accounts in Active Directory automatically instead of creating them one at a time.
Before this, users were added by hand into Finance, Sales, Marketing, HR, and IT. I checked the existing
users first, then built a CSV file with the new usernames and details, then wrote a PowerShell script to read
the CSV and create every account, put it in the right department folder, and skip anyone who already exists.
I ran into a few real problems along the way, including a script that broke because it got saved as one long
line instead of separate lines. I fixed that and confirmed the script worked by checking Active Directory
afterward.

## Objectives

- Check the existing users in each department before making any changes.
- Create a CSV file with the new usernames, last names, departments, and titles.
- Verify the CSV file saved correctly and reads back the right information.
- Write a PowerShell script that reads the CSV and creates each user automatically.
- Route each new user into the correct department folder (OU) based on their department.
- Set a default password and force a password change at first login.
- Make the script skip any user that already exists instead of creating a duplicate or erroring out.
- Fix any errors in the script instead of giving up on it.
- Confirm every user was created correctly by checking Active Directory Users and Computers
