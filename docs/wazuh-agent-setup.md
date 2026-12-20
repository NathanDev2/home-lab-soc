# Wazuh Agent Setup (Windows)

## Objective

Install the Wazuh agent on a Windows endpoint so it sends its security events to the Wazuh manager on the Ubuntu server.

## Prerequisites

- The Wazuh server is installed and the dashboard is reachable at `https://SERVER_IP` (see [setup.md](setup.md)).
- The server has a fixed IP address. A DHCP reservation on the router works well.
- The Windows endpoint can reach the server on the local network.
- You have administrator rights on the Windows endpoint.

## Step 1: Open the Agent Ports on the Server

The agent connects to the manager on two ports. UFW blocks incoming traffic by default, so both have to be allowed on the Ubuntu server:

| Port | Purpose |
|---|---|
| 1515/tcp | Agent enrollment (registering with the manager) |
| 1514/tcp | Agent communication (sending events) |

```bash
sudo ufw allow 1515/tcp
sudo ufw allow 1514/tcp
sudo ufw status verbose
```

These ports only need to be opened once, on the server. The agent makes outgoing connections, which Windows allows by default, so no firewall changes are needed on the endpoint.

> In my lab I installed the agent first, and it never appeared in the dashboard until these ports were opened. Opening them first avoids that.

## Step 2: Generate the Install Command in the Dashboard

1. Log in to the Wazuh dashboard.
2. Go to the agents management page and choose **Deploy new agent**.
3. Select **Windows** (MSI installer) as the operating system.
4. Enter the server address (the Ubuntu server's IP).
5. Optionally, give the agent a name and assign it to a group.
6. Copy the PowerShell command the dashboard generates.

## Step 3: Install the Agent on Windows

1. Open **PowerShell as Administrator** on the Windows endpoint.
2. Paste and run the command from the dashboard. It downloads the agent installer and runs it with the manager's address.
3. Start the agent service:

```powershell
NET START WazuhSvc
```

## Step 4: Verify the Agent

- In the dashboard, the agent should appear with the status **Active** within a minute or two.
- On the server, list the connected agents:

```bash
sudo /var/ossec/bin/agent_control -l
```

- On Windows, check that the service is running:

```powershell
Get-Service WazuhSvc
```

## Agent Files on Windows

| File | Purpose |
|---|---|
| `C:\Program Files (x86)\ossec-agent\ossec.conf` | Agent configuration, including the manager's IP address |
| `C:\Program Files (x86)\ossec-agent\ossec.log` | Agent log, the first place to look when something is wrong |

Both files need an Administrator PowerShell or editor to open.

## Adding More Agents

For a few machines, repeat Steps 2 and 3 on each one. For many machines, the installer can be run silently with the manager's address passed in, which makes it possible to push the agent out to every computer at once (for example with a Group Policy startup script in an Active Directory domain):

```powershell
msiexec /i wazuh-agent.msi /q WAZUH_MANAGER="SERVER_IP" WAZUH_REGISTRATION_SERVER="SERVER_IP"
```

If something goes wrong, see [troubleshooting.md](troubleshooting.md).
