+++
title = "Lock In — Competition Prep Guide"
weight = 2
description = "Where to start, a leveled roadmap, and a prep track for CCDC, NCAE CyberGames, CPTC, DOE CyberForce and CIRCUS."
icon = "fa-solid fa-lock"
+++

> [!info] Where this comes from
> An upgrade of Shaamad's Cybersecurity Intern Training Resource Guide ([on this wiki](/toolbox/intern-training-guide/), [original on HackMD](https://hackmd.io/WgpXC7fWTvOlRfgSy9FhTA)), with competition research checked on Nov 27, 2026. Something out of date? Say so in #study-sessions.


FAU Cybersecurity Club · President: Shaamad Allison (since Jan 2025) · 40+ active members · 300+ on Discord

## Pick your door

- **Door 1 — Brand new — start here:** Never competed, new to Linux, or just joined? Do the [two-week Start Here list](#start-here--your-first-two-weeks) first — four steps, in order.
- **Door 2 — Already know the basics — jump to your comp:** Go straight to the competition tracks: [CCDC](#ccdc--blue-team-defense) · [NCAE CyberGames](#ncae-cybergames--beginner-two-tracks) · [CPTC](#cptc--pentest-engagement) · [DOE CyberForce](#doe-cyberforce--energy--it--ot) · [CIRCUS](#circus--collegiate-incident-response-competition-incident-response--dfir).

Difficulty tags used throughout: **[Beginner]** = roadmap Level 0/1 · **[Intermediate]** = Level 2 · **[Advanced]** = Confident.

## Start Here — Your First Two Weeks

1. **Linux terminal:** [Linux Journey](https://linuxjourney.com) → [BreachLab](https://breachlab.org/) — 325 levels, 6 tracks ([tracks page](https://breachlab.org/tracks)). Start here: **Ghost — 40 levels, Easy–Hard — Linux & shell fundamentals.**
2. **Networking basics:** TryHackMe Pre-Security path + [Linux Fundamentals](https://tryhackme.com/room/linuxfundamentalspart1)
3. **First scored environment:** [NCAE MiniHack Sandbox](https://ui.sandbox.ncaecybergames.org/challenges) + [walkthrough playlist](https://youtu.be/gu5A2yCITRs?list=PLqux0fXsj7x3WYm6ZWuJnGC1rXQZ1018M) — and watch [NCAE Lockin — Shaamad's playlist](https://youtube.com/playlist?list=PLzKxHmDw6q1XfBsWa5aRhY8iQEaX46eXo&si=IQjMKx1Z-aNFrm8t) if you're trying to get into a competition like NCAE CyberGames (see NCAE track below)
4. **Pick a color:** Blue → [cypat.guide](https://cypat.guide/) + the [practice-images spreadsheet](https://docs.google.com/spreadsheets/d/1cdVHtk4w5JDJCYy-EO2_ycr0ZqMgUyjFOVDn5Y8eGVw/edit?gid=735920429#gid=735920429) (CyberPatriot practice images for Windows and Linux, plus Cisco Packet Tracer labs toward the CCNA) · Red → [HTB Starting Point](https://app.hackthebox.com/starting-point)
   **Windows in these two weeks:** [Microsoft PowerShell 101](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/01-getting-started?view=powershell-7.5) + [UnderTheWire](https://underthewire.tech/wargames/century/1) for Windows / PowerShell basics · [cypat.guide](https://cypat.guide/) + the practice-images spreadsheet for Windows hardening on CyberPatriot practice images · [LetsDefend — Incident Response (Windows)](https://app.letsdefend.io/training/lessons/incident-response-windows) for Windows forensics and audit logs.
5. **Serious about CCDC? Start the UC Irvine CCDC Bootcamp early:** [UCI CCDC Bootcamp Drive folder](https://drive.google.com/drive/folders/1vxvuqwHb7-5-OxNGUOANXyeEsf_eM2zd) — very extensive, and worth doing end to end. Don't wait until you're rostered to open it. Also listed in the Lab Library and the CCDC track.

## Roadmap

### Level 0 — Beginner
**Linux Starting 5:** Linux Journey · [BreachLab](https://breachlab.org/) — 325 levels, 6 tracks, free to start ([tracks page](https://breachlab.org/tracks)) — Ghost — 40 levels, Easy–Hard — Linux & shell fundamentals · Phantom — 40 levels, Easy–Hard — Post-exploitation, containers & cloud · Specter — 22 levels, Medium–Insane — Recon & initial access · Mirage — 53 levels, Easy–Insane — Web app exploitation · Sentinel — 56 levels, Easy–Hard — Blue team, SOC & DFIR · Wraith — 114 levels, Easy–Insane — Active Directory · Planned: Oracle — AI / LLM attacks · Nexus — CI/CD attacks · TryHackMe Linux Fundamentals · [pwn.college Linux Luminarium](https://pwn.college/linux-luminarium/) · NCAE MiniHack Sandbox
**Windows Starting 5:** [Microsoft PowerShell 101](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/01-getting-started?view=powershell-7.5) · [TryHackMe Registry Persistence Detection](https://tryhackme.com/room/registrypersistencedetection) · [UnderTheWire Century](https://underthewire.tech/wargames/century/1) · [PowerShell Basics (cypat.guide)](https://cypat.guide/docs/windows/scripting/introduction_powershell) · [TryHackMe Windows/AD Basics](https://tryhackme.com/room/winadbasics)
**Also:** [picoCTF](https://play.picoctf.org/) · [CTF101](https://ctf101.org/) · [LetsDefend SOC Fundamentals](https://app.letsdefend.io/training/lessons/soc-fundamentals) · [Splunk BOTS](https://bots.splunk.com/login?redirect=/) · [RegExr](https://regexr.com/) · [NCAE YouTube](https://www.youtube.com/@ncaecybergames) · [Professor Messer](https://www.youtube.com/@professormesser) · [John Hammond](https://www.youtube.com/@_JohnHammond)

**Milestone → Level 1:** Finish BreachLab's Ghost track (Ghost I and II), harden one CyberPatriot image start-to-finish, complete one MiniHack run and explain the scoreboard.

### Level 1 — Intermediate
[SadServers](https://sadservers.com/) · [LetsDefend IR Windows](https://app.letsdefend.io/training/lessons/incident-response-windows) · [LetsDefend IR Linux](https://app.letsdefend.io/training/lessons/incident-response-linux) · [LetsDefend Web Attacks 101](https://app.letsdefend.io/training/lessons/web-attacks-101) · [Securing a Linux Server (sourque)](https://sourque.com/blog/securing-a-linux-server/#toc_13) · [Cal Poly Cyber Bootcamps](https://cysec.team/bootcamps/) · [CYOTEE](https://github.com/CenterForSecureAndDependableSystems/CYOTEE/tree/master) (good lab-exercises repo, but the CyberPatriot practice images already cover this ground — supplement, not a replacement) · [O'Reilly Library](https://learning.oreilly.com/home/) (free for FAU students per original guide) · [How to Win CCDC](https://www.winterknight.net/how-to-win-ccdc-overview/)

**Milestone → Level 2:** Hold a scored service up through a full mock comp, finish CYOTEE Linux + AD hardening labs, publish one writeup.

### Level 2 — Confident / Competition Ready
[pwn.college](https://pwn.college/) · [PortSwigger Web Security Academy](https://portswigger.net/web-security) · [Hack The Box](https://hackthebox.com/) · [GOAD](https://github.com/Orange-Cyberdefense/GOAD) · [BreachLab — Wraith & Mirage tracks](https://breachlab.org/tracks) (Wraith — 114 levels, Easy–Insane — Active Directory · Mirage — 53 levels, Easy–Insane — Web app exploitation · Phantom — 40 levels, Easy–Hard — Post-exploitation) · [WRCCDC Archive](https://archive.wrccdc.org/images/) · [Ludus](https://docs.ludus.cloud/) · [FAU CCDC scripts](https://github.com/caol777/CCDC-scripts/tree/main) · [WGU Blue-Team-Tools](https://github.com/WGU-CCDC/Blue-Team-Tools) · [DFIR Cheat Sheet](https://www.jaiminton.com/cheatsheet/DFIR/)

## Competition Tracks

### CCDC — Blue Team Defense
- Official 2026 rules (verified live Nov 27, 2026): https://www.nationalccdc.org/rules.html
- Roster up to 12, 8 compete, max 2 grad students; printed materials allowed; no outside assistance; no offense outside your network; team scripts must be public ≥3 months and declared/frozen.
- Scoring shape (varies by event/year): uptime ≈35–50%, injects ≈35–50%, IR/red team ≈10–30%. Injects are the weakest area nationally.
- Strategy: https://www.winterknight.net/how-to-win-ccdc-overview/ · https://www.winterknight.net/how-to-win-ccdc-scoring/ · https://www.winterknight.net/how-to-win-ccdc-injects/
- Explainer: https://github.com/lugatuic/uic-competitive-security/blob/HEAD/docs/ccdc101.md
- New-team guide (PDF): https://web.cs.wpi.edu/~cshue/cdc/preparing.pdf
- Practice: https://archive.wrccdc.org/images/ · UC Irvine CCDC Bootcamp (very extensive, and worth doing): https://drive.google.com/drive/folders/1vxvuqwHb7-5-OxNGUOANXyeEsf_eM2zd · Cheat sheet: https://www.levelblue.com/blogs/spiderlabs-blog/web-application-defenders-cookbook-ccdc-blue-team-cheatsheet
- CyberPatriot deep dive: see "How CyberPatriot practice images actually work" below — what 57 practice-image answer keys actually check (ranked Linux/Windows classes, detection one-liners, penalty rules). Same hardening muscle CCDC uses: restraint, real config fixes, don't break scored services.
- AD lab: populate GOAD or your Evan's Lab DC with BadBlood (https://github.com/davidprowe/BadBlood) so defending it feels like a real enterprise — see "Build your AD lab" below.
- Note: reported 2027 transition to National Cyber Readiness Foundation (single UIC source) — confirm on nationalccdc.org. No 2027 dates verified.
- **CTFs to play — CCDC:** CCDC itself is defense, not a CTF — but CTF reps build the Linux/Windows fundamentals and hardening-adjacent skills you defend with on game day. [picoCTF](https://play.picoctf.org/) **[Beginner]** — the best beginner CTF platform, always open; Linux, web, and forensics fundamentals · [Hack The Box Starting Point](https://app.hackthebox.com/starting-point) **[Beginner]** — free guided intro machines for Linux/Windows fundamentals and first footholds.



**Do this week — CCDC:**
- [ ] Run one CyberPatriot practice image start-to-finish with cypat.guide open (from the practice-images spreadsheet) and write up what you fixed.

**Prep checklist — CCDC:**
- [ ] Read the 2026 rules + all three "How to Win CCDC" guides
- [ ] Assign roles early: captain, writer/inject lead, Linux, Windows/AD, firewall, web, floater
- [ ] Run WRCCDC archive images as timed mock comps
- [ ] Print your runbooks — printed materials are allowed
- [ ] Practice injects under a timer, not just hardening

#### FAU CCDC Playbook — FAU CCDC-scripts / Plinko Tooling
Repo: https://github.com/caol777/CCDC-scripts — Horse Plinko HPCC4 Blue Team Scripts (Linux, Plinko, Windows, injects, misc folders). Windows boxes are hardened by hand. Default credentials are published in the competition docs — rotate day 1, never printed here.

**First-15-minutes run order:**
1. `inventory.sh` + `bad.sh` first (read-only) — snapshot the box; find privesc/persistence gaps, SUID/GTFOBins, sudoers, `ld.so.preload`.
2. `firstrun.sh` (baseline hardener, makes changes) — backups, tool install, netcat removal, SSH hardening, php.ini.
3. `passwd.sh` — rotate every password, update the scoring user immediately, write the CSV down on paper.
4. `iptables.sh` OR `ufw.sh` (pick one) — firewall allowlist; keep SSH and every scored port open.

**From the README:** save every script's output; copy outputs/backups to the out-of-scope blackbox; verify services after each step; keep scripts private from Red Team.

### NCAE CyberGames — Beginner, Two Tracks

#### NCAE Lockin — Shaamad's playlist
**Watch this first:** [NCAE Lockin — Shaamad's playlist](https://youtube.com/playlist?list=PLzKxHmDw6q1XfBsWa5aRhY8iQEaX46eXo&si=IQjMKx1Z-aNFrm8t) — 33 videos. This is the playlist members should watch if they are trying to get into a competition like NCAE CyberGames. Work through it in order — it takes you from how red teaming works to the full defense checklist you run on game day.

What it covers:
- **Intro to Red Teaming** (1)
- **Scanning** — Host Discovery, Identifying Services (2–3)
- **Initial Access** — Overview and Outdated Services, FTP and Anonymous Login, SMTP and Username Disclosure, SSH and Password Attacks, HTTP and Login Pages, SQL, PHP Backdoor, and Complex Attack Chains (4–9)
- **Privilege Escalation** — Overview and Outdated Distro, Sudo, Sensitive Writable Files, SUID, Capabilities, Automating with Scripts (10–15)
- **Command Line Auditing** — Overview and Background Knowledge, Bash Trap Debug Method, Auditd Method (16–18)
- **Persistence** — Overview and Setup, SSH Public Key, Extra User, Extra Systemd Service, Systemd Service Backdoor (19–23)
- **The Defense Checklist** — Overview and Resources, Changing Passwords Securely, Users, Groups, and Sudo, Upgrading Packages Securely, Cron and Systemd Timers, Processes, Firewall, Secure Services Apache2 and OpenSSH, Backups, Auditing and Monitoring (24–33)

- Official: https://www.ncaecybergames.org/ · Tutorials: https://www.ncaecybergames.org/tutorials
- Defensive track (uptime + injections vs. live red team) + Jeopardy CTF, same event. Sandbox from Sept; teams Oct–Jan; virtual regionals Feb–Mar; in-person finals April. Duration varies by year.
- Sandbox: https://ui.sandbox.ncaecybergames.org/challenges · YouTube: https://www.youtube.com/@ncaecybergames
- Walkthrough: https://medium.com/@sukumedic/ncae-c2games-minihacks-challenge-walkthrough-13bb8e55e1f5 · Notes: http://blue.ufsit.club/ncae/ncae_vids_notes.html
- FAU guide: https://hackmd.io/@kk3s9uo6RJSIRjafMnMIoA/rkSU9OQ5Wl · Scripts: https://github.com/FAUCyberSecurityClub/NCAE.git
- Gap: no full technical AARs found comparable to CCDC/CPTC.
- **CTFs to play — NCAE CyberGames:** Half of this event *is* a CTF — train for the jeopardy track directly, and split the team: infra defenders + CTF solvers. **The jeopardy CTF track itself** — challenges released through the day, alongside the defensive track; the MiniHack sandbox is where you rehearse them · [picoCTF](https://play.picoctf.org/) **[Beginner]** — the best beginner CTF platform, always open, same jeopardy format · [MetaCTF](https://metactf.com/) **[Beginner]** — CTF events and practice challenges, beginner through advanced; extra jeopardy reps between events.


**Do this week — NCAE CyberGames:**
- [ ] Start the NCAE Lockin playlist and deploy the free MiniHack sandbox for one full run.

**Prep checklist — NCAE CyberGames:**
- [ ] Create a free account with your school email
- [ ] Watch NCAE Lockin — Shaamad's playlist (33 videos)
- [ ] Finish the MiniHack sandbox solo, then as a team
- [ ] Watch the official playlist with UFSIT's written notes open
- [ ] Run FAU's first-run hardening script and understand every line
- [ ] Split the team: infra defenders + CTF solvers

### CPTC — Pentest Engagement
- Official (verified live Nov 27, 2026): https://cp.tc/compete/ · Support: https://cp.tc/support/
- Up to 6 competitors + alternates. Regionals Oct/Nov; Global Finals January at RIT.
- Scoring: four pillars, no published percentages — technical findings, reporting, client communication, professionalism. One experienced team estimates technical ≈30–40%.
- Report: executive summary → engagement summary → methodology → strategic recommendations → findings (evidence, impact/likelihood, remediation) → appendices. Report-as-you-go. Finals: 10-min presentation, all members speak.
- Guide: https://howtowincptc.com/ (print: https://howtowincptc.com/print.html) · Reports: https://github.com/globalcptc/report_examples
- Writeups: https://blog.atch.dev/posts/an-uncomprehensive-guide-to-doing-well-in-cptc/ · https://sourque.com/blog/cptc/ · https://dumosuku.com/posts/CPTC/ · https://werewolves.world/blog/11102025
- Labs: GOAD · HTB Pro Labs · PortSwigger · [BloodHound](https://github.com/SpecterOps/BloodHound) · [OffSec Proving Grounds](https://www.offensive-security.com/labs/) · BadBlood-populated AD lab (https://github.com/davidprowe/BadBlood — practice BloodHound, Kerberoasting, and AS-REP roasting against a domain that looks like a real client; see "Build your AD lab" below)
- Deductions: dangerous exploits, brute-force lockouts, inappropriate phishing, overloading ICS/SCADA, pasting sensitive data into ChatGPT/CyberChef. Own mistakes fast (up to 95% recoverable).
- **CTFs to play — CPTC:** CPTC is a consulting engagement, not a CTF — but CTF-style machines are where the web + privesc chains you report on come from. [Hack The Box](https://hackthebox.com/) **[Advanced]** — machines and Pro Labs; web, AD, and privesc chains at CPTC scale · [TryHackMe](https://tryhackme.com/) **[Beginner]** — guided rooms to build the technique before you run it unaided on HTB · [PortSwigger Web Security Academy](https://portswigger.net/web-security) **[Advanced]** — free web exploitation curriculum, one vulnerability class at a time; CPTC environments are web-heavy.



**Do this week — CPTC:**
- [ ] Set up the Kali bootstrap (`setup/install.sh --rdp`) and pre-build your teamtools carry folder (`~/.local/share/teamtools/tools`) as Plan B.

**Prep checklist — CPTC:**
- [ ] Read How to Win CPTC end-to-end, incl. the print-all version
- [ ] Study real finalist reports before you ever scan anything
- [ ] Build a pre-written findings database + report template
- [ ] Train on GOAD and one HTB Pro Lab as a team, RAYG style
- [ ] Rehearse the 10-minute client presentation

#### FAU CPTC Playbook — FAU CPTC Team Tools + Methodology
Repo: https://github.com/nationalcptc-teamtools/Florida-Atlantic-University — runbook/, drills/, setup/, scripts/, parkershit/, report-generator/, UCI-notes/, machines.md, study-roadmap.md. Doctrine: collect with scripts, exploit by hand.

*Season example — CPTC12 (that season's example, NOT current rules): client Butters Family Farm, SE Regional at Augusta University, assessment 10:00a–6:00p ET, report due 11:59p ET, team identity "Southeast-N." Confirm the current ruleset at https://cp.tc/compete/. IPs like 10.109.124.x / 10.10.x.x in team notes are CPTC12 examples — use your own scope IPs.*

**Reporting is where the points are — report quality is the majority of the score.**

**Methodology (the most important part):** Think dynamically. Websites are the highest attack surface — hit the websites first, then pivot to users on the Windows/Linux boxes.
Flow: Scope → Recon → Foothold → Privesc → AD/lateral → Domain Admin → Report + out-brief.

- **Notes:** per-host template — HOST (IP / hostname / role): OS / version · Open ports · Services + versions · Creds found here · Access level reached: none / user / local admin / DA · Findings (ref #) · Commands that worked · Screenshots (path) · Loot / files pulled · Next steps / dead ends; document host/finding/screenshot/command/timestamp as you go; breadth over depth; pivot after 45–60 min stuck. Time budget ~20% recon, ~55% exploitation, last ~25% write.
- **Recon:** Windows drops ICMP so always `-Pn`; 88+389+445 = DC.
- **Ports:** 21 FTP anon, 22 SSH, 80/443 web, 88 Kerberos, 389 LDAP, 445 SMB, 1433 MSSQL, 3389 RDP, 5985 WinRM.
- **AD without creds:** anon SMB shares, AS-REP roast, rid-brute.
- **First creds:** anon SMB/FTP share, web config, AS-REP, spray — one password at a time, lockout discipline.
- **With creds:** BloodHound (shortest path to DA, Kerberoastable, DCSync rights). Match BloodHound collector version to BloodHound version.
- **Hashcat modes:** NTLM 1000, Net-NTLMv2 5600, Kerberoast 13100, AS-REP 18200.
- **Lateral:** evil-winrm, Pass-the-Hash, wmiexec. **DCSync:** secretsdump -just-dc.
- **Windows privesc:** `whoami /priv` first (SeImpersonate → PrintSpoofer/GodPotato), winPEAS. **Linux privesc:** `sudo -l` first, SUID/GTFOBins, linpeas.
- **Web:** gobuster/feroxbuster; SQLi/LFI/cmd-injection/upload/XSS — confirm by hand. Credential reuse web → SSH → AD is the most reliable chain.
- **Pivoting:** chisel/ligolo-ng, proxychains. **File transfer:** HTTP serve from carry folder; iwr/certutil/wget to pull.
- **Money chain:** anon SMB / web creds → BloodHound → kerberoast + crack → spray for local admin → secretsdump -just-dc → Pass-the-Hash evil-winrm = DA.

**Reporting is where the points are:** executive summary in business language, methodology, findings with CVSS/severity/business impact/evidence/steps-to-repro/remediation, attack narrative, appendices. Report as you go; disclose criticals live. Out-brief: everyone speaks, 7–8 min, leave 20–30% for Q&A.

**Toolkit:** `setup/install.sh --rdp` (Kali attack-box installer, RDP bootstrap from Windows VDI); carry folder `~/.local/share/teamtools/tools` (linpeas, winPEAS, pspy, ligolo, chisel, SharpHound); `setup/tmux-keys.sh` (Alt+1..9); `scripts/local-linux-enum.sh`; `web-recon.sh` + `web-vuln-tests.sh` (Parker's web kit); report-generator on localhost:5001 with ~35 prewritten findings; `generate_report.sh` → LaTeX → Overleaf → PDF.

**Game-day fixes:** report skeleton must be cloned first; overviews must be rewritten for the actual client before generating; fix the start==end typo in generate_report.sh; match BloodHound collector to BloodHound version; fill the required AI-workflow/AI-efficacy sections honestly — Claude shapes prose from real evidence, never invents a finding/severity/impact.

**Scope discipline:** work only inside the provided VDI + client O365; no third-party tools/drives/chat; VDI/VPN/hosting env out of scope.

### DOE CyberForce — Energy / IT + OT
- Official: https://cyberforce.energy.gov/cyberforce-competition/ · Argonne: https://www.anl.gov/sss/cyberforcer-program
- Blue team + ICS/OT (HMI/PLC, unpatchable, "zero-dollar" defenses) + scored usability + anomalies + C-Suite document/video. ~3 weeks pre-competition SSH access to harden.
- Scenarios: hydropower (2021), smart city (2024), offshore oil & gas (2025); official site describes 2026 as electricity and critical defense facilities.
- Scoring weights change yearly; the circulated 5,000-pt split is from 2018. No 2026 date verified.
- Prep: https://github.com/lugatuic/uic-competitive-security/blob/HEAD/competition-prep/cyberforce/role-prep/vuln_hunter_guide.md
- Labs: https://github.com/Fortiphyd/GRFICSv3 · https://github.com/iburres/otforge
- **More OT labs for CyberForce prep** (verified Nov 27, 2026):
  - [Labshock](https://github.com/zakharb/labshock) — full OT range in Docker: SCADA, PLC (all 5 IEC 61131-3 languages), engineering workstation, firewall/DMZ, IDS, SIEM. Protocols: Modbus RTU/TCP, EtherNet/IP, BACnet IP, OPC UA, MQTT, S7 (no DNP3). Free in trial mode — 5-min init delay + 40-min session limit, unlimited restarts.
  - [Industrial-Protocols-Labs](https://github.com/spolinovskiy/industrial-protocols-labs) — protocol-by-protocol packet lab in Docker with a shared FUXA HMI. Protocols: Modbus, OPC UA, BACnet, CIP/EtherNet/IP, DNP3, IEC-104, MQTT, S7. Caveats: very new — IEC-104 is a placeholder TCP echo server (packet-capture demo only), DNP3 control handling is minimal, DNP3 does not build reliably on arm64.
  - [ICSSIM](https://github.com/AlirezaDehlaghi/ICSSIM) — Docker bottle-filling factory (two PLCs, HMIs, Purdue tiers 1–3) with a built-in attacker container. Modbus TCP — recon, command injection, segmentation practice.
  - [ICS-SimLab](https://github.com/JaxsonBrownie/ICS-SimLab) — configurable Docker ICS (Curtin): JSON/Python-defined devices and registers; pre-built solar smart grid, bottle-filling, and IED network sims. Modbus TCP + Modbus RTU (via socat). Small community.
  - [MiniCPS](https://github.com/scy-phy/minicps) — Mininet-based CPS simulation (SUTD) incl. SWaT-S1, stage 1 of the real SWaT water plant. Protocols: Modbus (pymodbus), EtherNet/IP (cpppo). Code-heavy; budget time for dependency pinning on newer Python.
  - [Praxis](https://github.com/jhenrysec/praxis) — Proxmox blueprint: Red/Blue/OT zones, AD, OpenPLC, Ignition, GRFICSv2. Protocols: Modbus TCP, DNP3, EtherNet/IP, OPC-UA, IEC 61850; scenarios mapped to MITRE ATT&CK for ICS. Heavy — author's reference host is 64 GB RAM / 4 TB ZFS on Proxmox VE 9.x and the workflow assumes Claude Code; adapt it, don't one-click it.
  - [ICS-PCAP-Challenges](https://github.com/SackOfHacks/ICS-PCAP-Challenges) — 331 guided PCAP challenges, 70 datasets, 28 OT protocols (Modbus/TCP, DNP3, IEC-104, IEC 61850, EtherNet/IP/CIP, S7, BACnet, OPC UA, more). Start with the <1 GB starter set, not the ~351 GB full pull.
  - [TryHackMe ICS rooms](https://tryhackme.com/room/attackingics1) — hosted zero-setup Modbus practice: [Intro to the World of OT/ICS](https://tryhackme.com/room/introductiontotheworldofotics), then Attacking ICS Plant #1 (VirtuaPlant bottle-filling plant) and #2. Use VirtuaPlant hosted here, not its raw repo (unmaintained, broken on current pymodbus). Some rooms need a subscription — check the lock icon.
- Writeups: https://erau.edu/hub-spoke/stories/a-cyber-force-to-be-reckoned-with · https://www.luc.edu/cas/about/newsevents/studentprofiles/cyberforcecompetition/ · https://www.sci.pitt.edu/news/innovating-defense-sci-faculty-students-bring-cybersecurity-life-doe-cyberforce-2025
- **CTF-style practice — DOE CyberForce (the anomalies):** The anomalies *are* the CTF inside CyberForce — forensic and code challenges scored through the day; practice them like a CTF. [ICS-PCAP-Challenges](https://github.com/SackOfHacks/ICS-PCAP-Challenges) **[Intermediate]** — 331 guided PCAP challenges across 28 OT protocols, the closest free practice for CyberForce's anomaly / traffic-analysis challenges · **CyberForce anomalies** — the competition's own CTF-style challenges; rehearse the format with the PCAP challenges above, and practice solo anomalies via Conquer the Hill®.


**Do this week — DOE CyberForce:**
- [ ] Spin up Labshock for one session, or work one ICS-PCAP challenge.

**Prep checklist — DOE CyberForce:**
- [ ] Split roles: IT defense, OT/ICS, anomalies, documentation/C-Suite
- [ ] Stand up GRFICSv3 or OTForge and learn Modbus basics
- [ ] Plan the 3-week contract period week by week
- [ ] Treat documentation as a scored event, not an afterthought
- [ ] Practice solo anomalies via Conquer the Hill®

### CIRCUS — Collegiate Incident Response Competition (Incident Response / DFIR)
Official: https://circuscomp.net/

Circus-themed, scenario-driven, for undergraduate students. Teams act as incident responders and digital forensics consultants after a simulated breach: receive a client scenario and forensic artifacts from a compromised environment, determine what happened, document how it happened, and communicate clear recommendations to corporate management.

- **How CIRCUS differs:** no live blue-team defense and no pentesting. It is investigation, evidence, and reporting/presentation — the report and the deposition-style Q&A are the game. Process over flag-hunting; evidence handling and chain of custody; deliverables mirror professional work, judged for legal/executive/business audiences; no offensive hacking needed.

- **Team & eligibility:** roster up to 7 students, competition team up to 5, plus a faculty/staff team representative and a team captain; team chooses its region. Competitors must be at least part-time undergraduates — any major/certificate counts; open to community colleges, universities, and trade schools. A school may field as many teams as it wishes in the virtual portion, but only one team per school can advance to the final. Faculty/staff rep may coach during the virtual and report-writing portion; once a live event begins they can observe but not coach.

- **Season flow:** form team and register → meet the client (statement of work + download locations for "backed up" images of their systems) → investigate one to two weeks (set per season) across several systems — mix of OSes, logs, files, user activity — what happened, when, how, and what was affected → document as you go (every artifact, where found, how handled) → write the incident report (biggest part of score) → top five reports in each division earn a Regional Final invitation: present live to a simulated audience (legal counsel, law enforcement, or mock grand jury) and answer questions → top two teams in each division in each region advance to Nationals at SCALE in Pasadena, April 3, 2027.

- **Divisions (judged separately):** Division I = four-year colleges/universities (or community colleges with a bachelor's in IT/CS/cyber or similar); Division II = two-year colleges and trade schools without such a four-year degree.

- **Scoring (approx.):** Artifact Discovery ~25% · Findings Report ~50% · Final Presentation ~25%. Takeaway: you do not have to find everything — teams that document carefully and communicate clearly can beat teams that find more but explain less. Focus areas: IR procedures and decision-making; evidence handling, documentation, chain of custody; host, log, and network forensics; technical and executive-level report writing; final oral presentation and Q&A.

- **2026–27 season dates (as listed on circuscomp.net):** Regional Images Released Dec. 5, 2026 · Regional Reports Due January 16, 2027 · Regional Final East at Liberty University Jan. 23, 2027 9AM–5PM EST · Regional Final West at Coastline College Jan. 30, 2027 9AM–5PM PST · At-Large Virtual Feb. 13, 2027 9AM–5PM PST · National Finals at SCALE (Southern California Linux Exposition), Pasadena Convention Center, Pasadena, California, Saturday April 3, 2027 8AM–6PM PST. The At-Large region is virtual, so no travel is required to compete — Nationals travel to Pasadena only if you advance.

- **Finals detail (per SCALE, socallinuxexpo.org):** finalist teams are "deposed" by their client's legal counsel (the judges) and present findings with intense Q&A; each team is allotted 30 minutes for presentation and Q&A lasts 15–20 minutes afterwards; judges are recruited from cybersecurity professional organizations, law firms, and law enforcement.

- **Tool rules:** open-source and commercially available trial software allowed (e.g. Autopsy, CAINE); fully licensed commercial forensics tools requiring a paid license (e.g. FTK) are NOT permitted; you may download/use tools, copy files, and download systems (VMs/containers) as instructed for analysis, but may not modify competition system configuration; printed reference materials welcome; internet and AI tools may be used for research, but heavy reliance in the report or correspondence may lower score — analysis and words must be yours; offensive activity outside the assigned environment = disqualification.

**Free tools to explore (examples only — confirm each fits the rules; practice with the toolkit before the competition starts):** disk/file — Autopsy, The Sleuth Kit, CAINE, SIFT Workstation · memory — Volatility · Windows logs/artifacts — Event Viewer, PowerShell, RegRipper, Hayabusa, Chainsaw · Linux logs — grep, awk, jq, journalctl, /var/log · timelines — Plaso (log2timeline), Timesketch, or a well-organized spreadsheet · network — Wireshark, Zeek · decoding — CyberChef · describing attacker behavior — MITRE ATT&CK as shared vocabulary.

**Start here — IR/DFIR path (all already in this guide):** [LetsDefend IR Windows](https://app.letsdefend.io/training/lessons/incident-response-windows) + [LetsDefend IR Linux](https://app.letsdefend.io/training/lessons/incident-response-linux) and LetsDefend's Windows forensics material · [BreachLab — Sentinel](https://breachlab.org/tracks) — 56 levels, Easy–Hard — Blue team, SOC & DFIR · [TryHackMe — Registry Persistence Detection](https://tryhackme.com/room/registrypersistencedetection) and TryHackMe SOC/forensics rooms · [Splunk Boss of the SOC](https://bots.splunk.com/login?redirect=/) · [DFIR Cheat Sheet](https://www.jaiminton.com/cheatsheet/DFIR/). Then practice the real deliverable: turn one investigation into a written report + a 30-minute presentation with hostile Q&A.

**CTF-style DFIR reps — CIRCUS:** CIRCUS rewards process over flag-hunting, so there is no separate CTF platform here — but its artifact-discovery questions are CTF-shaped. Treat forensics-question practice as your CTF reps: decoding with CyberChef, token questions on jwt.io, and log analysis (auth-log brute-force attribution) — the same question shapes catalogued in "How CyberPatriot practice images actually work" below. The difference from a CTF: every answer still has to land in the report, with evidence and chain of custody.

**Strong report:** executive summary a non-technical reader can understand in two minutes; clear timeline with evidence behind each entry; evidence for every claim (where found, what it shows, how handled); facts apart from conclusions, with confidence stated; scope and limits (what could not be determined, and why); practical recommendations for containment, recovery, prevention; professional polish, consistent formatting, readable screenshots, one final read-through by someone who did not write it.

**Good presentation:** sessions run about 45–60 minutes under current rules; know the whole story (every member can speak to the full case); speak to the audience in plain language as if to a jury/executive; lead with the answer, then back it up with evidence; be honest about uncertainty; keep visuals simple (a clean timeline beats a wall of screenshots); rehearse questions as opposing counsel would ask; look and act professional.


**Do this week — CIRCUS:**
- [ ] Work one forensics question from a practice image, or turn a past practice investigation into a written incident timeline.

## How CyberPatriot practice images actually work — Deep Dive
Built from Shaamad's own analysis of 57 practice-image answer keys (29 Linux + 31 Windows images; 62 key PNGs + 20 PDFs OCR'd, 166 text answers, 161 forensics-question files). **Caveat:** counts blend key content + README boilerplate, so treat the ordering as the signal, not the exact numbers. The images live in the practice-images spreadsheet next to cypat.guide, and this is the same hardening muscle CCDC uses.

### The scoring engine (aeacus-style)
- Positive checks (vuln fixed / forensics answer written to a file on the Desktop) plus PENALTY checks with negative points: deleting a legitimate user = −10 each · deleting a critical service account = −1000 · stopping a critical service = −10.
- Legit-user lists in the keys are LONG — "remove unauthorized users" is only rewarded for the seeded rogues. The engine scores restraint.
- Check types: file-contains-regex · command-output · user-in-group · program-installed-not · permission-is.
- A fix only registers when the artifact itself looks right to a scanner — fix the file/config/permission itself.

### Linux vulnerabilities, ranked by mentions (29 Linux images)
| Rank | Class | Mentions |
|---|---|---|
| 1 | Firewall rules, incl. attacker-added ALLOW rules | 40 |
| 2 | Hidden/rogue/test users | 35 |
| 3 | Docker/podman abuse: docker group members, privileged containers, socket mounts | 14 |
| 4 | Attack tools left installed: wireshark, john, hydra, steghide, nmap | 14 |
| 5 | MySQL/MariaDB: anonymous users, remote root, bad grants | 13 |
| 6 | Netcat-style backdoors: renamed binaries, .bashrc listeners | 11 |
| 7 | Insecure services running: telnet, ftp, tftp, xinetd | 10 |
| 8 | SUID abuse | 8 |
| 9 | Password policy: pam pwquality/pwhistory/minlen | 8 |
| 10 | Forensics CVE-knowledge questions | 7 |
| 11–13 | Cron persistence (6) · sshd config holes — root login, empty passwords, extra listening ports (6) · systemd persistence (6) | 6 each |
| 14–16 | Samba guest/masks (5) · shadow file perms (5) · base64-obfuscated reverse shells (5) | 5 each |
| 17–20 | sudoers NOPASSWD drops (5) · pending updates (4) · SSH-key backdoors in authorized_keys (4) · webshells/PHP (4) | 4–5 |
| rare | UID-0 duplicate accounts (2) · polkit (1) · /etc/ld.so.preload process hiding (1) · PHP hardening flags (1) | — |

### Windows vulnerabilities, ranked by mentions (31 Windows images)
| Rank | Class | Mentions |
|---|---|---|
| 1 | Audit/logging configuration gutted | 29 |
| 2 | Prohibited files/software/media in system dirs (games, media, junk on Desktops/ProgramData/System32) | 27 |
| 3 | SMB share permissions, incl. Everyone-granted shares | 24 |
| 4 | RDP hardening (NLA, security layer, drive redirection) | 16 |
| 5 | Weak password policy (min length 0, no history, no complexity) | 12 |
| 6 | Guest account enabled | 10 |
| 7 | Malicious services (odd ImagePath: user-writable paths, \Temp, \Users, renamed) | 8 |
| 8 | Attacker-added firewall ALLOW rules | 8 |
| 9 | Hidden/extra local users (incl. registry ProfileList orphans) | 7 |
| 10 | Sticky-keys backdoors: sethc/utilman binary swaps + IFEO Debugger values | 5 |
| 11 | Scheduled tasks (non-Microsoft, encoded PowerShell or http actions) | 4 |
| 12 | AutoLogon / autostart Run keys | 2 (likely undercounted — check anyway) |
| rare | Startup-folder items (1) · rogue local admins (1) · LmCompatibilityLevel/NTLMv1 allowed (in keys) · PowerShell ConsoleHost_history credential leaks (in keys) | — |

### Linux detection one-liners
- Hidden users: `awk -F: '$1 ~ /^\./ || $1 ~ /\.\./' /etc/passwd` — plus baseline diff; the seeded names look almost normal
- rc-file implants: `grep -rlE '/dev/tcp|nc -e|curl.*|sh' /etc/profile* /etc/bash.bashrc /root/.bashrc /home/*/.bashrc`
- SUID oddballs: `find / -xdev -perm /6000 -type f` minus a whitelist
- Empty passwords: `awk -F: '($2==""){print $1}' /etc/shadow`
- PAM bypasses: `grep -r pam_permit /etc/pam.d/` + hash-check pam_deny.so (trojaned module class)
- ld.so.preload hiding: `[ -s /etc/ld.so.preload ]`
- World-writable web configs: `find /etc/nginx /srv/www /etc/apache2 -perm /022`
- Container abuse: `podman ps -a`, `getent group docker`, `~/.docker/config.json`
- systemd persistence: `systemctl list-timers --all`; cat units in both /etc/systemd/system AND /usr/lib/systemd/system
- xattr hiding spots: `getfattr -R -m 'user.' -d /etc /root /home`

### Windows detection one-liners
- Audit: `auditpol /get /category:*`
- Shares: `net share` + `Get-SmbShareAccess -Name <s>`
- Password policy: `net accounts`
- IFEO hijack: Debugger value under `HKLM:\...\Image File Execution Options\sethc.exe` (and utilman)
- Tasks: `Get-ScheduledTask | ? Author -notmatch Microsoft`
- Rogue services: ImagePath running from Temp/Users/ProgramData
- NTLM: LmCompatibilityLevel in registry (fix = 5, NTLMv2 only)

### Concrete seeded examples (from actual keys)
- PermitRootLogin yes in sshd_config (multiple images) → fix is set no
- PermitRootLogin without-password + /root/.ssh/authorized_keys — a known seeded pair; keys dropped in /home/*/.ssh too
- ld.so.preload + libprocesshider (Mr. Robot image) — process hiding via preload
- Root's .bashrc alias implant — one image runs a "train" on screen when root executes ls (check rc files for joyride/aliases — the implant IS the finding)
- Hidden users with almost-normal names: sierra, mkbutsuj-
- World-writable nginx.conf / Apache config dirs, scored by name
- Prohibited software john/nmap explicitly listed as removable (Aperture Science)
- LmCompatibilityLevel registry value (Aperture Windows)
- .bashrc + git-history forensics (Hollow Knight — forensics answers recoverable from files/git history)

### Forensics questions — the shapes (161 FQ files)
- CVE identification + disclosure dates + researcher names
- JWT/token decoding
- Auth-log brute-force analysis: attribute the attacking IP, often cross-referenced against a database/file in the image
- Webshell parameter extraction (read the shell's source, name its params)
- Base64-obfuscated callback destinations (decode → C2 address)
- Git-history secret recovery (git log / git show on a repo left in the image)
- Plain flag-in-file hunts

Tools the questions assume you have ready: CyberChef, jwt.io, the log-frequency one-liner (`grep "Failed password" auth.log | awk '{print $NF}' | sort | uniq -c | sort -rn | head`), 7-Zip, gpg.

### Answer-file + penalty lessons (directly from the keys)
- Forensics answers get written to a file on the Desktop in a fixed format (ANSWER1: ...) — match the requested syntax EXACTLY (case, separators). Many allow one attempt.
- Deleting legit users = negative points; when unsure, disable, don't delete — it still scores.
- Stopping critical services = negative points — before removing anything service-shaped, check it against the image's critical-service list.
- "Program-installed-not" checks mean removing attack tools scores points, but only when the tool isn't a scored dependency.

**CYOTEE note:** CYOTEE (https://github.com/CenterForSecureAndDependableSystems/CYOTEE/tree/master) is a good lab-exercises repo, but the CyberPatriot practice images already cover this ground — use CYOTEE as a supplement, not a replacement.

## Threat Models — Threat Intelligence Frameworks
Three frameworks that stack: the Kill Chain tells you WHERE in time an intrusion is; ATT&CK tells you exactly WHICH behavior/technique to detect there; the Diamond Model tells you WHO is involved and how adversary, capability, infrastructure and victim relate, so you can pivot.

### Diamond Model of Intrusion Analysis
- Caltagirone, Pendergast and Betz, 2013. Every intrusion event has four features — adversary, capability, infrastructure, victim — arranged as a diamond, with relationships/edges between them.
- Analysts pivot across edges to find more capabilities, infrastructure and victims, and chain events into activity threads / campaigns.
- Original paper: https://securityandtechnology.org/wp-content/uploads/2020/07/diamond.pdf

### MITRE ATT&CK
- https://attack.mitre.org/ — knowledge base of adversary behavior based on real-world observations.
- Tactics = why (adversary's goal) · Techniques = how · Sub-techniques = more specific behavior · Procedures = specific in-the-wild implementations.
- Domains: Enterprise, Mobile, ICS. Enterprise matrix: https://attack.mitre.org/matrices/enterprise/

### Cyber Kill Chain
- Lockheed Martin (Hutchins, Cloppert and Amin, 2011). Seven phases: Reconnaissance → Weaponization → Delivery → Exploitation → Installation → Command and Control → Actions on Objectives.
- Attacker must complete every phase; defender only has to break one. Defensive courses of action: detect, deny, disrupt, degrade, deceive, destroy.

### Using them in competition
- Map a red-team action to ATT&CK during CCDC/CyberForce triage and incident reports — name the tactic and technique, not just the IP you blocked.
- Use the Diamond Model to pivot from one IOC to the rest of the campaign: capability, other victims, the adversary's infrastructure.
- Use the Kill Chain to decide where to break the attack earliest — killing delivery is cheaper than cleaning up actions on objectives.
- Layer them in writeups: Kill Chain for the timeline, ATT&CK for the behaviors, Diamond for the relationships.

## Lab Library
BreachLab [Beginner] (free to start — https://breachlab.org/ · tracks: https://breachlab.org/tracks — 325 levels, 6 tracks: Ghost — 40, Easy–Hard — Linux & shell fundamentals · Phantom — 40, Easy–Hard — Post-exploitation, containers & cloud · Specter — 22, Medium–Insane — Recon & initial access · Mirage — 53, Easy–Insane — Web app exploitation · Sentinel — 56, Easy–Hard — Blue team, SOC & DFIR · Wraith — 114, Easy–Insane — Active Directory · Planned: Oracle — AI / LLM attacks · Nexus — CI/CD attacks) · MiniHack [Beginner] (free) · WRCCDC Archive [Advanced] (free) · UC Irvine CCDC Bootcamp [Beginner] (free, very extensive and worth doing — https://drive.google.com/drive/folders/1vxvuqwHb7-5-OxNGUOANXyeEsf_eM2zd) · CyberPatriot/cypat.guide [Beginner] (free) + practice-images spreadsheet (https://docs.google.com/spreadsheets/d/1cdVHtk4w5JDJCYy-EO2_ycr0ZqMgUyjFOVDn5Y8eGVw/edit?gid=735920429#gid=735920429 — CyberPatriot practice images for Windows and Linux, plus Cisco Packet Tracer labs toward the CCNA) · Evan's Lab [Beginner] — full homelab build: build a whole small-business network yourself, then secure it — pfSense at the edge, Windows Server domain controllers, Windows clients, and Linux boxes running WordPress, MySQL, SMB, and SFTP (free — https://adaptable-april-ff0.notion.site/actually-doing-evan-s-lab-a44ac1a906a74b5abd0b72062454da6c; the exact commands for every step are in the Notion walkthrough — this guide doesn't reproduce them) · GOAD [Advanced] (free) · BadBlood [Advanced] (free — AD lab filler by Secframe / David Rowe, https://github.com/davidprowe/BadBlood · guide: https://www.secframe.com/badblood — fills a domain with an OU structure and ~2,500 users / 500 groups / 100 computers by default, LAPS schema, random ACLs, different every run; run ./badblood/invoke-badblood.ps1 as Domain Admin + Schema Admin) · Hack The Box [Advanced] (freemium) · TryHackMe [Beginner] (freemium) · PortSwigger Academy [Advanced] (free) · VulnHub [Intermediate] (free) · Ludus [Advanced] (free/OSS) · DetectionLab [Intermediate] (free) · CYOTEE [Intermediate] (free — good lab-exercises repo from the Center for Secure and Dependable Systems / CYTEE project, https://github.com/CenterForSecureAndDependableSystems/CYOTEE/tree/master, folders CYOTEE_Code, LaboratoryExercises, Temp, README; but the CyberPatriot practice images already cover this ground — supplement, not a replacement) · GRFICSv3 [Intermediate] (free/OSS) · OTForge [Intermediate] (free/OSS) · FAU Proxmox [Intermediate] (https://github.com/caol777/Club-proxmox-server) · OffSec PG Play [Intermediate] (free tier) · SadServers [Intermediate] · MetaCTF [Beginner]

### CTFs to play — the consolidated list
Every CTF resource in this guide, in one place. Each competition track above maps the ones that fit its game — this is the full shelf. New to CTFs entirely? Read CTF101 first, then start playing.

- [picoCTF](https://play.picoctf.org/) **[Beginner]** — The best beginner CTF platform — always open.
- [MetaCTF](https://metactf.com/) **[Beginner]** — CTF events and practice challenges, beginner through advanced.
- [CTF101](https://ctf101.org/) **[Beginner]** — The how-to-play guide: what CTF categories mean and how to approach them.
- [Hack The Box Starting Point](https://app.hackthebox.com/starting-point) **[Beginner]** — Free guided intro machines — first footholds and privilege escalation.
- [TryHackMe](https://tryhackme.com/) **[Beginner]** — Guided rooms and paths — the best beginner on-ramp, with CTF-style rooms throughout.
- [pwn.college](https://pwn.college/) **[Advanced]** — Linux, exploitation, and CTF prep at depth.

### Build your AD lab — the workflow around BadBlood
An empty domain controller teaches almost nothing about enumeration — there's nothing to enumerate. BadBlood is what makes GOAD / a home DC feel like a real enterprise, which is exactly what CCDC and CPTC AD paths need. The flow, using only tools already in this guide:

1. **Start with a domain controller** — GOAD, or the Windows Server 2022 DC from Evan's Lab / your own Server 2022 DC.
2. **Populate it with BadBlood** (https://github.com/davidprowe/BadBlood · guide: https://www.secframe.com/badblood) — run `./badblood/invoke-badblood.ps1` as Domain Admin + Schema Admin. Defaults ~2,500 users, 500 groups, 100 computers (editable in the script); it also installs the LAPS schema, creates the OU structure, users, groups, computers, and random ACLs. Every run produces different results — snapshot first so you can re-roll.
3. **Practice on the populated domain** with tools already in this guide: BloodHound CE collection and attack-path analysis, SharpHound, Kerberoasting / AS-REP roasting, and password spraying discipline (one password at a time, respect lockouts).
4. **Grind attack paths** on BreachLab — Wraith — 114 levels, Easy–Insane — Active Directory — then find the same paths in your own populated domain in BloodHound. Defenders: harden the populated domain CCDC-style and watch which attack paths disappear.


### How to run a practice image (in the Lab Library)
The CyberPatriot practice images live in the [practice-images spreadsheet](https://docs.google.com/spreadsheets/d/1cdVHtk4w5JDJCYy-EO2_ycr0ZqMgUyjFOVDn5Y8eGVw/edit?gid=735920429#gid=735920429) — CyberPatriot practice images for Windows and Linux, plus Cisco Packet Tracer labs to work toward your CCNA. Pair them with [cypat.guide](https://cypat.guide/).

1. Download the zip for the image you want from the spreadsheet.
2. Unzip it and find the .vmx/.ova file.
3. Open/import it in VMware Workstation Pro — it imports straight in, ready to power on.
4. Harden it start-to-finish with cypat.guide open, and write up what you fixed.
5. Before you start, read "How CyberPatriot practice images actually work" above — what the scoring engine checks, what it penalizes, and which vulnerability classes show up most.

VMware downloads (Fusion for Mac, Workstation Pro for Windows/Linux): https://drive.google.com/drive/folders/1Lf7qnJSXf9q1KHE8IzPvySEZRyUHutfL

UC Irvine CCDC Bootcamp (also in Start Here and the CCDC track): https://drive.google.com/drive/folders/1vxvuqwHb7-5-OxNGUOANXyeEsf_eM2zd

## Competition-Day Playbook (Blue Team)
**First hour:** passwords first → hunt persistence before hardening → snapshot/backup configs → confirm scored services are up → writer starts the inject log.
**All day:** don't break services with generic hardening → automate repeatable baselines → file IR reports as you go → communicate like it's scored (it is) → own mistakes fast.

## Lock-In Toolkit
- **Jobs:** [JobRight](https://jobright.ai/tools/ai-job-apply) — match, tailor, autofill; you review and submit.
- **Portfolio:** [shaamad.space](https://shaamad.space/) — the model for your own writeup site.
- **Resume:** one page; every bullet a lab/comp/project with a measurable outcome; GitHub + writeups linked at top; tailor per posting.
- **Template — Jake's Resume on Overleaf:** https://www.overleaf.com/latex/templates/jakes-resume/syzfjbzwjncs — free LaTeX template by Jake Gutierrez (based on sb2nov/resume, MIT license). Open the template, copy it into your own Overleaf project, edit the LaTeX in your browser, compile to a clean one-page ATS-friendly PDF — no local LaTeX install needed.
- **Reference — Shaamad's resume:** Built in that same Jake's format — and it's the resume that got him interviews at **Microsoft, CrowdStrike, and Sandia National Laboratories**. What makes it work:
  1. **Everything is quantified** — Proxmox/Packer golden-image build time cut **90 → 15 min (~80%)**; a BloodHound CE pipeline across **9 domains** and **216k+ objects**; **7k+** SentinelOne/Microsoft Identity alerts triaged with **16 critical incidents escalated**; **5 detection rules** tuned, cutting SOC false positives **30%**; hardening automation that cut setup time **90% (50m → 5m)** while holding SSH/DNS/SMB/FTP/Apache/Jenkins/MariaDB at **80–100% uptime** under live attack.
  2. **Real roles, stacked** — three concurrent positions (Red Team Tooling Contractor at NCAE CyberGames, Cyber Command Center Intern at NextEra Energy/FPL, Security Analyst Intern / Shift Lead at Arete Incident Response) plus club president: **40+ members, 300+ on Discord, 3+ industry sponsors**.
  3. **Projects with real stacks** — FAU Cyber Range (Proxmox, pfSense, Authentik, Ludus, Ansible), a cloud security lab (AWS, Terraform, Splunk, Nessus), a GOAD homelab (**3 domains, 2 forests, 5 Windows Server hosts**).
  4. **Placements, not just participation** — Competitions with placements, not just participation — **1st at UCF Horse Plinko, 4th CPTC Southeast Regional, 5th NCAE CyberGames, 15th/45 SECCDC Qualifiers**.
  5. **A header that networks for him** — The header does the networking for him: email, LinkedIn, GitHub, and his shaamad.space blog, with clearance (Secret) and certs up top where a screener sees them first.
- **Resume help:** send your resume to the #resume-help channel in the FAU Discord for review.
- **Interviews:** only list what you can whiteboard; three STAR stories (defense save, failure debugged, team conflict resolved); narrate methodology + business impact.
- **Networking:** attend speakers/comps even as a spectator; follow up in 24h with one specific thing learned.
- **Infra projects:** rebuild the club Proxmox range → deploy a Ludus AD range → stand up GOAD and defend it → DetectionLab for logging.
- **AI (Claude):** explain, quiz, draft-review, generate practice injects — verify everything in your lab.
- **Discords to join** (the club's list, kept in the #friends channel of the FAU Discord): 2600 Boca chapter — https://discord.com/invite/f32weJ7SKe · SFISSA Discord — https://discord.com/invite/8ygsvexF8h · Hack Miami Discord — https://discord.gg/xcWShg3mKD · CyberPatriot — https://discord.gg/7r8NxXk · CCDC — https://discord.gg/ccdc · https://discord.gg/m7z56KVGEg · Cal Poly ("love the guys") — https://discord.gg/Na5PGfp · Cyber UCI ("goated bootcamp") — https://discord.gg/6j8JUxUPtT · Hack UCF ("Goat UCF!") — https://discord.gg/hackucf. Also noted in the #friends list, as written: "(Unofficial Cyberpatriot server. They made the cypat guide)" — the practice images themselves are collected in the practice-images spreadsheet: https://docs.google.com/spreadsheets/d/1cdVHtk4w5JDJCYy-EO2_ycr0ZqMgUyjFOVDn5Y8eGVw/edit?gid=735920429#gid=735920429 Still no public invite for NCAE, CPTC, or CyberForce — those give access to registered teams. NCAE: account + regional coordinator. CPTC: cp.tc/support. CyberForce: invite with registration.

## Why Writeups Matter
Within a week of any comp or hard lab, publish: the environment, what you did, what broke, what you'd do first next time. Writeups become runbooks, portfolios, and interview stories.
Key reads: NECCDC 2026 runbooks (https://www.alexchmiel.com/projects/ccdc-runbooks/) · CPP 2022 Nationals (https://sourque.com/blog/ccdc/) · UVA 2018 (https://zdresearch.com/national-ccdc-writeup/) · 400 Days (https://gabrielfok.us/competition/400-Days) · Captain journey (https://4rji.com/ccdc-journey)

## Open Questions
1. Discord invites are the club's own #friends list (includes CCDC and CyberPatriot); NCAE, CPTC, and CyberForce still have no public invite.
2. CCDC 2027 operator transition unconfirmed (single source).
3. Current-year dates unverified for 2027 CCDC, 2026 CyberForce, CPTC 2026–27.
4. CyberForce scoring weights from 2018 are outdated by design.
5. No CyberForce-specific cheat sheet; no full NCAE technical AARs found.

*Version: Nov 27, 2026. Propose changes in #study-sessions.*
