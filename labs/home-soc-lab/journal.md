# Lab Journal

How the lab itself was built is in [README.md](README.md). This journal covers the AI project that sits on top of it.

## 2026-11-28 (evening): Full Wazuh export, labeling and first baseline

### What I did
1. Exported all alerts from the Wazuh dashboard (Threat Hunting > Events, last 90 days): **1,065 alerts** from 30 Oct to 28 Nov, from two agents (`ubuntu-soc-server` and `kali-soc-agent`).
2. Wrote `build_baseline.py`. It auto-labels every alert into a category (rule-based, so a person can review it), counts alerts per agent per 10-minute window, and trains an **Isolation Forest** so unusual windows stand out.
3. Generated [BASELINE_FINDINGS.md](https://github.com/nyameay33-stack/blue-team-ai-lab/blob/main/docs/BASELINE_FINDINGS.md) from the data.

### Findings
- 44% of alerts are **config assessment** (Wazuh SCA, CIS benchmark checks), 24% are **package changes** (dpkg), 16% are login sessions opening and closing. Together that is most of the noise in a quiet lab.
- **52 authentication failures** in total. The most in any 10-minute window was 7, so no brute-force pattern.
- **0 alerts at level 12 or above.** Two level 8 alerts: a new user and a new group on 30 Oct (rules 5901 and 5902).
- The model flagged 4 of 63 windows as unusual. All 4 were bursts of benign activity: the first configuration scan on each agent (30 Oct) and a package installation burst (21 Nov). Causes: the initial Wazuh install and agent enrollment (30 Oct), and the **Suricata installation** on the Ubuntu server (21 Nov: 201 package alerts in one 10-minute window).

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
