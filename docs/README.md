# Home SOC Lab with Wazuh

## Overview

This project documents the setup of a home Security Operations Center lab using Ubuntu Server, Wazuh, and a Windows endpoint agent. The goal is to practice endpoint monitoring, log collection, alert investigation, and basic incident response workflows in a controlled lab environment.

The Wazuh server runs on real hardware (a spare desktop PC), not a virtual machine, and monitors my Windows PC as an agent.

## Lab Architecture

![Home SOC lab architecture](screenshots/soc_lab_architecture.png)

```text
Windows Endpoint
└── Wazuh Agent
    └── Sends endpoint security events

        ↓

Ubuntu Server
├── Wazuh Manager
├── Wazuh Indexer
└── Wazuh Dashboard
```

| Port | Purpose |
|---|---|
| 22/tcp | SSH, remote management of the server |
| 443/tcp | Wazuh dashboard (HTTPS) |
| 1514/tcp | Agent communication (sending events) |
| 1515/tcp | Agent enrollment |

## What I Did

- Installed Ubuntu Server on a spare desktop PC (Intel Core i5-9600K, 16 GB RAM).
- Enabled SSH and the UFW firewall, and managed the server remotely from Windows PowerShell.
- Installed Wazuh (manager, indexer, and dashboard) with the all-in-one installer.
- Enrolled my Windows PC as a Wazuh agent and opened the ports it needs.
- Ran detection tests and wrote incident reports for each one.

Full steps: [Setup guide](docs/setup.md) · [Wazuh agent setup](docs/wazuh-agent-setup.md)

## Detection Tests

**1. Failed Windows logins (Event ID 4625).** Generated failed logons on the Windows endpoint and found them in Wazuh, confirming the full pipeline from Windows to the dashboard.
[Incident report](incident-reports/01-%20Failed%20Windows%20Login%20Attempts.md)

![Wazuh events for Event ID 4625](screenshots/wazuh_events_redacted.png)

**2. File integrity monitoring.** Watched a test folder in real time and confirmed that Wazuh alerts on files being created, modified, and deleted.
[Incident report](incident-reports/02-file-integrity-monitoring.md)

![Wazuh file integrity monitoring dashboard](screenshots/02-%20file-update_visual.png)

## Problems I Solved

- **Agent didn't appear in the dashboard:** the server's firewall was blocking ports 1514 and 1515. Allowing them fixed it.
- **Agent lost its connection:** the server's IP address changed. Fixed by updating the agent config and reserving the server's IP on the router.
- **SSH "connection refused":** my Windows PC had been handed the server's IP address, so I was connecting to my own computer. Fixed by renewing the PC's IP.

Details and fixes for these and other common issues: [Troubleshooting](docs/troubleshooting.md)

## Skills Practiced

Linux server administration · Host firewall configuration (UFW) · SIEM deployment · Endpoint monitoring · Windows event log analysis · File integrity monitoring · Network troubleshooting · Incident reporting
