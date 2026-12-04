# ISFT Cybersecurity Portfolio: Fortinet FCF and the MOVEit Breach Case Study

This repository documents my **ISFT group assignment** at Asia Pacific University of Technology & Innovation (APU), Malaysia (BSc (Hons) Computer Science, Cyber Security). The assignment was a portfolio in two parts. Both parts are described below, and I wrote this README from the assignment report.

| Part | Type | What it covers |
|---|---|---|
| **Part A** | Individual | Complete the **Fortinet Certified Fundamentals (FCF) in Cybersecurity** certification and write a personal reflection |
| **Part B** | Group (team of seven) | A forensic and incident-response case study of a real incident, here the **2023 MOVEit Transfer breach**, linked back to the Fortinet course concepts |

The portfolio shows both sides of the learning: individual knowledge of cybersecurity fundamentals (Part A), then applying that knowledge to a real attack as a team (Part B).

![Attack chain](attack-chain.png)

---

# Part A: Fortinet Certified Fundamentals in Cybersecurity (individual)

I completed the **Fortinet Certified Fundamentals (FCF) in Cybersecurity** certification through the Fortinet Training Institute, finishing the two required courses:

- **Introduction to the Threat Landscape 3.0**
- **Technical Introduction to Cybersecurity 3.0**

| Detail | Value |
|---|---|
| Certification | Fortinet Certified Fundamentals in Cybersecurity |
| Date of achievement | 15 October 2025 |
| Valid until | 15 October 2027 |
| Validation number | 2918380528TH (verifiable on the Fortinet Training Institute certificate page) |

![Fortinet FCF certificate](fortinet-fcf-certificate.png)

### What I learned (reflection summary)

- **Threat landscape:** the main threat types (malware, ransomware, phishing, social engineering and advanced persistent threats) and how attackers keep changing their methods, which makes steady vigilance and good cyber hygiene (strong passwords, updates, spotting suspicious behaviour) necessary.
- **Security technology:** how firewalls, intrusion prevention, encryption, endpoint protection and network security work together as **multi-layered defences**, built on the **CIA triad** (confidentiality, integrity, availability).
- **People and process:** most avoidable breaches still come from human error and low awareness, so training and responsible behaviour matter as much as advanced tools.
- **Personal impact:** I became more careful with my own online habits (for example spotting phishing and protecting personal data) and it motivated me to keep studying and consider a career in cybersecurity.

---

# Part B: MOVEit Transfer Breach (2023), forensic and incident-response case study (group)

A case study of the 2023 mass-exploitation of **Progress MOVEit Transfer** (CVE-2023-34362) by the **CL0P** ransomware group. The team investigated how the attack worked, what a forensic investigator would look for, how the incident maps to **MITRE ATT&CK** and the **Cyber Kill Chain**, and which defences would have reduced the damage, then tied the findings back to the Fortinet FCF concepts from Part A.

> Part B was written collaboratively by the whole team. This repository contains my own write-up of the case study, with the figures redrawn.

**What the group report contains:** executive summary, introduction, background of the case, threat analysis (attack vectors, threat actor, targeted systems, impact, Kill Chain and ATT&CK mapping), security solutions and recommendations, integration of Fortinet concepts, conclusion and references.

---

## 1. Summary

| Item | Detail |
|---|---|
| Target | Progress **MOVEit Transfer**, a managed file transfer (MFT) product used to exchange sensitive files |
| Vulnerability | **CVE-2023-34362**, a critical, unauthenticated **SQL injection** (zero-day at the time) |
| Threat actor | **CL0P** ransomware gang (tracked as **TA505** / FIN11), financially motivated, Russian-speaking |
| Technique | Exploit the public web app, drop the **LEMURLOOT** web shell, steal data, then extort victims (no encryption needed) |
| Start of exploitation | About **27 May 2023** |
| Impact | Data theft at very large scale: hundreds of organisations directly, thousands of secondary victims through suppliers, and potentially tens of millions of individuals (figures as reported in the sources listed below) |
| Victim sectors | Government, education, finance, healthcare, media, energy |

**Main finding:** the breach was not one failure but several at once: an unknown vulnerability in an internet-facing product, very wide use of that product in regulated industries, and little visibility into file-transfer servers. The attackers also chose **data theft and extortion** rather than encryption, so backups alone did not help.

---

## 2. Timeline

![Timeline](timeline.png)

| Date (2023) | Event |
|---|---|
| ~27 May | CL0P starts exploiting CVE-2023-34362 on internet-facing MOVEit servers |
| 31 May | Progress Software publishes an advisory and the first patch |
| 2 Jun | CISA adds the CVE to its Known Exploited Vulnerabilities (KEV) catalog |
| 5 Jun | CL0P publicly claims responsibility; large organisations start disclosing breaches |
| 7 Jun | CISA and FBI publish joint advisory **AA23-158A** with indicators of compromise |
| 9 Jun | A second vulnerability (CVE-2023-35036) is found in a code audit and patched |
| 16 Jun | A third vulnerability (CVE-2023-35708) is disclosed and patched |
| 5 Jul | Progress moves to a service-pack update model and fixes further issues |

---

## 3. How the attack worked

1. **Reconnaissance:** the attackers scanned the internet for exposed MOVEit Transfer web interfaces.
2. **Exploitation:** a specially crafted request to a public endpoint (the `human.aspx` component) injected SQL because user input was not sanitised. No credentials were required. The backend database could be MySQL, Microsoft SQL Server or Azure SQL.
3. **Foothold:** the injection gave access to the database and a path to run commands on the host.
4. **Persistence:** the **LEMURLOOT** web shell (ASP.NET, written in C#) was dropped on the server. It was often named **`human2.aspx`** to blend in with the legitimate `human.aspx`, protected by a hard-coded password sent in an HTTP header.
5. **Discovery:** the shell could list files and read settings such as Azure Blob Storage keys, so cloud-stored files were reachable too.
6. **Exfiltration:** sensitive files were downloaded through the same web shell channel over normal HTTPS.
7. **Extortion:** CL0P listed victims on its leak site and threatened to publish the data unless it was paid.

---

## 4. Threat analysis

### 4.1 Cyber Kill Chain mapping

| Stage | What the adversary did |
|---|---|
| Reconnaissance | Scanned for internet-facing MOVEit Transfer instances |
| Weaponisation | Built the SQLi exploit for the zero-day and the LEMURLOOT web shell |
| Delivery | Sent the exploit and payload as ordinary HTTP/HTTPS requests |
| Exploitation | Ran the crafted SQL query to gain control of the application process |
| Installation | Installed the web shell (often `human2.aspx`) |
| Command and control | Controlled the shell over HTTP/HTTPS with a hard-coded password header |
| Actions on objectives | Exfiltrated files, database content and cloud credentials, then threatened to leak them |

### 4.2 MITRE ATT&CK mapping

| Tactic | ID | Technique | In this incident |
|---|---|---|---|
| Initial Access | [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application | SQL injection in the MOVEit web app |
| Persistence | [T1505.003](https://attack.mitre.org/techniques/T1505/003/) | Server Software Component: Web Shell | LEMURLOOT kept access to the server |
| Discovery | T1619 | Cloud Storage Object Discovery | Retrieved Azure settings and Blob Storage keys |
| Defense Evasion | T1036.005 | Masquerading: Match Legitimate Name or Location | `human2.aspx` imitated `human.aspx` |
| Exfiltration | [T1041](https://attack.mitre.org/techniques/T1041/) | Exfiltration Over C2 Channel | Data downloaded over the web shell channel |

---

## 5. Forensic and incident-response view

What an investigator would examine on a suspected MOVEit server:

| Evidence source | What to look for |
|---|---|
| Web server and application logs | Unusual requests to MOVEit endpoints, SQL errors, requests from unfamiliar IPs |
| File system | Unexpected `.aspx` files in the web root, especially `human2.aspx`, with creation times near the exploitation window |
| Database | Unexpected new or changed accounts, sessions or settings |
| Cloud storage logs | Access with the Azure storage keys outside normal patterns |
| Network telemetry | Large or unusual outbound transfers from the file-transfer server |
| Forensic images | Disk and memory images taken **before** cleaning up, so evidence is preserved |

**Response steps (contain, investigate, eradicate, recover):**

- **Contain:** take the MOVEit web interface offline (the vendor advised disabling HTTP/HTTPS access) and isolate the server from the network.
- **Investigate:** preserve logs and images, find the web shell, work out which files and accounts were touched, and decide what data left.
- **Eradicate:** apply the vendor patches, remove web shells and rogue accounts, rotate every credential and key the server could read (including Azure storage keys).
- **Recover:** restore from verified clean backups, monitor for re-entry, and hold a post-incident review. Notify affected parties and regulators where required.

---

## 6. Recommendations

![Defence in depth](defense-in-depth.png)

**Preventive**
- Automate patching and track vendor advisories for internet-facing software, and run regular vulnerability scans.
- Layer the defences: firewall and web application firewall at the edge, network segmentation around MFT servers, endpoint detection (EDR) with web shell monitoring on the host.
- Apply **Zero Trust** ideas: least privilege, continuous verification and micro-segmentation to limit lateral movement.
- Use threat intelligence feeds and indicators of compromise from CISA/FBI advisories in the SIEM.
- Use secure coding, input validation and web application penetration testing for software built in-house.

**Detective and responsive**
- Keep long log retention and forward logs to a SIEM so a breach can be reconstructed afterwards.
- Prepare a written incident response plan and rehearse it, including forensic imaging and who to call.
- Automate containment where possible (for example SOAR playbooks).

**Supply chain**
- Assess vendors and third parties, because one vulnerable product exposed thousands of downstream organisations.
- Know which of your data lives inside file-transfer tools and encrypt it at rest, so a stolen copy is less useful.

**CIA triad:** encryption and access control protect *confidentiality*; log correlation and file integrity monitoring protect *integrity*; high availability and tested backups protect *availability*.

---

## 7. Lessons learned

1. A single unpatched or unknown flaw in a widely used third-party tool can reach thousands of organisations.
2. Modern extortion groups steal data first. Backups restore systems but do not undo a leak.
3. Specialised infrastructure such as file-transfer servers must be treated as high-risk, internet-facing assets.
4. Forensic readiness (logs, images, a rehearsed plan) decides how quickly a team can answer "what was taken?".
5. Frameworks such as the Kill Chain and ATT&CK turn a news story into controls you can actually test.

---

## 8. Skills practised

`Threat analysis` · `Incident response planning` · `Digital forensics basics` · `MITRE ATT&CK mapping` · `Cyber Kill Chain` · `Vulnerability analysis (SQL injection)` · `Defence-in-depth and Zero Trust` · `Fortinet FCF fundamentals` · `Technical report writing and teamwork`

---

## 9. References

- CISA and FBI, *#StopRansomware: CL0P Ransomware Gang Exploits CVE-2023-34362 MOVEit Vulnerability*, advisory AA23-158A, 7 June 2023: https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-158a
- NIST National Vulnerability Database, CVE-2023-34362: https://nvd.nist.gov/vuln/detail/CVE-2023-34362
- MITRE ATT&CK: [T1190](https://attack.mitre.org/techniques/T1190/), [T1505.003](https://attack.mitre.org/techniques/T1505/003/), [T1041](https://attack.mitre.org/techniques/T1041/)
- Progress Software, MOVEit Transfer critical vulnerability security advisory (CVE-2023-34362), May 2023
- Also consulted in the original report: Rapid7, Akamai, Microsoft Security Response Center, Fortinet (FortiGuard Labs and Security Fabric materials), BleepingComputer, Reuters, BBC News

---

*Educational project. Figures in this repository were drawn for this write-up. Third-party sources remain the property of their owners.*
