# Setup

## Environment

| System | Role |
|---|---|
| Ubuntu 22.04 VM | Wazuh 5.0 server, indexer and dashboard |
| Windows Server 2019 VM | Domain controller, Wazuh agent `DC01` |
| Oracle VirtualBox | Hypervisor, both VMs on Bridged Adapter |

## Steps

1. **Network:** set both VMs to Bridged Adapter and confirm they can ping each other.
2. **Prepare Ubuntu:** update the system and make sure `curl` is installed.
3. **Install Wazuh:** download the 5.0.0 installation script and run the all-in-one install.

   ```bash
   sudo bash wazuh-install-5.0.0.sh -a -id
   ```

4. **Log in:** open the Wazuh server's address in a browser and sign in with the generated credentials. Change the default password and never commit it to GitHub.
5. **Deploy the agent:** in the dashboard, choose the Windows agent, name it `DC01`, and run the generated command in PowerShell as Administrator on the domain controller.
6. **Verify:** confirm `DC01` shows as active in the dashboard.

![Agent active](../Screenshots/06-agent-active.png)
