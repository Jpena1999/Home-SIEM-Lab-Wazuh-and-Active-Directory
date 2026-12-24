# Home SIEM Lab: Wazuh and Active Directory

A home lab that collects security events from a Windows domain controller and uses Wazuh to investigate failed logons and account changes.

## Lab setup

| System | Role |
|---|---|
| Ubuntu 22.04 VM (Cisco CyberOps Workstation) | Wazuh 5.0 server, indexer and dashboard |
| Windows Server 2019 VM | Active Directory domain controller, Wazuh agent `DC01` |
| Oracle VirtualBox, bridged networking | Hypervisor and network |

Note: Wazuh's quickstart lists Ubuntu 24.04 and 26.04. It installed on 22.04 in this lab, but use a listed version if you're building your own.

![Agent DC01 active in Wazuh](Screenshots/06-agent-active.png)

## Detection tests

### 1. Failed logons (event 4625)

I ran `runas` with several usernames and wrong passwords, then found the failed logons in Wazuh.

![Failed logon events](Screenshots/09-failed-logons.png)

**Why it matters:** many failures across different usernames in a short time can indicate password spraying.

### 2. New account given admin rights (events 4720 and 4728)

I created a test account, `LabTest`, and added it to Domain Admins.

```powershell
New-ADUser -Name "LabTest" -AccountPassword (Read-Host -AsSecureString "Password") -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members "LabTest"
```

![Account created](Screenshots/11-user-created.png)
![Account added to Domain Admins](Screenshots/12-added-to-admins.png)

**Why it matters:** an unexpected new administrator can mean an attacker is keeping access. An analyst would confirm who made the change and whether it was approved.

**Cleanup:** remove the test account with `Remove-ADUser -Identity "LabTest"`.

## Problems I solved

| Problem | Cause | Fix |
|---|---|---|
| Server could not ping Wazuh | Server's network adapter was set to NAT | Switched to Bridged Adapter |
| Ubuntu disk 100% full | 23 GB virtual disk was too small | Enlarged to 60 GB, then used `parted` and `resize2fs` |
| Agent download failed | Domain controller could not resolve public names | Added a DNS forwarder |

## Skills practiced

- SIEM deployment and agent enrollment
- Windows Security event analysis
- Active Directory user and group management
- Network, DNS and Linux disk troubleshooting
