# Lab Setup: my home SOC

Goal: build a small Security Operations Center at home to see how alerts and monitoring work from start to finish.

> Work in progress: sections marked "Still to document" are being filled in as I write up each tool.

## Architecture
A Windows laptop runs VirtualBox. Inside it:

| Machine | Role | Tools |
|---|---|---|
| ubuntu-soc-server | Monitoring server | Ubuntu Server 24.04, Wazuh 4.14 (manager, indexer, dashboard on one VM) |
| ubuntu-soc-server | Dashboards and visualization | Grafana 13.4.0 |
| Kali Linux | Test and attack machine, used only against my own lab, for recon/scanning labs | Kali 2026.3, nmap, Wireshark |
| Still to document | Log search and dashboards | Splunk |
| ubuntu-soc-server | Network monitoring of my own network | Suricata 7.0.3 |
| Windows laptop | AI alert-triage assistant ("Adwoa") that reads Wazuh and Suricata alerts and returns a verdict | Python, FastAPI, Qwen2.5-3B-Instruct + LoRA fine-tune, CUDA |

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
- Suricata 7.0.3, 53,554 rules loaded, watching the VM's host-only network interface (the same `192.168.56.0/24` network Kali and the Ubuntu server share). Alerts are written to `/var/log/suricata/eve.json`.
- Important lesson (12 Dec 2026): a Suricata install on the real Windows laptop's own network adapter will **never** see Kali-to-Ubuntu lab traffic, because VirtualBox's host-only/NAT networking is entirely virtual and never touches the physical network adapter. The lab's own Suricata, running on the VM itself, is the one that has to feed any alert-triage tooling.

## 5. Kali Linux
- Used for authorized recon and attack-simulation labs against my own Ubuntu server only, never against anyone else's systems.
- Week 1 recon lab (12 Dec 2026): a full nmap scan-type sweep against the Ubuntu server, described in section 10 below.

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
| Full nmap recon sweep (5 scan types) | See section 10 below |
| Splunk tests | Still to document |

## 8. Problems and fixes
See the troubleshooting table in [journal.md](journal.md).

## 9. Adwoa — AI alert-triage assistant
- A LoRA fine-tune on top of Qwen2.5-3B-Instruct, served locally through FastAPI/Uvicorn on my laptop (`http://127.0.0.1:8080`), running on CUDA.
- Receives live alert batches from Wazuh and Suricata through two small "feed watcher" Python scripts, which summarize a time window of alerts (source, agent, window, count, top rules) and POST the summary to Adwoa's signed `/feed` endpoint (HMAC-SHA256). Adwoa returns a verdict: `normal`, `review`, or `suspicious`.
- Training data changes always go through a sign-off step before being added, and the model is retrained from scratch on the full combined dataset, never incrementally fine-tuned on new data alone — see [journal.md](journal.md) for the training history.

## 10. Week 1 recon lab: full nmap scan-type sweep (12 Dec 2026)
Ran a full sweep of nmap scan types from Kali against the Ubuntu server (host-only lab network), with Wazuh, Suricata, Adwoa, Grafana, and Wireshark (on Kali's own host-only interface) all watching live.

| Scan | What it does | Result | Time |
|---|---|---|---|
| `-sT` (TCP connect) | Full three-way handshake per port | 3 open ports: 22 (ssh), 443 (https), 3000 (Grafana, shown as `ppp` since nmap didn't recognize it) | 1.39s |
| `-sS` (SYN / half-open) | SYN → SYN,ACK → RST, never completes the handshake | Same 3 open ports | 2.70s |
| `-sU` (UDP) | One UDP probe per port, waits for an ICMP reply or timeout | 998 closed, 2 `open\|filtered` (ambiguous — UDP gives no handshake to confirm state) | ~18.7 min (minutes, not seconds — Linux's own ICMP "destination unreachable" rate-limiting throttles how fast closed ports can be confirmed) |
| `-sV` (version detection) | Actively probes each open port for service/version | 22: OpenSSH 9.6p1 (Ubuntu); 3000: Grafana http, correctly identified; 443: unrecognized by nmap's signature database, but the raw HTTP response leaked the server's hostname (`ubuntu-soc-server`) via a custom response header | Fast |
| `-O` (OS detection) | Fingerprints TCP/IP stack behavior | No exact match in nmap's OS database; Network Distance 1 hop (correct — same virtual switch) | 17.30s |
| `-A` (aggressive: OS + version + scripts + traceroute, combined) | Everything above plus NSE scripts | Added SSH host-key fingerprints (ECDSA, ED25519) and the port 443 TLS certificate details | 45.38s |

### Findings worth reporting
- **Information disclosure**: an unauthenticated HTTP probe against port 443 reveals the server's real hostname, both via a custom response header and via the TLS certificate's `commonName=wazuh-dashboard`.
- **Certificate/hostname mismatch**: that same certificate's Subject Alternative Name lists only `IP Address: 127.0.0.1`, not the real address the service is actually reached at — a legitimate misconfiguration, common on self-signed lab certs but still worth flagging.
- **Wireshark confirmed the textbook half-open scan behaviour**: filtering the `-sS` capture to port 22 showed exactly SYN → SYN,ACK → RST, with nmap never sending the final ACK — unlike a full TCP connect scan, which completes the handshake before tearing down.
- **Suricata (network-level) and Wazuh (host-level) told two different stories about the same UDP scan**: Suricata kept flagging the alert batches "review" because it watches the wire directly and the traffic pattern looked anomalous, while Wazuh mostly stayed "normal" since a UDP scan barely touches anything host-level (no logins, no new processes). Neither tool alone would have given the full picture — a concrete demonstration of why host-based and network-based monitoring both matter.

### Real alert evidence (redacted)
Raw Suricata alert confirming the `-A` scan's NSE HTTP scripts hitting Grafana, identified purely from the Nmap Scripting Engine's own User-Agent string:
```json
{"timestamp":"2026-12-12T08:09:55+0000","event_type":"alert","src_ip":"<kali-lab-ip>","src_port":43902,"dest_ip":"<server-lab-ip>","dest_port":3000,"proto":"TCP","alert":{"signature_id":2009358,"signature":"ET SCAN Nmap Scripting Engine User-Agent Detected (Nmap Scripting Engine)","category":"Web Application Attack","severity":1},"http":{"hostname":"<server-lab-ip>","http_port":3000,"url":"/nmaplowercheck1797062994","http_user_agent":"Mozilla/5.0 (compatible; Nmap Scripting Engine; https://nmap.org/book/nse.html)","http_method":"GET","status":302}}
```

A genuine false positive from the same lab network: the custom "LAB Possible SYN port scan" rule firing on routine traffic from my own laptop, not an attacker — this is my feed-watcher script's normal 2-minute SSH poll, mistaken for a scan:
```json
{"timestamp":"2026-12-12T01:14:23+0000","event_type":"alert","src_ip":"<my-laptop-ip>","src_port":62629,"dest_ip":"<server-lab-ip>","dest_port":22,"proto":"TCP","alert":{"signature_id":1000001,"signature":"LAB Possible SYN port scan","category":"Attempted Information Leak","severity":2}}
```
Both are now training examples in Adwoa's dataset (see [journal.md](journal.md)), labeled `suspicious` and `normal` respectively — same rule family, opposite verdicts, depending on source and context.

## Screenshots
IP addresses and any passwords are hidden before anything goes in here.

![Grafana dashboard: Alerts Over Time, Top Alert Rules, Alerts by Severity, Alerts by Agents](../../docs/images/grafana_dashboard_overview.jpg)

![Grafana Recent Alerts panel showing timestamp, agent, rule description and severity level](../../docs/images/grafana_recent_alerts.jpg)

![Wireshark capture of the -sS SYN scan filtered to port 22: SYN, then SYN-ACK, then RST — nmap never completes the handshake](../../docs/images/recon_syn_scan_handshake.jpg)

![Nmap -A OS detection result: no exact OS match, service info, and the single-hop traceroute](../../docs/images/recon_os_detection_result.jpg)
