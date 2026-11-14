# Home SOC: Concepts & Security Plan

Oct 24, 2026 · @Rhine Duran

## What a SOC is

A Security Operations Center (SOC) is the team, process and tools that watch a network around the clock, spot threats and respond to them. At home you won't run a 24/7 team, but you can run the same loop on a small scale: collect evidence, alert on what's odd, look into it, fix it, and learn from it. [Hexnode](https://www.hexnode.com/blogs/explained/what-are-the-3-tiers-of-soc/) · [Petronella](https://petronellatech.com/blog/what-is-a-security-operations-center)

**Analogy: the security desk in a big apartment building.** Cameras and door sensors on every floor are the *logs*. The wall of monitors at the front desk, where every feed lands in one place, is the *SIEM*. A guard stationed inside each apartment who can lock the door the second something breaks in is *EDR*. The guards at the desk are the *analysts*, and the binder of "if X happens, do Y" is the *playbook*.

**Analysts work in tiers, like a hospital ER.**

- **Tier 1 (triage nurse):** watches incoming alerts from SIEM and EDR tools, sorts real problems from noise, opens tickets, escalates. This is the L1 role you interviewed for.
- **Tier 2 (attending doctor):** takes escalated cases and investigates in depth, then contains and fixes.
- **Tier 3 (specialist):** hunts for hidden threats, analyzes malware, and tunes detections and playbooks so the whole team gets better.

Source for tiers: [Training Camp](https://trainingcamp.com/glossary/soc-tiers/). On your own network you play all three tiers, which makes a home lab a strong way to practice the L1 job.

![How the home SOC fits together](../visuals/building-security-analogy.gif)

Each pass makes the next one quieter: tuning in step 5 cuts the noise you triage in step 3.

## Core concepts, with analogies

Every idea below maps to a step in the plan further down. Learn them in this order: the first five are mindset, the rest are tools and frameworks a SOC uses daily.

**Mindset**

| Concept | What it means | Analogy |
| --- | --- | --- |
| CIA triad | Security protects Confidentiality (only the right people see it), Integrity (nobody tampers with it) and Availability (it works when you need it). | A diary: locked (C), no torn-out pages (I), on your shelf when you want it (A). |
| Attack surface | Every way in: open ports, installed apps, browser extensions, ComfyUI nodes, MCP servers, accounts. | Every door and window on a house. Fewer openings, fewer break-in points. |
| Defense in depth | Many overlapping layers, so one failure isn't fatal. | A castle: moat, wall, gate, guards, locked keep. |
| Least privilege | Each user, app and agent gets only the access it needs. | A valet key that starts the car but won't open the trunk. |
| Assume breach | Plan as if something will eventually get in, and make sure you'd notice. | Smoke detectors: you install them even though you don't expect a fire. |

**Tools a SOC uses**

| Concept | What it means | Analogy |
| --- | --- | --- |
| Logs / telemetry | Time-stamped records of what happened: logins, programs started, network connections. | Security-camera footage. Without it, there's nothing to review. |
| Sysmon | A free Microsoft tool that makes Windows record much richer logs (process starts, network connections, registry changes). | Upgrading grainy cameras to HD with timestamps. |
| SIEM | Collects logs from every device into one searchable place and fires alerts on rules. Wazuh is a free, open-source one. | The front-desk wall of monitors plus an alarm panel. |
| EDR | Software on each device that watches behavior and can kill or isolate a threat on the spot. Microsoft Defender is a basic example. | A guard inside each apartment who can lock it down. |
| XDR | EDR stretched across endpoints, network, cloud and email, with the signals correlated automatically. | Smart appliances that warn each other: the oven overheats, the whole kitchen reacts. |
| SOAR | Automation that runs playbook steps for you (enrich an alert, block an IP, open a ticket). | A recipe card the kitchen robot follows. |
| IOC | Indicator of compromise: a file hash, IP, domain or registry key known to be bad. | A burglar's fingerprint. |
| Triage | Deciding fast whether an alert is real, how bad, and who handles it. | ER nurse sorting patients by severity. |
| Ticketing | Every alert worked becomes a ticket (Jira, ServiceNow) with notes and outcome. | A doctor's chart: anyone can pick up where you left off. |

Sources: [SentinelOne on EDR/SIEM/SOAR/XDR](https://www.sentinelone.com/cybersecurity-101/xdr/understanding-the-difference-between-edr-siem-soar-and-xdr/) · [Hexnode on EDR vs SIEM](https://www.hexnode.com/blogs/?p=32623)

**Frameworks (the shared language)**

- **NIST CSF 2.0** organizes all security work into six functions: Govern, Identify, Protect, Detect, Respond, Recover. Analogy: the chapters of a home-safety manual, from house rules to cleanup after a storm. Your plan below follows these chapters. [NIST CSF 2.0 overview](https://www.barradvisory.com/resource/everything-you-need-to-know-about-nist-2-0)
- **NIST SP 800-61 Rev. 3** (April 2025) is NIST's incident-response guide. It treats Govern, Identify and Protect as preparation, and Detect, Respond, Recover as the response itself. [NIST CSRC](https://csrc.nist.gov/projects/incident-response)
- **MITRE ATT&CK** is a public catalog of how real attackers operate: 14 tactics (the *why*, like Persistence or Credential Access), each with techniques (the *how*). Enterprise v18 lists 216 techniques and 475 sub-techniques. Analogy: a field guide to burglar methods, organized by goal. Wazuh tags its alerts with these IDs. [Picus guide](https://www.picussecurity.com/resource/blog/mitre-attack-framework-beginners-guide)
- **CIS Benchmarks** are consensus hardening checklists for specific systems like Windows 11. Analogy: a pre-flight checklist.

## Your setup: what to protect and the real risks

Your biggest risk isn't a hacker targeting you by name. It's third-party code you run on durangamingpc (ComfyUI nodes, pip packages, MCP servers) and services that accidentally listen on your network. That's the NIST *Identify* step: know your assets before protecting them.

| Asset | Why it matters | Top risk |
| --- | --- | --- |
| durangamingpc (Windows, GPU) | Runs ComfyUI "Rockernow", local-agent-core, MCP servers, the Claude bridge, your projects and code | Malicious or vulnerable code with your full user rights |
| ComfyUI + custom nodes | Every node is Python that runs with the same privileges as ComfyUI itself ([CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-workload-exposure-cryptomining-20260408/)) | Info-stealer nodes; exposed port used for remote code execution |
| Local agents and MCP servers | Agents can read files and run commands | Prompt injection or tool poisoning; servers bound to 0.0.0.0 (reachable by any device on your Wi-Fi) |
| API keys and tokens (Discord bot, RunPod, Hugging Face, GitHub, Google) | Keys are as good as passwords and often skip MFA | Plain-text .env files read by a stealer |
| Home router | Every packet passes through it | Default settings: UPnP, WPS, remote admin, old firmware |
| MacBook Pro, iPhone | Email, 2FA codes, password resets | Lost device or skipped updates |
| Cloud accounts (Google, Microsoft, Discord, RunPod, Fiverr) | Recovery path for everything else | Password reuse, no MFA |

**Why ComfyUI deserves special attention, with real examples:**

- **June 2024:** the ComfyUI\_LLMVISION node shipped poisoned Python packages that stole browser passwords, cards and history and sent them to a Discord webhook. [Gigazine](https://gigazine.net/gsc_news/en/20240611-comfyui-llmvision-malware)
- **March–April 2026:** attackers scanned for internet-exposed ComfyUI instances every 3–4 hours. They used risky nodes or CVE-2025-67303 in ComfyUI-Manager (fixed in Manager v3.38 with ComfyUI core v0.3.76+) to install crypto miners that used both CPU and GPU. Over 1,000 instances were targeted. [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-workload-exposure-cryptomining-20260408/)
- **2025–2026:** the Comfy Registry itself carried malicious packages (an Akira Stealer delivery), and look-alike GitHub forks of real node repos have had backdoors added. [CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-workload-exposure-cryptomining-20260408/) · [AI Weekly](https://aiweekly.co/node/2573)

**Why MCP servers deserve it too:** researchers found hundreds of local MCP servers bound to all network interfaces, so anyone on the same network could call them; they advise stdio transport for local tools. [Backslash Security](https://www.backslash.security/blog/hundreds-of-mcp-servers-vulnerable-to-abuse) Tool poisoning hides instructions in a tool's description, which the model obeys like a prompt. [WorkOS](https://workos.com/blog/mcp-security-risks)

Open question: is durangamingpc on Windows 11 **Home** or **Pro**? Pro has BitLocker and Group Policy; Home has simpler Device Encryption and no Group Policy. Phase 0 finds out.

## The plan

Four phases, in order: look first (no changes), then lock down, then add eyes, then practice responding. Phase 0 is the "before making any changes" step you asked for, and its output becomes your **baseline**, the picture of normal that every later alert is compared against.

### Phase 0: Baseline audit (read-only, about 1 hour)

Analogy: a doctor takes your vitals before prescribing anything. Run these in PowerShell (as Administrator where noted) and save the output to a `baseline.txt` file. Nothing here changes a setting.

```powershell
# Windows edition and version (Home vs Pro decides BitLocker)
Get-ComputerInfo | Select-Object WindowsProductName, OsDisplayVersion, OsBuildNumber

# Defender health
Get-MpComputerStatus | Select-Object AMServiceEnabled, RealTimeProtectionEnabled, IsTamperProtected, AntivirusSignatureLastUpdated

# Firewall on for every profile?
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction

# Disk encryption (Administrator)
manage-bde -status C:

# What is listening, and on which address? 0.0.0.0 or :: = reachable from your network
Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, @{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Sort-Object LocalPort

# Who has admin rights
Get-LocalGroupMember Administrators

# What starts automatically
Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, Location
Get-ScheduledTask | Where-Object { $_.TaskPath -notlike '\Microsoft\*' } | Select-Object TaskName, TaskPath, State

# Where secrets might sit in plain text (lists file names only)
Get-ChildItem -Path $HOME -Recurse -Include *.env -ErrorAction SilentlyContinue | Select-Object FullName
```

- [ ] Run the commands above and save the output
- [ ] Note any port bound to 0.0.0.0 or :: and which program owns it (ComfyUI, MCP servers, OpenAvatarChat, the Lead Scout bot)
- [ ] List every folder in ComfyUI's `custom_nodes`, with where each came from and whether you still use it
- [ ] Note your ComfyUI-Manager and ComfyUI core versions (need Manager 3.38+ and core 0.3.76+)
- [ ] Write down where each API key lives (RunPod, Hugging Face, Discord bot, GitHub, Google)
- [ ] Log into the router admin page and record: firmware version, UPnP, WPS, remote admin, port forwards, list of connected devices
- [ ] Check whether any backup of durangamingpc exists and when it last ran

#### Phase 0 results (summary)

I ran the baseline audit read-only on Oct 24, 2026: Windows Security settings, Defender exclusions, firewall rules for every profile, every listening port and the program that owns it, file shares, local admin accounts, startup items, ComfyUI custom nodes and versions, and where API keys sit on disk. The findings were ranked High / Medium / Low and fed straight into Phase 1. The detailed results stay private, because a public list of one home network's open ports, shares and accounts would be a map for an attacker.

### Phase 1: Protect (harden, about one weekend)

Analogy: changing the locks and closing windows before installing cameras. Do them in this order; the first item makes everything after it safe to try.

- [ ] **Back up first.** Copy projects, workflows and configs to an external drive plus one cloud copy (the 3-2-1 idea: 3 copies, 2 kinds of storage, 1 off-site). Create a System Restore point.
- [ ] **Patch everything:** Windows Update, GPU driver, ComfyUI core and Manager, Python packages in your agent projects, router firmware.
- [ ] **Accounts:** turn on app-based MFA for Google, Microsoft, Discord, GitHub, RunPod, Hugging Face, Fiverr. Use a password manager. Rotate any key you found in plain text in Phase 0.
- [ ] **Defender:** confirm real-time protection, cloud protection, Tamper Protection and potentially-unwanted-app blocking are on. Turn on Memory Integrity and LSA Protection under Core Isolation; Windows warns if a driver conflicts.
- [ ] **Ransomware protection:** turn on Controlled Folder Access, then allow ComfyUI and your agent apps when Windows blocks them from writing outputs.
- [ ] **Encryption:** turn on BitLocker (Pro) or Device Encryption (Home). Save the recovery key somewhere safe *before* you start.
- [ ] **Firewall:** on for all three profiles; mark your home Wi-Fi as Private and everything else as Public.
- [ ] **ComfyUI:** never launch with `--listen 0.0.0.0` unless you need another device to reach it; keep it on 127.0.0.1. Remove nodes you don't use. Only install nodes with a real repo history, and check the repo isn't a look-alike fork.
- [ ] **Local agents and MCP:** use stdio transport or bind to 127.0.0.1, never 0.0.0.0. Keep human approval on shell and file-write tools. Load keys from environment variables or Windows Credential Manager, never paste them into prompts. Log every tool call.
- [ ] **Router:** new admin password; WPA3 (or WPA2-AES); disable WPS, UPnP and remote admin; put smart-home devices and visitors on the guest network with client isolation. [CISA-based guide](https://braindetox.kr/en/posts/home_router_security_guide.html) · [UBC guideline](https://cio.ubc.ca/node/3399)
- [ ] **Mac and iPhone:** automatic updates on; FileVault on; macOS firewall on; iPhone passcode plus Stolen Device Protection.

Two things to skip on purpose: Smart App Control is designed around a clean Windows install and blocks unsigned software, which would fight your Python and ComfyUI work ([TechRadar](https://www.techradar.com/pro/5-security-features-in-windows-11-pro-to-keep-you-protected-against-even-the-smartest-cyberattacks)). And a separate standard user account for daily work is ideal, but ComfyUI Desktop installs per user, so weigh the reinstall before switching.

### Phase 2: Detect (build your home SOC, 1–2 weekends)

Analogy: installing the cameras (Sysmon), wiring them to a front desk (Wazuh), and setting which events ring the alarm (rules).

- [ ] **Sysmon on durangamingpc.** On recent Windows 11 builds it's an optional feature: Settings > System > Optional features > More Windows features > Sysmon, then `sysmon -i`. If it isn't listed, use the Sysinternals download. Load a community config (SwiftOnSecurity or Olaf Hartong's sysmon-modular) so you get useful events without drowning. [BleepingComputer](https://bleepingcomputer.com/news/microsoft/microsoft-rolls-out-native-windows-11-sysmon-security-monitoring)
- [ ] **Wazuh server (your free SIEM).** Best: a spare PC or mini PC running Ubuntu, so logs survive if the main PC is compromised. Learning start: Docker Desktop with WSL 2 on durangamingpc. A 1–10 agent home lab needs about 4 CPU cores, 8 GB RAM and a 50 GB SSD. [Bassill guide](https://www.peterbassill.com/writing/deploying-wazuh-home-small-business)
- [ ] **Agents:** install the Wazuh agent on durangamingpc (add the Sysmon, PowerShell and Defender event channels to `ossec.conf`) and on the MacBook (grant Full Disk Access).
- [ ] **Turn on** file integrity monitoring for Startup folders and Run registry keys, vulnerability detection, and a 30-day retention policy.
- [ ] **First custom alerts:** Defender service stopped; new Run key or scheduled task; new local admin; a process connecting to a crypto mining pool; a new folder in ComfyUI `custom_nodes`.
- [ ] **Alerts to your phone:** Wazuh has a Slack webhook integration. Discord webhooks accept Slack-style posts, so a private channel in your Lead HQ server could receive high-severity alerts (test this before relying on it).
- [ ] **Lock down Wazuh itself:** change default passwords; keep the dashboard and API reachable only from your home network.

### Phase 3: Respond and practice (ongoing, 20 minutes a week)

Analogy: fire drills. A plan you've never rehearsed fails under pressure.

- [ ] **Weekly review:** Wazuh Security Events, the MITRE ATT&CK view, Vulnerabilities, file-integrity changes, and any disconnected agents.
- [ ] **Ticket everything** you look at, even false alarms: what fired, what you checked, verdict, fix. This is exactly the L1 workflow, and it builds a portfolio.
- [ ] **Tune noise:** when your own normal activity (ComfyUI downloads, git pulls) keeps alerting, write an exception instead of ignoring the alert.
- [ ] **Simulate attacks safely** with Atomic Red Team inside a virtual machine, never on your main PC, and confirm each test produces an alert in Wazuh mapped to its ATT&CK ID. [DEV write-up](https://dev.to/christopher_bontempi/from-setup-to-signal-building-my-first-wazuh-siem-with-sysmon-and-atomic-red-team-fdj)
- [ ] **Monthly:** re-run the Phase 0 commands and compare with your baseline.
- [ ] **Quarterly:** test-restore one file from backup.

#### Analyst practice kit (use once Wazuh is running)

Each drill makes a harmless change that looks like a real attacker technique. You find it in Sysmon and Wazuh, write a ticket, then undo it. Analogy: a fire drill with a smoke machine. The alarm should go off, nothing burns, and you practice the response. Run them in a normal PowerShell window (not Admin unless noted), one at a time.

| # | MITRE ATT&CK technique | Do this | Undo | Where it should show |
| --- | --- | --- | --- | --- |
| 1 | T1033 / T1087 Discovery (attacker looks around) | `whoami /all` then `net localgroup administrators` | nothing to undo | Sysmon Event ID 1 (process created) for whoami.exe and net.exe |
| 2 | T1547.001 Persistence via Run key | `reg add HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v DrillTest /d notepad.exe` | `reg delete HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v DrillTest /f` | Sysmon Event ID 13 (registry value set); a Wazuh alert tagged T1547.001 |
| 3 | T1053.005 Scheduled task | `schtasks /create /tn DrillTask /tr notepad.exe /sc once /st 23:59` | `schtasks /delete /tn DrillTask /f` | Sysmon Event ID 1 for schtasks.exe with the command line |
| 4 | T1059.001 Encoded PowerShell | `powershell -enc VwByAGkAdABlAC0ASABvAHMAdAAgAGQAcgBpAGwAbAA=` (prints "drill") | nothing to undo | Sysmon Event ID 1 with `-enc` in the command line; real attackers hide commands this way |
| 5 | T1136.001 New local account (Admin window) | `net user drilluser /add` | `net user drilluser /delete` | A Wazuh alert for a user account being created |

**Ticket template.** Copy one row per alert. This is the habit that matters most in an L1 job.

| Ticket | Time | Alert / rule | Host | ATT&CK | What I checked | Verdict | Action |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0001 | (example) | Registry Run key added | durangamingpc | T1547.001 | Process that wrote it (reg.exe, started by me), value (notepad.exe) | Benign: drill | Deleted key, closed |

**Weekly 20-minute review**

- [ ] Wazuh > Threat Hunting: sort by highest severity; ticket anything 10 or above
- [ ] Wazuh > MITRE ATT&CK view: which tactics lit up this week, and why?
- [ ] Wazuh > Vulnerability Detection: anything Critical or High?
- [ ] Agents page: are durangamingpc (and later the Mac) connected?
- [ ] Re-run `run-backup.cmd` with the vault mounted, then dismount

#### Next project: cyber security assistant

A local, read-only AI helper that explains Wazuh alerts and drafts tickets. It's tested on your labeled drill alerts and tuned with DSPy/GEPA. Full research and plan: [Cyber Security Assistant: Research & Plan](https://claude.ai/artifact/GH7ANnbF3y28TFJvGh3XF9).

- [ ] Phase 0: read-only `soc_assistant` indexer user, plus a `HomeSOC\08-assistant` folder
- [ ] Phase 1: working assistant (knowledge base, read-only tools, guardrails)
- [ ] Phase 2: 120+ labeled alerts and a model bake-off
- [ ] Phase 3: DSPy/GEPA tuning measured on held-out alerts
- [ ] Phase 5: 5-minute demo and results sheet for employers

## If something looks wrong: your incident playbook

Contain first, investigate second, rebuild last, and write it all down. This follows the Detect, Respond, Recover stages in NIST SP 800-61 Rev. 3. Analogy: smelling gas at home. You don't hunt for the leak with a lit match; you get out, call it in, then fix it.

**Warning signs on durangamingpc:** GPU or CPU busy while you're idle; Defender suddenly off; an unknown startup item or scheduled task; a new folder in `custom_nodes` you didn't add; login alerts or password-reset emails you didn't request.

1. **Don't wipe or reboot yet.** Evidence lives in memory and logs.
2. **Contain:** unplug Ethernet or turn off Wi-Fi on that machine. Leave it powered on.
3. **From a clean device (your iPhone):** change the Google and Microsoft passwords first, since they reset everything else. Then sign out all sessions and revoke or rotate tokens: Discord bot, RunPod, Hugging Face, GitHub.
4. **Open a ticket** and timestamp every step from here on.
5. **Investigate:** in Wazuh, pull the timeline for that agent. What process started, what it connected to, what changed in Run keys and `custom_nodes`. Match findings to ATT&CK tactics.
6. **Eradicate:** remove the bad node or package and run a Microsoft Defender Offline scan. If a stealer or miner is confirmed, a clean reinstall is safer than cleanup.
7. **Recover:** restore projects from a backup made *before* the first sign of trouble. Reconnect, and watch Wazuh closely for a week.
8. **Lessons learned:** how did it get in, and why didn't you catch it sooner? Add one new rule or hardening step so it can't happen the same way twice.

**Playbook card: suspicious ComfyUI node**

- [ ] Stop ComfyUI
- [ ] Move the node folder out of `custom_nodes` (don't delete it; it's evidence)
- [ ] Check its `requirements.txt` for unusual packages or custom download links
- [ ] If browser data could have been read, change saved passwords and sign out all sessions
- [ ] Report it on the Comfy Registry or forum

## How this maps to an L1 SOC job

This home lab covers the three things a SOC analyst friend told you to study: SIEM (Wazuh), endpoint protection (Defender plus Sysmon) and ticketing (your weekly tickets).

| L1 skill | Where you practice it here |
| --- | --- |
| Monitoring a SIEM | Phase 2 Wazuh dashboard, weekly review |
| Alert triage | Deciding real vs. noise on each alert, Phase 3 |
| Endpoint telemetry | Reading Sysmon process and network events |
| Frameworks | Tagging findings with MITRE ATT&CK IDs and NIST CSF functions |
| Ticketing and escalation | One ticket per alert, with verdict and notes |
| Incident response | The playbook above, rehearsed with Atomic Red Team in a VM |

## Sources

- [Hexnode: the 3 tiers of a SOC](https://www.hexnode.com/blogs/explained/what-are-the-3-tiers-of-soc/)
- [Training Camp: SOC tiers](https://trainingcamp.com/glossary/soc-tiers/)
- [Petronella: What is a SOC](https://petronellatech.com/blog/what-is-a-security-operations-center)
- [SentinelOne: EDR vs SIEM vs SOAR vs XDR](https://www.sentinelone.com/cybersecurity-101/xdr/understanding-the-difference-between-edr-siem-soar-and-xdr/)
- [Hexnode: EDR vs SIEM](https://www.hexnode.com/blogs/?p=32623)
- [Barr Advisory: NIST CSF 2.0](https://www.barradvisory.com/resource/everything-you-need-to-know-about-nist-2-0)
- [NIST CSRC: Incident Response and SP 800-61 Rev. 3](https://csrc.nist.gov/projects/incident-response)
- [Picus: MITRE ATT&CK beginner's guide](https://www.picussecurity.com/resource/blog/mitre-attack-framework-beginners-guide)
- [Cloud Security Alliance: ComfyUI cryptomining botnet](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-workload-exposure-cryptomining-20260408/)
- [Gigazine: ComfyUI\_LLMVISION malware](https://gigazine.net/gsc_news/en/20240611-comfyui-llmvision-malware)
- [Comfy blog: January 2025 security update](https://blog.comfy.org/p/comfyui-2025-jan-security-update)
- [AI Weekly: impersonating ComfyUI node repo](https://aiweekly.co/node/2573)
- [Backslash Security: vulnerable MCP servers](https://www.backslash.security/blog/hundreds-of-mcp-servers-vulnerable-to-abuse)
- [WorkOS: MCP server security risks](https://workos.com/blog/mcp-security-risks)
- [Peter Bassill: Wazuh for home and small business](https://www.peterbassill.com/writing/deploying-wazuh-home-small-business)
- [BleepingComputer: native Sysmon in Windows 11](https://bleepingcomputer.com/news/microsoft/microsoft-rolls-out-native-windows-11-sysmon-security-monitoring)
- [TechRadar: Windows 11 Pro security features](https://www.techradar.com/pro/5-security-features-in-windows-11-pro-to-keep-you-protected-against-even-the-smartest-cyberattacks)
- [Home router guide based on CISA advice](https://braindetox.kr/en/posts/home_router_security_guide.html)
- [UBC: Securing your home router](https://cio.ubc.ca/node/3399)
- [DEV: Wazuh + Sysmon + Atomic Red Team](https://dev.to/christopher_bontempi/from-setup-to-signal-building-my-first-wazuh-siem-with-sysmon-and-atomic-red-team-fdj)
