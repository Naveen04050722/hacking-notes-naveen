# Hacking Notes Naveen

### Offensive Security | CTF Research | Active Directory | Privilege Escalation | Purple Team

**Reconnaissance → Exploitation → Privilege Escalation → Detection → Reporting**

A practical cybersecurity knowledge base documenting hands-on security research, Capture The Flag (CTF) machine walkthroughs, Active Directory exercises, Linux and Windows privilege escalation, web application security, and defensive detection opportunities.

<p align="center">
  <a href="https://naveen04050722.github.io/hacking-notes-naveen/">Live Hacking Notes</a> •
  <a href="https://naveen04050722.github.io/sample/">Portfolio</a> •
  <a href="https://naveen04050722.github.io/VAPT-Assessment-Lab/">VAPT Assessment</a> •
  <a href="https://github.com/Naveen04050722">GitHub</a>
</p>

---

## `$ whoami`

I am **Nallabothula Naveen Babu**, a cybersecurity enthusiast focused on Security Operations, Vulnerability Assessment and Penetration Testing (VAPT), and offensive security research.

This repository serves as my technical knowledge base, where I document practical security exercises, CTF investigations, exploitation techniques, privilege escalation paths, and defensive security observations.

My approach follows a Purple Team mindset:

- Understand how vulnerabilities are discovered and exploited.
- Document the technical steps and evidence behind each finding.
- Identify opportunities for monitoring and detection.
- Connect offensive techniques with defensive security controls.
- Improve security through remediation and lessons learned.

## Main Areas of Documentation

| Area | Description |
|---|---|
| CTF Writeups | Machine reconnaissance, enumeration, exploitation, and privilege escalation |
| Linux Privilege Escalation | SUID binaries, sudo permissions, misconfigurations, and privilege boundaries |
| Windows Security | Windows enumeration, exploitation concepts, and privilege escalation |
| Active Directory | Authentication, Kerberos concepts, password spraying, and domain security exercises |
| Web Application Security | Authentication weaknesses, access control, injection, and web vulnerabilities |
| Network Security | Port scanning, service enumeration, and network investigation |
| Detection Opportunities | Mapping offensive techniques to defensive monitoring and logging |
| Security Resources | Commands, cheat sheets, tools, and practical references |

---

## Repository Architecture

```text
hacking-notes-naveen/
│
├── index.html
├── styles.css
│
├── writeups/
│   ├── _template.html
│   ├── atom.html
│   ├── breeze.html
│   ├── grunt.html
│   ├── kwibi.html
│   ├── prison.html
│   ├── shinchan.html
│   ├── snuggle.html
│   ├── tussle.html
│   └── shiro-machine-name-unconfirmed.html
│
├── cheat-sheets/
├── active-directory/
├── privesc/
├── ports-and-services/
├── hacking-wifi/
├── useful-resources/
│
└── evidence/
    └── screenshots/
```

*The structure above describes the intended repository organization. Some folders and files may be expanded as documentation grows.*

---

## Documented CTF Machines

The following table summarizes the documented machine investigations and their primary learning areas.

| Machine | Platform / OS | Key Learning Area |
|---|---|---|
| [Atom](writeups/atom.html) | Windows | MS08-067 NetAPI vulnerability → SYSTEM |
| [Breeze](writeups/breeze.html) | Debian Linux | eXtplorer authentication bypass → harry |
| [Grunt](writeups/grunt.html) | Ubuntu Linux | Basic Authentication → SSH key reuse → sudo Nmap |
| [Kwibi](writeups/kwibi.html) | Linux | Log exposure → PHP web shell → root |
| [Prison](writeups/prison.html) | Linux | SMB enumeration → steghide → MySQL hash → SUID wget |
| [Shinchan](writeups/shinchan.html) | Debian Linux | Source-port investigation → SSH → root |
| [Snuggle](writeups/snuggle.html) | Ubuntu Linux | sudo sed → John the Ripper → LXD → root |
| [Tussle](writeups/tussle.html) | Debian Linux | JavaScript secret discovery → sudo privileges → root |
| [Shiro](writeups/shiro-machine-name-unconfirmed.html) | Windows | PHP remote-code-execution research notes — work in progress |

**Evidence and disclosure:** Selected evidence screenshots are stored in `evidence/screenshots/`; the full evidence set is available on request. Flags and credentials are redacted.

Each machine page provides its own technical context, investigation process, and available supporting evidence. Attack paths are documented for educational purposes and should be interpreted in the context of the individual lab.

---

## Standard Writeup Methodology

Each machine investigation follows a repeatable methodology to keep the documentation structured, understandable, and technically useful.

| Phase | Activities |
|---|---|
| 01. Reconnaissance | Identify the target, network exposure, and available services |
| 02. Enumeration | Investigate open ports, service versions, directories, and application behavior |
| 03. Initial Access | Analyze vulnerabilities, authentication weaknesses, and possible entry points |
| 04. Privilege Escalation | Identify misconfigurations and privilege escalation opportunities |
| 05. Evidence Collection | Record commands, outputs, screenshots, and relevant observations |
| 06. Detection Opportunities | Identify logs, events, and behaviors that defenders could monitor |
| 07. Remediation | Recommend configuration changes, patches, and security controls |
| 08. Lessons Learned | Summarize technical findings and key takeaways |

---

## Purple Team Perspective

Offensive security research is more valuable when it also improves defensive security.

For selected exercises, I document how an offensive technique could be identified through endpoint telemetry, authentication logs, network monitoring, and SIEM correlation.

This creates a connection between penetration testing and Security Operations Center (SOC) workflows.

### Offensive Techniques → Defensive Detection Mapping

| Offensive Technique | Defensive Monitoring Opportunity |
|---|---|
| SUID binary abuse | Monitor unusual execution of SUID binaries and privilege changes |
| Windows token impersonation | Investigate suspicious token privileges and process activity |
| SQL Injection | Review web server logs, application errors, and database query anomalies |
| MS17-010 exposure | Monitor SMB activity and investigate vulnerable systems |
| Password spraying | Correlate repeated authentication failures across multiple accounts |
| Kerberos attacks | Monitor unusual Kerberos ticket requests and authentication patterns |
| Network tunnelling | Investigate unexpected network connections and unusual traffic patterns |

These detection concepts are mapped from the offensive work documented above. Wazuh rules 100100/100101 and the Splunk SPL query in the SOC Home Lab are implemented and tested; the remaining techniques are documented as defensive monitoring opportunities.

Related project: [Enterprise SOC Home Lab](https://github.com/Naveen04050722/enterprise-soc-home-lab)

---

## Active Directory Security

This repository also documents practical Active Directory security exercises and related Windows domain concepts.

Topics include:

- Active Directory enumeration fundamentals.
- Kerberos authentication concepts.
- Password spraying assessment.
- Kerberoasting concepts.
- PowerShell Remoting.
- Windows privilege and token impersonation concepts.
- Domain security misconfigurations.
- Defensive monitoring opportunities for authentication activity.

The objective is to understand common Active Directory attack paths and identify the corresponding defensive controls.

---

## Tools and Technologies

Tools are used in the context of lab exercises, security assessments, network investigation, and defensive analysis.

| Category | Tools | Application |
|---|---|---|
| Operating Systems | Kali Linux, Ubuntu, Windows | Security testing and administration |
| Network Reconnaissance | Nmap | Port scanning and service enumeration |
| Web Security | Burp Suite, OWASP ZAP | Web application testing |
| Vulnerability Assessment | Nessus | Vulnerability identification and assessment |
| Network Analysis | Wireshark | Packet inspection and traffic analysis |
| Directory Enumeration | Gobuster, Dirsearch | Web content discovery |
| Exploitation Framework | Metasploit | Authorized lab exploitation |
| Password Auditing | John the Ripper, Kerbrute | Password and authentication security exercises |
| Windows Security | PowerShell, Sysmon | Windows investigation and telemetry |
| Linux Security | Bash, iptables | System administration and network controls |
| Programming | Python, Bash, PowerShell | Automation and security scripting |
| SIEM / Detection | Wazuh, Splunk | Log analysis and defensive monitoring |

---

## Related SOC and VAPT Projects

My offensive security notes are part of a broader cybersecurity portfolio.

| Project | Focus | Link |
|---|---|---|
| Enterprise SOC Home Lab | Wazuh, Splunk, Sysmon, alert triage, and incident investigations | [View Repository](https://github.com/Naveen04050722/enterprise-soc-home-lab) |
| VAPT Assessment Lab | Vulnerability assessment, technical findings, evidence, and remediation | [View Report](https://naveen04050722.github.io/VAPT-Assessment-Lab/) |
| Cybersecurity Portfolio | Professional profile, skills, and project overview | [View Portfolio](https://naveen04050722.github.io/sample/) |

---

## Run the Website Locally

You can view the documentation website locally using Python's built-in HTTP server.

**1. Clone the repository**

```bash
git clone https://github.com/Naveen04050722/hacking-notes-naveen.git
```

**2. Navigate into the project**

```bash
cd hacking-notes-naveen
```

**3. Start the local web server**

```bash
python3 -m http.server 8000
```

**4. Open the website**

```text
http://127.0.0.1:8000
```

---

## GitHub Pages Deployment

The website is hosted using GitHub Pages.

To publish updates:

1. Make the required changes to the HTML, CSS, or documentation files.
2. Verify internal links and image paths.
3. Test the website locally.
4. Commit and push the changes to the configured publishing branch.
5. Verify the updated website using the live GitHub Pages URL.

**Live Website:**  
https://naveen04050722.github.io/hacking-notes-naveen/

---

## Responsible Security Research

All security testing and exploitation activities documented in this repository are intended for:

- Authorized cybersecurity laboratories.
- Educational CTF environments.
- Controlled penetration-testing exercises.
- Defensive security research and learning.

No unauthorized systems are intended to be targeted.

Sensitive information, including credentials and flags, is redacted from public documentation. Findings should distinguish between confirmed observations, tested techniques, and theoretical attack or detection opportunities.

The purpose of this repository is to support responsible security learning and improve understanding of both offensive and defensive cybersecurity.

---

## Connect

**Nallabothula Naveen Babu**  
Cybersecurity Analyst | SOC Analyst | Junior Penetration Tester

- **GitHub:** https://github.com/Naveen04050722
- **Portfolio:** https://naveen04050722.github.io/sample/
- **Hacking Notes:** https://naveen04050722.github.io/hacking-notes-naveen/
- **VAPT Assessment:** https://naveen04050722.github.io/VAPT-Assessment-Lab/

---

*Understand the attack. Identify the weakness. Engineer the detection. Strengthen the defense.*
