# Incident Report: New Account Added to Domain Admins

**Type:** simulated incident in a home lab (I created the activity to test detection)
**Date:** December 23, 2026
**System:** domain controller `DC01`
**Status:** closed

## Summary
Wazuh detected a new account, `LabTest`, being created and then added to the Domain Admins group less than two minutes later. The account was removed, and Wazuh recorded the deletion.

## Timeline

| Time | Event ID | Wazuh alert | Severity |
|---|---|---|---|
| 17:25:53 | 4720 | New user account created | Low |
| 17:27:24 | 4728 | User added to privileged group Domain Admins | Medium |
| 17:46:07 | 4726 | User account LabTest deleted | Medium |

## Why it matters
Domain Admins have full control of the domain. An unapproved new admin account can give an attacker lasting access.

## Response
Removed the test account:

```powershell
Remove-ADUser -Identity "LabTest"
```

## Evidence
![Account created](../Screenshots/11-user-created.png)
![Added to Domain Admins](../Screenshots/12-added-to-admins.png)
![Account deleted](../Screenshots/14-user-deleted.png)

## In a real environment, I would
- Confirm who made the change and whether there was an approved request.
- Disable the account right away if it was not approved.
- Review what the account and the person who created it did before and after.
- Limit who can change Domain Admins and alert on every change to it.
