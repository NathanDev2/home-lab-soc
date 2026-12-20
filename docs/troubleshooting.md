# Troubleshooting

Common issues when setting up a Wazuh home lab on Ubuntu Server with Windows agents, how to diagnose them, and how to fix them. Issues marked **(hit in this lab)** are ones I ran into myself.

## Quick Diagnostic Commands

| Where | Command | What it tells you |
|---|---|---|
| Ubuntu server | `ip a` | The server's IP address (use the `inet` address on the main interface, not `127.0.0.1`) |
| Ubuntu server | `sudo ufw status verbose` | Which ports the firewall allows in |
| Ubuntu server | `sudo ss -tlnp` | Which ports services are listening on |
| Ubuntu server | `sudo systemctl status ssh` | Whether SSH is running |
| Ubuntu server | `systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard` | Whether the Wazuh services are running |
| Ubuntu server | `sudo /var/ossec/bin/agent_control -l` | Which agents the manager knows about |
| Windows | `ipconfig` | The PC's own IP address |
| Windows | `Test-NetConnection SERVER_IP -Port 1514` | Whether the PC can reach a port on the server |
| Windows | `Get-Service WazuhSvc` | Whether the Wazuh agent service is running |

---

## 1. Agent Installed but Not Showing in the Dashboard (hit in this lab)

**Symptom:** The agent installed without errors on Windows, but it never appears in the dashboard, or it shows as "never connected."

**Likely cause:** The server's firewall is blocking the agent ports. UFW blocks all incoming traffic unless a port is allowed, so the agent can't enroll (1515) or send events (1514).

**Diagnose:**

```bash
sudo ufw status verbose
```

```powershell
Test-NetConnection SERVER_IP -Port 1515
Test-NetConnection SERVER_IP -Port 1514
```

**Fix:**

```bash
sudo ufw allow 1515/tcp
sudo ufw allow 1514/tcp
```

Then restart the agent on Windows (Administrator PowerShell):

```powershell
Restart-Service WazuhSvc
```

---

## 2. Agent Was Working, Then Disconnected (hit in this lab)

**Symptom:** The agent shows as "disconnected" after the server restarts or after some time.

**Likely cause:** The server got a new IP address from the router, and the agent is still pointing at the old one.

**Diagnose:** Compare the server's current IP (`ip a`) with the address in the agent's config:

```powershell
Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.conf" -Pattern "address"
```

This needs an Administrator PowerShell, or it returns "access denied."

**Fix:**

1. Edit `ossec.conf` and update the `<address>` line to the server's current IP.
2. Restart the agent with `Restart-Service WazuhSvc`.
3. To stop it from happening again, give the server a fixed IP. The simplest way is a DHCP reservation on the router, tied to the server's MAC address. The alternative is a static IP in Ubuntu's Netplan config.

---

## 3. SSH Says "Connection Refused" (hit in this lab)

**Symptom:** `ssh username@SERVER_IP` fails with "connection refused" on port 22.

"Connection refused" means a device answered at that IP but nothing accepted the connection on port 22. If the server were off or unreachable, you would see a timeout or "host unreachable" instead.

**Check, in order:**

1. **Is the server on the network?** Check that the Ethernet cable is plugged in and that `ip a` on the server shows an address.
2. **Is SSH running?** `sudo systemctl status ssh` should show "active (running)."
3. **Is SSH listening on port 22?** `sudo ss -tlnp` should show `:22` in the local address column.
4. **Does the firewall allow it?** `sudo ufw status` should list OpenSSH or 22.
5. **Is the IP really the server's?** If all of the above look fine, another device may be using the same IP address. In my lab, my Windows PC had been given the server's reserved IP, so I was pinging and connecting to my own computer. Run `ipconfig` on Windows and compare.

**Fix for an IP conflict:** Give the other device a new address (Administrator PowerShell on Windows):

```powershell
ipconfig /release
ipconfig /renew
```

A DHCP reservation does not force a device off an address it already holds, so after creating a reservation, check that no other device is still using that IP. Match devices by MAC address in the router's device list (`ip a` shows the server's MAC on the `link/ether` line).

---

## 4. Dashboard Won't Load

**Symptom:** `https://SERVER_IP` times out or doesn't load.

**Check:**

1. Port 443 is allowed: `sudo ufw allow 443/tcp`.
2. The Wazuh services are running: `systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard`. If one isn't, restart it with `sudo systemctl restart <service>`.
3. You're using `https://`, not `http://`.

**Note:** A browser certificate warning is normal. The dashboard uses a self-signed certificate by default, so it's safe to continue in a home lab.

---

## 5. Forgot the Dashboard Password

The installer saves the generated credentials in its install files. To print them:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

Never upload this file or screenshots of it to GitHub.

---

## 6. File Rename Shows as Delete and Create

**Symptom:** In file integrity monitoring, renaming a file shows up as a deletion followed by a new file, not as a rename.

**Cause:** This is how Wazuh's default FIM reports renames, not a misconfiguration.

**Improvement:** Adding Sysmon to the Windows endpoint gives much more detailed file and process activity, which makes events like renames easier to follow.

---

## General Tips

- Check the agent log first when an agent misbehaves: `C:\Program Files (x86)\ossec-agent\ossec.log`.
- Work from the bottom up: cable, IP address, service running, port listening, firewall, then the application itself.
- Keep notes of every fix. They make the next problem faster to solve.
