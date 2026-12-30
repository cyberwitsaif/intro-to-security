# Intro to Security — Free 1-Month Cybersecurity Program · Cyberwithsaif

**Cyberwithsaif** · @cyberwithsaif · DM **SOC** to enquire
**FREE program.** No fee. Learn from extremely scratch to intermediate in 30 days.

**Start: Monday 4 January 2027 → Tuesday 2 February 2027** (30 days)
> Note: 5 Jan 2027 is a Tuesday, so the Monday start is 4 Jan.

## Who this is for
Absolute beginners, students, IT/network switchers, SOC aspirants. No prior cybersecurity needed. Simple English. One topic a day, one practical a day.

## How each day runs (regular posts)
- **12:30pm IST** — detailed infographic carousel (concept + diagram + mini-task)
- **2:30pm IST** — presenter video (hook + teaching + practical demo) when recording is ready
- **7:30pm IST** — quiz Stories (Q1 from today's topic, Q2 from news/protection)
- **8:30pm IST** — GitHub lab updated (hands-on, answers explained)
- Hook rule: first line is a question/shock/stat a non-technical person understands; teaching underneath is technical and honest. Save/share prompt + comment question + DM SOC close on every post.

## Mapping with existing Cyber Fundamentals (no duplication)
- Day 1 IP Address already posted 30 Dec 2026; Day 2 DNS lab already live on GitHub. In this 1-month run they are **re-taught as Day 1–2 with the lab pack** (learners who missed December join cleanly); existing posts/labs are linked, not duplicated.
- Days 3–7 = existing Week 1 networking sequence (DHCP, Ports, TCP/UDP, HTTP/HTTPS, VPN).
- Days 8–14 = existing Week 2 systems, expanded into full Microsoft Windows + Linux + AD.
- Days 15–21 = NEW web applications + Wi-Fi + pfSense firewall (user-requested); existing malware week moves into Days 22–23 + woven examples, so nothing is lost.
- Days 22–30 = existing Week 4 SOC core (SIEM, triage, IOC/IOA, IR, DFIR, threat intel, roadmap) + AI attacks + capstone + final roadmap. 30 days vs old 28: +capstone, +final.

## Week 1 — Basics + Networking (extremely scratch)

| Day | Date (2027) | Hook title | Concept | Practical / lab | Instagram format | GitHub lab | Outcome |
|---|---|---|---|---|---|---|---|
| 1 | Mon 04 Jan | **Your laptop has a secret address** | IP address: private vs public, NAT | ipconfig/ip a, find private IP, ping gateway | Infographic + video + quiz | `day-01` (placeholder) | Explain NAT in one line |
| 2 | Tue 05 Jan | **Google has a phonebook — hackers poison it** | DNS records A/MX/TXT, resolver | nslookup/dig 3 domains, compare resolvers | Infographic + video + quiz | `day-02` (placeholder) | Read DNS answer, spot lookalike |
| 3 | Wed 06 Jan | **Who gave your phone an IP at 2am?** | DHCP DORA, lease, rogue DHCP idea | ipconfig /all lease, router DHCP table (own lab) | Infographic + quiz | `day-03` (placeholder) | Trace DORA |
| 4 | Thu 07 Jan | **65,535 doors on your computer** | Ports, services, listening vs open | netstat/ss, map 22/80/443/3389 | Video + infographic | `day-04` (placeholder) | Name service by port |
| 5 | Fri 08 Jan | **TCP knocks. UDP just throws.** | TCP handshake vs UDP, reliability | Wireshark capture own ping/HTTP in lab | Infographic + quiz | `day-05` (placeholder) | Choose TCP/UDP with reason |
| 6 | Sat 09 Jan | **That padlock is lying to you (sometimes)** | HTTP vs HTTPS, TLS, certificates | Browser cert inspect, curl -I own site | Video + infographic | `day-06` (placeholder) | Check cert issuer/expiry |
| 7 | Sun 10 Jan | **Follow one packet: phone to bank** | VPN, routing, packet journey, gateway | tracert/traceroute, draw journey | Infographic + quiz + Week1 recap | `day-07` (placeholder) | Draw packet journey end-to-end |

## Week 2 — Microsoft Windows + Linux

| Day | Date (2027) | Hook title | Concept | Practical / lab | Instagram format | GitHub lab | Outcome |
|---|---|---|---|---|---|---|---|
| 8 | Mon 11 Jan | **Windows remembers everything you did** | Windows Event Viewer, Security/System logs, Event IDs 4624/4625 | Filter failed/success logons in lab VM | Infographic + video | `day-08` (placeholder) | Find logon evidence |
| 9 | Tue 12 Jan | **One command shows who broke in** | Windows users, groups, admin, UAC, least privilege | net user/localgroup in VM, create standard user | Infographic + quiz | `day-09` (placeholder) | Audit admins |
| 10 | Wed 13 Jan | **Processes: spot the impostor** | Processes/services, Task Manager, startup, services.msc | List processes, find parent/child, disable test service | Video + infographic | `day-10` (placeholder) | Spot suspicious process clues |
| 11 | Thu 14 Jan | **Active Directory: the office master key** | AD domain, DC, OU, GPO basics, Kerberos idea | Lab diagram + (optional Server eval) join concept | Infographic + quiz | `day-11` (placeholder) | Explain DC/GPO simply |
| 12 | Fri 15 Jan | **Linux terminal is not scary** | Linux filesystem, ls/cd/cat/grep, permissions rwx | Ubuntu VM: navigate, chmod test file | Video + infographic | `day-12` (placeholder) | Use 10 commands confidently |
| 13 | Sat 16 Jan | **Linux logs tell the truth** | auth.log/syslog, SSH, sudo, journalctl | grep failed SSH in lab log sample | Infographic + quiz | `day-13` (placeholder) | Find brute-force pattern |
| 14 | Sun 17 Jan | **Hashing vs encryption — stop mixing them** | Hash, salt, encryption, keys, HTTPS link | sha256sum file, change 1 char compare | Video + Week2 recap quiz | `day-14` (placeholder) | Explain hash vs encrypt |

## Week 3 — Web Applications + Wi-Fi + Firewall

| Day | Date (2027) | Hook title | Concept | Practical / lab | Instagram format | GitHub lab | Outcome |
|---|---|---|---|---|---|---|---|
| 15 | Mon 18 Jan | **A website is just requests and replies** | Web basics: URL, HTTP methods, status codes, cookies/sessions | curl lab site, read headers/status | Infographic + video | `day-15` (placeholder) | Read request/response |
| 16 | Tue 19 Jan | **SQL injection in plain English** | Web vulns intro: SQLi/XSS concept, input trust (defensive) | Own lab app only: identify input fields, parameterised query fix | Infographic + quiz | `day-16` (placeholder) | Explain fix, not exploit others |
| 17 | Wed 20 Jan | **Your browser trusts too easily** | XSS/CSRF/session hijack concepts, MFA, secure cookies | Inspect own cookies flags, enable MFA checklist | Video + infographic | `day-17` (placeholder) | Harden account session |
| 18 | Thu 21 Jan | **Wi-Fi: WPA2 vs WPA3, evil twin** | Wi-Fi security, SSID, evil twin, WPS risk | Audit own router settings checklist | Infographic + quiz | `day-18` (placeholder) | Secure home Wi-Fi |
| 19 | Fri 22 Jan | **Guest Wi-Fi saved the bank** | Segmentation: guest/office/finance zones, firewall zones | Draw segmented lab, pfSense zones plan | Video + infographic | `day-19` (placeholder) | Design 3-zone network |
| 20 | Sat 23 Jan | **pfSense: build your own firewall** | pfSense install, WAN/LAN, rules, NAT, aliases | Install pfSense VM, block test rule, verify logs | Infographic + video + quiz | `day-20` (placeholder) | Write allow/block rule safely |
| 21 | Sun 24 Jan | **Firewall rules: first match wins** | Rule order, least privilege, logging, IDS idea | Reorder lab rules, test ping/web, read logs | Week3 recap + quiz | `day-21` (placeholder) | Debug a blocked flow |

## Week 4 — Malware, SOC, DFIR + Capstone

| Day | Date (2027) | Hook title | Concept | Practical / lab | Instagram format | GitHub lab | Outcome |
|---|---|---|---|---|---|---|---|
| 22 | Mon 25 Jan | **Malware families in 60 seconds** | Virus/worm/trojan/ransomware/phishing, persistence/C2 idea | Classify sample scenarios, EDR clues | Infographic + video | `day-22` (placeholder) | Classify incident type |
| 23 | Tue 26 Jan | **Ransomware: first 15 minutes** | IR steps, isolate, preserve evidence, backups | Tabletop exercise timeline | Infographic + quiz | `day-23` (placeholder) | Run first-response checklist |
| 24 | Wed 27 Jan | **SIEM: where alerts are born** | SIEM, log sources, correlation, use cases | Build log table, write detection idea | Video + infographic | `day-24` (placeholder) | Design one detection |
| 25 | Thu 28 Jan | **Triage like a SOC analyst** | Alert triage, true/false positive, severity, escalation | Triage 5 sample alerts | Infographic + quiz | `day-25` (placeholder) | Write triage note |
| 26 | Fri 29 Jan | **IOC vs IOA — evidence vs behaviour** | Indicators, threat intel, hunting basics | Extract IOCs from sample report | Video + infographic | `day-26` (placeholder) | Separate IOC/IOA |
| 27 | Sat 30 Jan | **DFIR: don't reboot the evidence** | DFIR basics, volatile data, timeline, chain of custody | Build incident timeline from logs | Infographic + quiz | `day-27` (placeholder) | Preserve evidence correctly |
| 28 | Sun 31 Jan | **AI attacks: old weapons, machine speed** | Agentic AI, ARTEX concept, why banks possible, honesty | Map attack stages to controls | Video + infographic | `day-28` (placeholder) | Explain AI force-multiplier |
| 29 | Mon 01 Feb | **Capstone: defend the mini-bank** | Capstone lab: Windows+Ubuntu+pfSense segmentation + logs | Build mini-bank lab, block, detect, report | Live-style video + carousel | `day-29` (placeholder) | Present mini SOC report |
| 30 | Tue 02 Feb | **30 days done: your SOC roadmap** | Career roadmap, portfolio GitHub, interview topics, next month | Polish GitHub labs, self-test 30 questions | Recap carousel + quiz final | `day-30` (placeholder) | Plan next 30 days |

## Lab pack
All practicals run in the free lab pack: VMware Workstation Pro + Windows 11 + Ubuntu 20.04 Server + pfSense firewall. See `lab-pack.md` in the GitHub repo `intro-to-security`. Authorised lab only — never test on systems you do not own or have written permission for.

## Outcomes after 30 days
Networking fluency, Windows/Linux administration basics, web/Wi-Fi security basics, pfSense firewall rules, SOC triage/DFIR thinking, a GitHub portfolio of 30 labs, and a clear next-step roadmap.

DM **SOC** on Instagram @cyberwithsaif to enquire. Free program.
