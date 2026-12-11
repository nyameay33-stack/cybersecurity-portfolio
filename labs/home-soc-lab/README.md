# Lab Setup: my home SOC

Goal: build a small Security Operations Center at home to see how alerts and monitoring work from start to finish.

> Work in progress: sections marked "Still to document" are being filled in as I write up each tool.

## Architecture
A Windows laptop runs VirtualBox. Inside it:

| Machine | Role | Tools |
|---|---|---|
| ubuntu-soc-server | Monitoring server | Ubuntu Server 24.04, Wazuh 4.14 (manager, indexer, dashboard on one VM) |
| ubuntu-soc-server | Dashboards and visualization | Grafana 13.4.0 |
| Kali Linux | Test and attack machine, used only against my own lab | Kali 2026.3 |
| Still to document | Log search and dashboards | Splunk |
| Still to document | Network monitoring of my own network | Suricata |

Still to document: add a network diagram (draw.io) showing how the machines connect.

## 1. VirtualBox and virtual machines
- Created two VMs: `ubuntu-soc-server` and a Kali Linux VM.
- Took snapshots as restore points. Example: `Ubuntu-SOC-Before-Wazuh-Installation`, taken before installing Wazuh, so I can roll back if something breaks.
- Networking: the VM has internet through NAT. I added a port forward (host 2222 to guest 22) so I can use SSH and SCP from Windows.
- The Wazuh dashboard opens from my laptop at `https://192.168.56.10` (looks like a VirtualBox host-only network). Adapter setup details still to document.

## 2. Wazuh (SIEM and host monitoring)
- Installed on `ubuntu-soc-server`. All components run on the same VM.
- Alerts are stored in `/var/ossec/logs/alerts/alerts.json` and viewed in the dashboard under **Threat Hunting**.
- Still to document: how I installed it (commands or guide used) and what I enrolled as agents.
- What I see: authentication failures and successes, sudo usage, SSH logins, MITRE ATT&CK mapping.

## 3. Splunk
- Still to document: where it is installed, how data gets into it, and what I search for.

## 4. Suricata (network monitoring)
- Monitors my own network.
- Installed on `ubuntu-soc-server` on 21 Nov 2026. Wazuh recorded the installation as a burst of 201 package alerts in 10 minutes.
- Still to document: where it is installed, which network interface it watches, rule set used, and where its alerts go (`eve.json`).

## 5. Kali Linux
- Still to document: what I use it for (for example scans or login tests against my own lab only).

## 6. Grafana (dashboards)
- Installed on `ubuntu-soc-server` on 12 Dec 2026, via the official apt repo: Grafana 13.4.0, running as a systemd service (`grafana-server`), enabled on boot.
- Added the Wazuh indexer (OpenSearch) as a data source, using Grafana's "Elasticsearch" data source type (OpenSearch is Elasticsearch-compatible). Connected over `https://localhost:9200` with Basic authentication and "Skip TLS certificate validation" (self-signed cert). Index name `wazuh-alerts-*`, with no fixed daily index pattern.
- Grafana shows a harmless warning when querying ("Support for Elasticsearch versions after their end-of-life was removed..."). This is because the plugin checks the reported version string and does not recognize Wazuh's OpenSearch backend as a known Elasticsearch release — the data itself is correct.
- Built a "Home SOC Lab" dashboard with five panels:
  - **Alerts Over Time** — alert count over time
  - **Top Alert Rules** — the most frequent rule descriptions, as a table
  - **Alerts by Severity** — alert counts grouped by `rule.level`
  - **Alerts by Agents** — alert counts grouped by `agent.name`, showing which machine is generating the most alerts
  - **Recent Alerts** — a raw table of the latest individual alerts (timestamp, agent, rule description, level)
- Opens from my laptop at the VM's host-only address on port 3000 (same VirtualBox host-only network as the Wazuh dashboard).

## 7. Tests and what the tools showed
| What I did | Which alert appeared |
|---|---|
| Ran `sudo` on the Ubuntu server | Rule 5402, Successful sudo to ROOT (MITRE T1548.003) |
| Typed a wrong password | Rules 5503 and 2501, failed login |
| Logged in over SSH | Rule 5715, sshd authentication success |
| Suricata and Splunk tests | Still to document |

## 8. Problems and fixes
See the troubleshooting table in [journal.md](journal.md).

## Screenshots
IP addresses and any passwords are hidden before anything goes in here.

![Grafana dashboard: Alerts Over Time, Top Alert Rules, Alerts by Severity, Alerts by Agents](../../docs/images/grafana_dashboard_overview.jpg)

![Grafana Recent Alerts panel showing timestamp, agent, rule description and severity level](../../docs/images/grafana_recent_alerts.jpg)
