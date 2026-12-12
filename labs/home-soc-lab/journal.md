# Lab Journal

How the lab itself was built is in [LAB_SETUP.md](README.md). This journal covers the AI project that sits on top of it.

## 2026-12-12 (11:20-12:40): Full stack live, a real architecture fix, and the Week 1 nmap recon sweep

### What I did
1. Brought the whole stack up together for the first time — Wazuh, Grafana, Suricata and Adwoa all running at once — then started both feed-watcher scripts so live Wazuh and Suricata alerts reach Adwoa through her signed `/feed` endpoint.
2. Caught a real architecture bug before it mattered: the Suricata feed-watcher was reading a Suricata install on the real Windows laptop's own network, not the lab's VirtualBox host-only network where Kali-to-Ubuntu traffic actually happens. VirtualBox's host-only/NAT networking is entirely virtual and never touches the physical adapter, so that watcher would never have seen a single lab scan. Fixed it by adding an `--ssh` mode to `feed_watcher.py` that pulls the VM's own `/var/log/suricata/eve.json` over the same SSH key the Wazuh watcher already uses, and added a dedicated `start_watchers_lab.bat` launcher (kept the original script untouched for non-lab, real-network use).
3. Ran the full Week 1 nmap recon sweep against the Ubuntu server from Kali — `-sT`, `-sS`, `-sU`, `-sV`, `-O`, `-A` — with Wazuh, Suricata, Adwoa, Grafana and Wireshark (on Kali's own `eth1` host-only interface) all watching live. Full results table in [README.md](README.md) section 10.
4. Compared the SYN scan's packet capture against the TCP connect scan's behaviour in Wireshark, filtered to port 22: SYN → SYN,ACK → RST, confirming nmap never sends the final ACK on a `-sS` scan.

### Findings
- Two genuine, reportable findings came out of routine recon: an **information disclosure** (the server's hostname leaks via an HTTP header and the TLS certificate's `commonName`), and a **certificate/hostname mismatch** (the TLS cert's Subject Alternative Name only covers `127.0.0.1`, not the real address the service is reached at).
- **Suricata and Wazuh told two different stories about the same UDP scan.** Suricata (network-level) kept flagging the alert batches "review" because it watches the wire directly and the traffic pattern looked anomalous; Wazuh (host-level) mostly stayed "normal" since a UDP scan barely touches anything host-level — no logins, no new processes. Neither layer alone would have given the full picture.
- The UDP scan took **~18.7 minutes** against **2.7 seconds** for the SYN scan — not a performance problem, but Linux's own ICMP "destination unreachable" rate-limiting throttling how fast nmap can confirm closed ports.
- Adwoa handled a long, sustained scan window well (the UDP scan alone ran for ~19 minutes with alert batches arriving continuously), not just the short bursts she'd been tested on before.

### Lessons learned
- Any tool meant to watch lab traffic has to run inside the VM, or pull from it over SSH — never on the physical host's own network interface, even when that feels like the obvious place to point it.
- UDP scanning's `open|filtered` ambiguity is a real property of the protocol (no handshake to confirm state), not a tooling gap.
- An OS-fingerprint scan coming back "no exact match" is still a useful result, not a failed one — it tells you the target's TCP/IP stack doesn't match a known signature, which is itself worth recording.

### Troubleshooting log
| Problem | Cause | Fix |
|---|---|---|
| Suricata watcher was feeding Adwoa alerts from the real Windows home network | `feed_watcher.py` defaulted to a local Windows Suricata install, not the lab's VirtualBox network | Added an `--ssh` mode that pulls `/var/log/suricata/eve.json` from the lab VM itself, plus a separate `start_watchers_lab.bat` launcher |
| `sudo wireshark &` suspended immediately (`suspended (tty input)`) | Backgrounding a command that still needs the terminal to prompt for the sudo password | Ran `sudo wireshark` in the foreground instead, without `&` |
| Wireshark captured on `eth0` (NAT) at first, saw no lab traffic | Wrong interface selected | Selected `eth1`, the host-only adapter, instead |
| Opened Windows's own Wireshark by mistake for a UDP-scan capture | Confused the Windows host's Wireshark with the one that needs to run inside the Kali VM | Closed it and reopened Wireshark inside the Kali VM on `eth1` |
| `Win+Shift+S` did nothing while the Kali VM window had focus | VirtualBox captures keyboard input for the guest OS when its window is focused | Used VirtualBox's own **View → Take Screenshot** instead |

### Next steps
- [ ] Pull real alert JSON from this session's scans (Wazuh `alerts.json` and Suricata `eve.json`) and draft candidate training examples for Adwoa, for sign-off before adding to `train.jsonl`
- [ ] Retrain Adwoa from scratch on the full combined dataset once new examples are approved
- [ ] Try a phishing-email or account-takeover investigation scenario in the lab, to round out the portfolio beyond recon/scanning
- [ ] Add a network diagram; Splunk section still undocumented

## 2026-12-12 (01:30-03:05): Added Grafana dashboards, and a VirtualBox keyboard bug worked around with VS Code Remote-SSH

### What I did
1. Hit an intermittent problem first: the Ubuntu VM's console would stop responding to the keyboard. Ruled out a full VM hang (mouse still worked) and decided not to switch hypervisors — instead connected VS Code to the VM over SSH (already installed) and did everything from there, which sidesteps the GUI console entirely.
2. Installed Grafana 13.4.0 on `ubuntu-soc-server` from the official apt repo, enabled and started the `grafana-server` service.
3. Hit a dead end opening the dashboard from the browser (`ERR_CONNECTION_REFUSED`). Checked Grafana was actually listening (`ss -tlnp`) and that the firewall was not blocking it (`ufw status`: inactive) — both fine. A plain `ping` from the real Windows host (not from inside the VM over SSH, which only pings itself) confirmed the network path was fine, so the refused connection was likely a timing or browser-cache fluke; it worked on retry.
4. Added the Wazuh indexer (OpenSearch) as a Grafana data source (type "Elasticsearch", since OpenSearch is Elasticsearch-compatible), with Basic auth and TLS verification skipped for the self-signed certificate. Hit an "invalid index pattern" warning caused by combining a wildcard index name with a fixed "Daily" pattern — fixed by setting Pattern to "No pattern" and keeping the wildcard index name.
5. Confirmed real Wazuh alert data flows into Grafana (a genuine spike of alert activity showed up in Explore).
6. Built a "Home SOC Lab" dashboard with five panels: Alerts Over Time, Top Alert Rules, Alerts by Severity, Alerts by Agents, and Recent Alerts (see [README.md](README.md) section 6 for details).

### Findings
- `ubuntu-soc-server` is generating far more alerts than the other agents (228 vs 171 for `windows-laptop` and 2 for `kali-soc-agent` in a 6-hour window) — mostly routine package-management and service-state noise (Dpkg half-configured, service startup changes), not anything suspicious.
- Nearly everything sits at severity level 3 (193 out of roughly 228 alerts), with one `windows-laptop` entry at level 5. No level 12+ activity, consistent with what the Wazuh baseline already showed.
- A bar chart cannot plot a numeric field like `rule.level` directly ("Bar charts require a string or time field") — a bar gauge handles it fine instead.

### Lessons learned
- When a VM's GUI stops responding to input, it is worth checking whether the problem is input capture (clicks still land, keyboard doesn't) before assuming the VM itself is broken — SSH access sidesteps the whole class of problem.
- A connection-refused error right after starting a new service is not always a real networking problem; confirming the service is actually listening, then confirming the network path independently, narrows it down fast.
- OpenSearch (Wazuh's backend) works with Grafana's Elasticsearch data source but is not reported as a recognized Elasticsearch version, so Grafana shows a permanent but harmless version warning.

### Troubleshooting log
| Problem | Cause | Fix |
|---|---|---|
| Ubuntu VM keyboard stopped responding in the VirtualBox console | VirtualBox input-focus capture issue (mouse still worked) | Connected with VS Code Remote-SSH instead of using the GUI console |
| Browser showed `ERR_CONNECTION_REFUSED` for the Grafana URL | Grafana was listening fine; likely tried before fully started, or a stale browser cache | Confirmed with `ss -tlnp` and `ufw status`, confirmed network path with `ping` from the real Windows host, then retried the page |
| Grafana data source showed "Invalid index pattern wazuh-alerts-*" | Combined a wildcard index name with a fixed "Daily" pattern | Set Pattern to "No pattern", kept the wildcard index name |
| Bar chart panel failed with "Bar charts require a string or time field" | `rule.level` is numeric, not text or time | Used Bar gauge instead |

### Next steps
- [ ] Add a network diagram and fill in the still-undocumented Splunk and Suricata sections
- [ ] Start the Week 1 network scanning and recon lab, watching Wazuh/Suricata/Grafana live
- [ ] Revisit the minor sshd-auth-success category regression from the last fine-tune (rule 5715, labeled `session` instead of `auth_success`) if it recurs

## 2026-11-29 (22:10): Real service/OS scan (nmap -sV -A): the AI's weakest real result so far, and why

Ran a deeper nmap scan (`-sV -A`) from Kali against my own Ubuntu server. It found OpenSSH on 22 and the Wazuh dashboard on 443 (identified from an `osd-name` response header), then did OS fingerprinting and a traceroute. Key finding: this kind of scan first runs a full ~1000-port scan before probing the ports it found open, so most of the capture still looks like a plain port scan. The AI's result on 24 real groups: verdict 88%, category 79%, review flag 88% — its weakest real-lab result so far, reported honestly. It missed the scan as "normal traffic" 3 times, and called it "SSH brute force" twice, because nmap's OS-detection repeatedly reconnects to the one open SSH port, which looks like password guessing. Suricata made the same mistake on its own (27 "SSH Scan OUTBOUND" alerts), so this is a genuine shared blind spot between rule-based and AI detection, not just a weakness in my model. Full write-up: [LAB_SERVICE_SCAN.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/LAB_SERVICE_SCAN.md).

## 2026-11-29 (21:45): Real SSH brute force caught by all three tools; AI classified it right (1 example)

I ran a password-guessing attack with hydra from my own Kali VM against a throwaway test account on my own Ubuntu server, then removed the account. All three defences caught it: the server's auth.log and Wazuh logged every failed attempt and the final success; Suricata fired "ET SCAN Potential SSH Scan OUTBOUND" 9 times; Wireshark showed 2 back-to-back encrypted SSH connections carrying the `libssh` client banner (hydra's library, not a human's OpenSSH client). The capture had only 2 connections, not 8 guesses, because SSH limits how many passwords may be tried per connection. The AI, which had never seen this capture, classified it correctly: suspicious / brute_force / high / needs human review. Honest limits: it is a single example (a demonstration, not a measured score), and the model's summary text was its generic "short connections" phrase while the real traffic was a few long connections. One lesson stood out: a packet capture alone proves a connection happened and that the client was an automated tool, but not what was tried, since SSH encrypts the passwords; the server logs and the IDS are what reveal the guessing. Full write-up: [LAB_SSH_BRUTEFORCE.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/LAB_SSH_BRUTEFORCE.md).

## 2026-11-29 (19:50): The AI recognised the real lab scan: 20 of 20, with limits

The model (never shown this capture) was tested on 20 groups made from my real SYN scan: valid JSON, verdict, category and review flag all 20/20. Limits: all 20 groups come from one scan, the test has attacks only (no normal traffic, so no false-alarm check), and a SYN scan is the easiest pattern. It shows the model carries over from the public data to my own lab for this attack type, nothing more. Details: [LAB_SYN_SCAN.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/LAB_SYN_SCAN.md). Next: SSH password-guessing and service scans, plus normal lab traffic as a false-alarm test.

## 2026-11-29 (18:20): Real SYN scan captured; Wireshark and Suricata both saw it

Kali scanned my own Ubuntu server with `nmap -sS`. Wireshark on the Windows host saw nothing of it (it does not see VM-to-VM traffic), so I captured inside Ubuntu with tcpdump and opened the file in Wireshark: 1,000 connections to 1,000 different ports, none with data; port 22 answered and Kali hung up (a half-open scan). Suricata raised public-rule alerts (nmap OS detection probe, database, VNC and SSH port probes) and my own rule "LAB Possible SYN port scan" fired at 14:06:02 UTC. A new script turns a real capture into test examples for the AI (20 groups of 50 connections). The AI's result on them is in the 19:50 entry above. Full write-up: [LAB_SYN_SCAN.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/LAB_SYN_SCAN.md).

## 2026-11-29 (17:15): Grouped connections fix most false alarms

**Fix.** The single-flow files could not show context, so I switched to the larger `GeneratedLabelledFlows` files (they have source address and time) and wrote `make_window_dataset.py`: one example = 50 connections in a row from one source address, described by counts (connections, different destinations and ports, share with no data, average length, flags). Addresses are hidden so the model learns behaviour, not the dataset's attacker addresses. My first version grouped by minute and gave too few attack examples (a port scan lasts only a few minutes); grouping by 50 connections fixed that. My earlier choice of the single-flow `MachineLearningCSV` file as the first download was a mistake: I knew it had no addresses or times and should have sent you to this file first.

**Training.** Own lab data 144 + window data 1,298 = 1,442 training examples, 147 validation, 3 epochs. Validation loss 0.0383, 0.0117, 0.0082. Still one model (one adapter).

| Test | Result |
|---|---|
| Grouped public test (492 groups): attacks | **100% correct verdict** for port scan, SSH and FTP brute force, DoS (all four kinds), DDoS |
| Same test: normal traffic (300 groups) | **88%**, up from 70% with single flows |
| Own lab test (24 examples) | verdict **96%**, review flag **96%**, category 88% (v1: 67%, 79%, 83%) |

Reports: [EVALUATION_window.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/EVALUATION_window.md), [EVALUATION_own3.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/EVALUATION_own3.md).

**Still wrong:** 41 answers out of 492 (36 are normal traffic flagged as attacks: 19 as port scan, 11 as botnet, 7 as DoS). The typical case is one source talking to one server on 50 different high ports with real data going both ways (for example passive file transfers). A real scan carries no data, so more examples of this normal pattern should fix it.

**Limits.** Botnet, web attacks, Heartbleed and infiltration are too rare to be in the test split, so there is no honest score for them yet. The test set is still easier than a brand-new network: all of it comes from one lab network and one week. The real test is my own lab attacks (Wireshark session, next).

**Next:** lab attack session with Wireshark (SYN scan, service scan, SSH guessing), feed those real alerts back as examples, then re-test.

## 2026-11-29 (16:10): Why normal traffic is flagged: the flows really look alike

Read the 110 wrong answers from the second public run (89 of them are normal flows). What the model got wrong:
- 49 normal flows called `port_scan`: tiny flows of 2 packets and 0 bytes. A PortScan flow in this dataset looks exactly the same, so one flow on its own cannot tell them apart.
- 23 normal flows called `dos` and 7 `web_attack`: ordinary short HTTP requests on port 80 that resemble the HULK web flood.
- Attack mix-ups are inside the same family (web brute force / XSS / SQL injection called `dos`), and 7 botnet flows called `port_scan`.

**Conclusion:** this is a limit of the input, not of the training. The `MachineLearningCSV` files describe each flow alone, with no addresses or time, so "one source touched 500 ports in 5 seconds" (what makes a real scan obvious, and what my Suricata and Wazuh windows already capture) cannot be seen. More normal examples cannot fix that.

**Options:** (A) use the larger `GeneratedLabelledFlows` files, which include source address and time, and build windowed examples ("this source made N connections to M ports in 10 seconds") so the model sees context; (B) keep the current model as a triage tool that errs towards "review". Plan: A, after the lab attack session.

## 2026-11-29 (15:30): Retrained with more normal traffic: attacks still caught, false alarms not fixed

Retrained (34.0 minutes, train loss 0.0100, validation loss 0.0113) with 600 normal-traffic training examples instead of 80, then re-tested on a bigger public test set (598 flows, 300 of them normal). Reports: [EVALUATION_public2.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/EVALUATION_public2.md), [EVALUATION_own2.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/EVALUATION_own2.md).

| Test | Result |
|---|---|
| Public, attacks | every attack type still gets the right verdict (botnet 96%) |
| Public, normal traffic | **70% correct (210 of 300)**, was 73% on only 26. More normal data did not fix it |
| DDoS category | 4% to 100% after merging DDoS into `dos` |
| Own lab test | verdict 79% to **88%**, review flag 83% to **96%**; harmless package-install bursts 0/3 to 3/3 |

**Conclusion:** the model reliably catches attacks but wrongly flags about 30% of normal flows. Adding examples alone does not solve it. Next step is to read the wrong answers (`evaluate.py` now saves them to `data/finetune/errors*.jsonl`) and find out which normal flows it confuses, then decide: better flow features, a small classifier feeding a score into the prompt (fallback from the plan), or both.

## 2026-11-29 (afternoon): First model trained on public + own data

**Training (mixed, still one model):** `py finetune.py --train train.jsonl public_train.jsonl --val val.jsonl public_val.jsonl`. About 1,000 training examples (own 144 + CIC-IDS2017 flows, 80 per attack type, 80 benign), 3 epochs, 21.9 minutes, GPU memory peak 5.1 GB. Train loss 0.0183, validation loss 0.0167. Reports: [EVALUATION_public.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/EVALUATION_public.md) and [EVALUATION_own.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/EVALUATION_own.md).

| Test set | Verdict | Category | Review flag |
|---|---|---|---|
| Own lab (24, same as v1) v1 | 67% | 83% | 79% |
| Own lab (24) now | **79%** | **96%** | **83%** |
| Public CIC-IDS2017 (324) | **98%** | 80% | 98% |

**What the public result hides.** 92% of that test set is attacks, so 98% flatters it. Every attack type gets the right verdict (100%), but normal traffic is only **73% correct (19 of 26)**: about 1 in 4 normal flows is wrongly flagged. On a real network, where nearly everything is normal, that would bury the analyst in false alarms. The same weakness shows on my own data: `package_burst_benign` (a harmless software update) is still 0 of 3. The model leans toward "review" when unsure, which is the safe direction for a SOC, but too noisy to use.

**Other findings:**
- DDoS category was 4% correct because one flow cannot show whether an attack is one machine or many, so it says "dos". This is a labeling problem; DDoS is now merged into the `dos` category.
- SQL injection category 0%, but only 3 test and 14 training examples, so it means little.
- Several categories 69-88% (slowloris, web attacks): small mix-ups inside the same family.
- Blocks of neighbouring flows are near-copies, so these public numbers are still easier than a brand-new network. The honest test is my own lab attacks (Wireshark session at 4 PM).

**Tooling fixes:** `evaluate.py` took almost 2 hours with no output and I could not tell if it was stuck. Rewrote it with batched answers, the adapter merged in, a live progress counter and `--limit`. The full 324-flow test now takes a few minutes.

**Next:** retrain with many more normal-traffic examples (600 training, 300 test) to bring false alarms down, then re-test both sets; then the lab attack session.

## 2026-11-29 (11:00): CIC-IDS2017 downloaded, converter written

Downloaded `MachineLearningCSV` (8 day-by-day CSV files, about 1 GB, from the official Canadian Institute for Cybersecurity page) to the laptop's Downloads folder. It stays out of the project folder and out of Git. Windows saved it inside a folder named `MachineLearningCSV.md5`; the name is odd but all 8 files are inside, so I skipped the checksum.

**What is in it (my own count over all 8 files):**

| Label | Flows | Label | Flows |
|---|---|---|---|
| BENIGN | 2,273,097 | DoS slowloris | 5,796 |
| DoS Hulk | 231,073 | DoS Slowhttptest | 5,499 |
| PortScan | 158,930 | Bot | 1,966 |
| DDoS | 128,027 | Web Attack Brute Force | 1,507 |
| DoS GoldenEye | 10,293 | Web Attack XSS | 652 |
| FTP-Patator | 7,938 | Infiltration | 36 |
| SSH-Patator | 5,897 | Web Attack Sql Injection | 21 |
| | | Heartbleed | 11 |

Very unbalanced (80% benign, some attacks have only a handful of flows), so the converter samples a fixed number per label instead of using everything.

**New script `make_public_dataset.py`.** Reads the CSVs one row at a time, turns each flow into a plain-text description (destination port, duration, packets and bytes each way, rates, TCP flag counts, window sizes) with the label hidden, and writes the answer in the same JSON format as the rest of the project. Verdict and category come from the dataset label. Output: `data/finetune/public_train.jsonl`, `public_val.jsonl`, `public_test.jsonl` (gitignored). Tested on fake data first; not yet run on the real files.

**Honest limits written into the script:** neighbouring flows in a file are near-copies, so the split is done in blocks of 100 rows rather than row by row, which still scores easier than a new network. This file has no IP addresses or timestamps. The summaries and fix steps per attack type are hand-written by me, not taken from the dataset. The flow description is a different format from my Wazuh and Suricata prompts, so the model is learning several input types; the lab-attack test later will show how well it carries over.

**`finetune.py` and `evaluate.py` updated.** `finetune.py --train a.jsonl b.jsonl` mixes own lab data and public data into the one model. `evaluate.py --test file --tag name` writes a separate report (for example `EVALUATION_public.md`) so public-test and own-lab results are never mixed.

**Credit:** Sharafaldin, Habibi Lashkari, Ghorbani, "Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization", ICISSP 2018.

**Next:** run the converter on the laptop, train on own + public data, evaluate on the public test set and report per attack type (recall and false positives), then the Wireshark-documented lab attacks at 4 PM.

## 2026-11-29 (late morning): Decision to train on public attack data

I can only attack machines I own, and my lab has two of them, so it cannot show what real traffic looks like. New plan, written in [PUBLIC_DATA_PLAN.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/PUBLIC_DATA_PLAN.md): train the one model on public labeled datasets (CIC-IDS2017 first, UNSW-NB15 second), then run attacks myself in the lab and report accuracy on those separately as the honest real-world test. Then a Wireshark-documented practice session of real attacks in the lab: SYN scan, service scan, SSH password guessing. A 95% target is realistic on the public test set; on my own attacks it will start lower, and I will report both numbers.

## 2026-11-29 (midday): First fine-tuned model and first before/after result

**Training (`py finetune.py`)**: Qwen2.5-1.5B-Instruct + LoRA (rank 16, learning rate 0.0002, 3 epochs, 144 training and 20 validation examples). Took 2.7 minutes on the RTX 5050, GPU memory peak 5.1 GB.

| Epoch | Train loss | Validation loss |
|---|---|---|
| 1 | 1.081 | 0.686 |
| 2 | 0.453 | 0.262 |
| 3 | 0.237 | 0.190 |

Both losses fell every epoch and validation tracked training, so there is no sign of memorising yet. Adapter saved to `model/my_ai_lora` (about 74 MB, kept local).

**Evaluation on 24 held-out test examples** ([untuned](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/EVALUATION_BASE.md), [tuned](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/EVALUATION.md)):

| Measure | Untuned Qwen | My fine-tuned model |
|---|---|---|
| Valid JSON | 100% | 100% |
| Verdict correct (normal / review / suspicious) | 29% | **67%** |
| Category correct | 25% | **83%** |
| "Needs human review" flag correct | 46% | **79%** |

**What this shows:** training moved the model from guessing to mostly right on this lab's alert types. Perfect on `real_window` (7 of 7), `new_user_sudo` and `ssh_bruteforce_fail`.

**What it does not show (honest limits)**
- Only 24 test examples, 1 to 3 per group, so each wrong answer moves a number a lot.
- `real_window` labels were produced by simple rules over the same features that appear in the prompt, so a high score there partly means "it learned my rules".
- Synthetic test examples are variations of the same templates as training, so they flatter the model.
- Still wrong: `package_burst_benign` verdict (0 of 3: category right, but verdict and review flag wrong), `agent_stopped` verdict, `sudo_failures` verdict, and the one `real_suricata` test example (verdict).
- Smoke-test loss numbers earlier were only a pipeline check.

**Next:** read the wrong answers one by one (fix labels or add examples), add SSH brute-force data that goes through Wazuh and Suricata, retrain as version 2 and compare against these numbers.

## 2026-11-29 (morning): Updates, first Kali scan and getting Suricata to alert

**1. Updated both VMs.** Took VirtualBox snapshots first (`before-update-29nov`). Wazuh packages were put on hold (`apt-mark hold`) so an upgrade cannot break the version match between manager, indexer, dashboard and filebeat.
- Ubuntu: already fully up to date. Updated the Suricata rules with `suricata-update`, restarted Suricata, status `active (running)`.
- Kali: `apt full-upgrade` downloaded 171 MB. A few files failed with `403 Forbidden` from two mirror servers (a mirror problem, not a Kali problem). Fixed by rerunning `apt update` and `full-upgrade --fix-missing`, then rebooted.

**2. Network check.** Kali has `eth0` 10.0.2.15 (NAT) and `eth1` 192.168.56.101 (host-only, same network as Ubuntu's `enp0s8`). Kali's clock is on UTC-5, so its timestamps differ from the other machines. To fix so timelines line up.

**3. First scan from Kali against my own lab:** `nmap -sS -p 1-1000 192.168.56.10`. Result: port 22 (SSH) and 443 (Wazuh dashboard) open, 998 closed. Suricata logged flow records for it (`src_ip 192.168.56.101`) but **raised no alert**.

**4. Finding: why no alert.**
- `HOME_NET` was `[192.168.0.0/16,10.0.0.0/8,172.16.0.0/12]` and `EXTERNAL_NET` was `!$HOME_NET`. Kali is inside `HOME_NET`, so rules that expect an outside attacker skip it.
- Changed `EXTERNAL_NET` to `"any"` (backup kept as `suricata.yaml.bak`) and restarted. A repeat scan still raised no alert, so the built-in rules do not flag a plain, quick SYN scan.
- **Lesson:** a working sensor and loaded rules (53,530) do not guarantee detection. Detection depends on the network variables and on which rules match the behaviour.

**5. First real Suricata alerts.** `ET INFO Possible Kali Linux hostname in DHCP Request Packet` (twice, at boot of Kali). Informational and benign: it is my own lab machine announcing its name. Label for the dataset: benign/informational. Good example for teaching the model that not every alert is an attack.

**6. Custom rule works (first detected attack).** Wrote a local rule that alerts when one source sends 20 or more SYN packets within 5 seconds (`sid:1000001`) and loaded it from `local.rules` (Suricata then reported 2 rule files and 53,554 rules, 0 failed). Rescanning from Kali with `nmap -sS -p 1-1000 192.168.56.10` produced the alert **"LAB Possible SYN port scan"** with source 192.168.56.101 at 05:21:57 UTC. This is the first labeled attack in the lab: port scan, source Kali, target the Ubuntu server.
- **Lesson:** off-the-shelf rules missed a plain SYN scan. Writing a rule for the behaviour I care about fixed it. This is detection engineering, the same work a SOC does when tuning.
- Rule saved in the portfolio repo: `labs/home-soc-lab/suricata/local.rules`.

**7. Dataset version 2.** Copied the real alert to my laptop (`data/raw/scan_alert.json`, lab IPs only) and rebuilt the dataset (188 examples). The Suricata prompt layout now uses the real `eve.json` fields instead of my earlier guess, the synthetic port-scan examples use it too, and two real Suricata alerts were added: the Kali port scan (suspicious, network_scan) and the Kali DHCP hostname alert (normal, informational).

**8. Service scan from Kali.** `nmap -sV -A 192.168.56.10` (service and OS detection with scripts). Built-in Suricata rules caught this noisier scan, from source 192.168.56.101:
- `ET SCAN Potential SSH Scan OUTBOUND` (05:34:58 UTC): nmap probing the SSH service. "OUTBOUND" is only the rule's wording, because Kali sits inside HOME_NET.
- `SURICATA HTTP invalid content length field in request` (05:35:04 UTC): a malformed web request from nmap's scripts, flagged by Suricata's own decoder.
- **Comparison:** the quiet SYN scan needed my custom rule, the noisy scan was caught by default rules. Both are labeled attacks (reconnaissance) for the dataset. Next: save these two alerts in full and add them as real examples.

**9. GPU confirmed.** `nvidia-smi` reports an **NVIDIA GeForce RTX 5050 Laptop GPU, 8151 MiB, driver 616.56**, with 696 MiB in use by Windows and apps. It is a new Blackwell card, so PyTorch must be a CUDA 12.8+ build (`cu128`). My first guide said `cu124`, which would not have worked; fixed in `docs/FINETUNE.md`, with a real GPU compute test in step 2. 8 GB is still enough for LoRA on a 1.5B model.

**10. Training software installed.** PyTorch 2.11.0+cu128 passes a real compute test on the RTX 5050 (`True`, capability (12, 0)). Installed transformers 5.24.1, peft 0.22.0 and accelerate 1.16.0 (Python 3.14). Transformers 5 renamed the model-loading option `torch_dtype` to `dtype`, so `finetune.py` and `evaluate.py` were updated. Not yet run end to end: the smoke test is next.

**11. Fine-tuning smoke test passed (first run on the laptop).** `py finetune.py --smoke` downloaded Qwen2.5-1.5B-Instruct (about 3 GB), loaded it on the RTX 5050 in bfloat16, attached the LoRA adapter (18,464,768 trainable parameters, 1.18% of 1,562,179,072) and trained 1 step on 8 examples: train loss 1.3752, validation loss 1.2912, GPU memory peak 4.7 GB of 8 GB, about 0.1 minutes. The adapter saved to `model/my_ai_lora`. This only proves the pipeline works; the numbers mean nothing yet. A harmless Hugging Face warning about symlinks on Windows and a deprecation warning for `gradient_checkpointing_enable` appeared.

**Next:** the real run (`py finetune.py`: 3 epochs over the 144 training examples), then `py evaluate.py --base` and `py evaluate.py` to compare the untuned and tuned model on the held-out test examples.

**Open**
- [x] Custom-rule test: alert raised on the Kali scan
- [x] Real alert saved and the dataset uses the real Suricata format
- [ ] Run `nmap -sV -A` and an SSH password-guessing test, then label the alerts
- [ ] Set Kali's time zone to match the others
- [x] GPU checked (RTX 5050, 8 GB)
- [x] CUDA PyTorch installed, smoke test passed
- [x] Real fine-tune and before/after evaluation (v1)
- [x] CIC-IDS2017 downloaded and converter written
- [x] Run the converter, train on own + public data, evaluate (public test and own lab attacks separately)
- [x] Cut false alarms on normal traffic: grouped connections (normal 70% to 88%, attacks 100%)
- [ ] Lab attack session with Wireshark, add real examples, re-test
- [ ] Review wrong answers, add more attack data, retrain as v2
- [ ] Confirm whether the 9 Nov failed logins were my own wrong passwords

## 2026-11-28 (late night, part 2): Fine-tuning scripts written

**Goal:** have everything ready to train the one model as soon as the laptop is free.

**What was built**
- `finetune.py`: LoRA fine-tuning of Qwen2.5-1.5B-Instruct. The loss counts only the assistant's JSON answer, not the question. It evaluates on the validation set each epoch and keeps the best adapter in `model/my_ai_lora/`. It uses bf16 when the GPU supports it, gradient checkpointing and a small batch to stay inside 8 GB. A `--smoke` flag runs a tiny test first.
- `evaluate.py`: runs the model on the held-out test examples and reports valid-JSON rate and how often verdict, category and the human-review flag match the reference. `--base` gives the untuned baseline for a before/after comparison.
- `docs/FINETUNE.md`: step-by-step Windows instructions and a troubleshooting table.

**Checked here:** both scripts compile, and the answer-only masking was tested with a stand-in tokenizer. **Not yet checked:** the real run. This workspace has no GPU and cannot reach Hugging Face, so the first real test happens on the laptop.

**Decision:** `train.py` stays only as a small helper (its baseline score is one line in the model's input). The single model is the fine-tuned one.

**Next:** run `nvidia-smi`, install CUDA PyTorch, run the smoke test, then the real training and evaluation.

## 2026-11-28 (end of day): Checking that Suricata can raise alerts

**Goal:** find out why Suricata had logged zero alerts, before generating attack data.

**What I checked on the Ubuntu server**
- Network adapters: `enp0s3` is NAT (10.0.2.15) and `enp0s8` is host-only (192.168.56.10). Suricata watches `enp0s8`, so SSH over the NAT adapter is not seen by it.
- Rules: `/var/lib/suricata/rules/suricata.rules` is about 46 MB.
- Startup log: "53530 rules successfully loaded, 0 rules failed" (latest load 28 Nov 16:30). One old error from 21 Nov (thread failed to start) came from before it was pointed at the right adapter.

**Conclusion:** Suricata is healthy. Zero alerts means the traffic on the host-only network has been benign, not that detection is broken.

**Test planned for next session (own lab only)**
1. Ubuntu: `sudo tail -f /var/log/suricata/fast.log`
2. Kali: `ip -br a` (confirm a 192.168.56.x address), then `nmap -sS -p 1-1000 192.168.56.10` and `nmap -sV -A 192.168.56.10`
3. Save the resulting alerts as the first labeled attack data (label: port scan) and replace the guessed Suricata format in the dataset with the real one.

**Still open**
- [ ] Kali scan results and screenshots
- [ ] `nvidia-smi` output, then write the LoRA training script
- [ ] Confirm whether the 9 Nov failed logins (7 in 10 minutes) were my own wrong passwords

## 2026-11-28 (late night): Fine-tuning plan and first dataset

### Decision
Fine-tune a small open language model as **the one model**. Chosen base: **Qwen2.5-1.5B-Instruct** (Apache 2.0 license), trained with **LoRA** so it fits my laptop.

### Hardware check
- Laptop: NVIDIA GeForce RTX with **8 GB dedicated GPU memory**, 31 GB RAM, AMD CPU with 8 cores and 16 threads.
- 8 GB is enough for LoRA on a 1.5B model. Training runs locally. I close the VirtualBox VMs first, because they were using 87% of RAM.
- The cloud workspace has no GPU and cannot download models, so it only prepares data and code.

### What I built
- `make_dataset.py` turns my Wazuh alerts into **186 training examples** (143 train, 20 validation, 23 test). Details and weaknesses are in [DATASET.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/DATASET.md).

### Lessons learned
- A small dataset teaches format, not judgment. Real attack data from Kali is the next priority.
- Synthetic examples are useful placeholders, but test results must be judged on real examples first.

### Next steps
- [ ] Write the LoRA training script and run it locally
- [ ] Measure it on the held-out real test examples, and keep a record of wrong answers
- [ ] Generate real labeled attacks from Kali and add them to the dataset
- [ ] Add real Suricata `eve.json` alerts
- [ ] Merge the training into `train.py` so there is still one model and one command

---

## 2026-11-28 (night): One model, one training script

### Decision
Keep **one** model, not two. The tiny chatbot from the first lesson (32 example sentences) did its job: it taught me the *add examples, retrain, test* loop. It is now retired (still in the Git history). The project has one trained model, `model/my_ai.joblib`, and one command to train it: `py train.py`.

### What changed
- `train.py` is the only training entry point. It reads the Wazuh export, labels the alerts, and trains the model.
- `features.py` holds the shared labeling and windowing code. `score.py` runs the saved model on a new export without retraining.
- Removed the old intent chatbot (`chat.py`, `training_data.csv`) and the separate `build_baseline.py`.

### Why
Two models means two things to train, test, document and deploy. One model keeps the project simple and is easier to move to my own server and put behind an API later. As new labeled data arrives (attacks from Kali, Suricata alerts), it gets retrained in the same place.

### Honest limit
Different data types (log alerts, network flows, phishing text) usually need different feature code. The plan is one model and one training command, with the feature code growing inside it. If a data type ever needs its own model, I will document why.

---

## 2026-11-28 (evening): Full Wazuh export, labeling and first baseline

### What I did
1. Exported all alerts from the Wazuh dashboard (Threat Hunting > Events, last 90 days): **1,065 alerts** from 30 Oct to 28 Nov, from two agents (`ubuntu-soc-server` and `kali-soc-agent`).
2. Wrote the training script. It auto-labels every alert into a category (rule-based, so a person can review it), counts alerts per agent per 10-minute window, and trains an **Isolation Forest** so unusual windows stand out.
3. Generated [BASELINE_FINDINGS.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/BASELINE_FINDINGS.md) from the data.

### Findings
- 44% of alerts are **config assessment** (Wazuh SCA, CIS benchmark checks), 24% are **package changes** (dpkg), 16% are login sessions opening and closing. Together that is most of the noise in a quiet lab.
- **52 authentication failures** in total. The most in any 10-minute window was 7, so no brute-force pattern.
- **0 alerts at level 12 or above.** Two level 8 alerts: a new user and a new group on 30 Oct (rules 5901 and 5902).
- The model flagged 4 of 63 windows as unusual: the first configuration scan on `ubuntu-soc-server` (30 Oct), the Suricata installation (21 Nov, 201 package alerts in 10 minutes), a small burst of session alerts (30 Oct, evening), and **7 failed logins in 10 minutes on 9 Nov**. That last one is the closest thing to an attack pattern in the data, but it is most likely my own wrong passwords during lab setup (to confirm). The first three are benign lab activity.

### Lessons learned
- **Unusual is not the same as malicious.** An anomaly model only knows what is normal for this lab. Every flag needs an analyst to check it. This is why the project keeps a human in the loop.
- Auto-labeling by rule ID is a good first pass, but a model trained on those labels only learns the rules. The real value comes from patterns across time, such as many failures in a short window.
- This data has no attacks in it yet, so the next step is to create labeled attacks in the lab.

### Next steps
- [ ] Generate labeled attack data from Kali against my own lab (SSH brute force, port scan) and check which alerts appear
- [ ] Add Suricata `eve.json` alerts to the same pipeline
- [ ] Add features that matter for attacks: failed logins per user per minute, new source IPs, commands run as root
- [ ] Phishing and smishing detector using public datasets

---

## 2026-11-28 (morning): Project start

### What I did
1. **Stage 1: first AI model.** Trained a tiny text classifier on 32 example sentences using scikit-learn
   (TF-IDF + logistic regression). It recognizes greetings, goodbyes, thanks and simple questions.
   Goal: understand the loop of *add examples, retrain, test*.
2. **Set the real goal.** Build a blue team assistant that reads Wazuh, Suricata and Wireshark data,
   detects phishing and smishing, and suggests fixes for a human to review.
3. **Lab check.** Wazuh already runs on an Ubuntu VM in VirtualBox. A Kali VM is available for generating test traffic.
4. **Stage 3a: Wazuh alert reader.** Wrote `read_wazuh.py`. It reads `alerts.json`, extracts key fields
   (rule ID, level, description, groups, MITRE ID and tactic, users, command) and saves a CSV with an empty `label` column.
5. **Connected Windows to the VM.** Set up a NAT port forward (host 2222 to guest 22) and copied
   `alerts.json` to my laptop with `scp`.

### Findings
- Wazuh dashboard (last 90 days): **1,053 alerts**, 52 authentication failures, 83 authentication successes, **0 alerts at level 12 or above**.
- The local log files only reach back to 9 November. The reader found 100 alerts: 63 at level 3, 7 at level 4, 30 at level 5.
- Most alerts are normal lab activity (sudo, sessions opening and closing, Wazuh starting) and failed logins.
- The same alert can be harmless or dangerous depending on context. Example: `sudo systemctl enable --now ssh`
  triggered "Successful sudo to ROOT" (rule 5402, MITRE T1548.003). It was my own admin work, not an attack.
- A model trained only on this data learns what *normal* looks like in this lab. To detect attacks it needs labeled attack data.

### Troubleshooting log
| Problem | Cause | Fix |
|---|---|---|
| VS Code showed a file picker, not a folder picker | Used Open File | Used File > Open Folder |
| `python` could not find installed packages | `pip` and `python` pointed to different Python installs | Used the `py` launcher |
| Commands failed with "not found" | Typos (`trian.py`, missing space, `127.0.01`) | Read the error text, copy commands instead of retyping |
| Could not paste into the Ubuntu console | Text-only server console, shared clipboard does not apply | Connected from Windows with SSH through a NAT port forward |
| `Permission denied` reading `alerts.json` | File belongs to the Wazuh user | `sudo cp` to my home folder, `sudo chown`, then `scp` |
| `soft lockup` and `rcu stall` messages in the VM | VM short on CPU and RAM | Plan: give the VM more RAM and CPU, stop the Kali VM while Wazuh runs |
| Only 100 alerts in local files vs 1,053 on the dashboard | Older alert files were rotated away | Export the history from the dashboard Events tab |

### Lessons learned
- A tiny dataset gives low confidence. More and better examples fix that.
- Wazuh rules already classify alerts. The AI adds value by combining alerts into patterns (for example many failed logins in one minute) and explaining them.
- Keep real logs out of Git. Publish only sanitized samples.

### Next steps
- [ ] Export the full alert history from the dashboard and update the reader for the new columns
- [ ] Auto-label alerts and add features (failed logins per minute per user)
- [ ] Train the first security model and measure its accuracy
- [ ] Generate labeled attack data from Kali against my own lab (port scan, SSH brute force)
- [ ] Add Suricata to the lab
- [ ] Build the phishing and smishing detector using public datasets
