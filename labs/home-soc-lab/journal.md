# Lab Journal

How the lab itself was built is in [README.md](README.md). This journal covers the AI project that sits on top of it.

## 2026-11-28: Project start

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
