![Haris Ali, cybersecurity analyst: security operations, Linux and cloud security](assets/banner.png)

**Open to remote SOC analyst and Linux administrator roles** · Islamabad, Pakistan

[LinkedIn](https://www.linkedin.com/in/harisali-infosec) · [Portfolio](https://haris-ali-cyber-analyst.netlify.app) · [Email](mailto:harisalikhan1218@gmail.com)

## About me

I'm a Security+ certified analyst with nearly three years of experience in IT and security. I also build labs that I test, break and measure, and I'm developing SentinelMind AI, a security operations platform.

## Professional experience

**IT Technician & Security Analyst** · January 2023 to September 2025

- Monitored security events in Splunk and Microsoft Sentinel, and investigated suspicious activity
- Ran vulnerability assessments and hardened servers, endpoints and network devices
- Administered Windows and Linux servers, Active Directory, Group Policy, patching and backups
- Automated routine tasks with PowerShell and Bash

## Hands-on project experience

### Independent labs, 2026

| Lab | What I built | Result |
|---|---|---|
| [**Cloud SOC**](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-01-enterprise-cloud-soc) | Microsoft Sentinel detection for commands run inside Azure VMs, with an automated first response | 6 test incidents raised, and the cause of the duplicate alerts found |
| [**Zero trust and IAM**](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-02-zero-trust-iam) | Azure access to storage and secrets with managed identities instead of passwords | 8 of 8 access tests passed |
| [**AI runtime security**](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-03-ai-runtime-security) | Prompt screening and default-deny control of AI tools | 3 of 4 attacks detected, 8 of 8 policy tests passed |
| [**AI model security**](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-04-ai-model-security) | Attacks on an image classifier, then training to resist them | Accuracy under a fast attack (FGSM) raised from 13.6% to 64.1% |
| [**Cloud security posture**](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-05-cloud-security-posture) | Python scanner with 14 Azure security controls | Pass rate raised from 37% to 97% on my own controls |
| [**Linux fleet security**](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-06-linux-fleet-management) | Hardened Ubuntu servers with access control, auditing and drift repair | 16 of 16 access tests passed |
| [**High-availability Linux**](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-07-high-availability-linux) | HAProxy and two Nginx servers, managed with Ansible | 303 of 303 requests answered during a live upgrade |

Each lab explains the problems I ran into. **[See all labs](https://github.com/Haris-Ali-CybersecurityAnalyst/cybersecurity-labs-portfolio)**, including the ones in progress.

### Guided security labs, 2025

Training exercises in an isolated virtual network, following Certified Cybersecurity Technician (CCT) lab material.

| Project | What I practised | Defensive lesson |
|---|---|---|
| **Network intrusion detection** | Suricata with a custom rule for FTP password guessing, tested with Hydra, and alerts sent to Splunk | Alerts are most useful when they reach the SIEM |
| **Network firewall** | pfSense rules that block unencrypted HTTP, always or on a schedule | Control outbound traffic as well as inbound |
| **Host firewall** | Windows Firewall rules that block Remote Desktop and FTP, tested from another machine | Protect each host, not only the network edge |
| **Role-based access control** | A read-only role in Windows Admin Center, tested with an action it must refuse | Give each user only the access they need |
| **SQL injection** | sqlmap against a practice website with a Microsoft SQL Server database | Use parameterised queries, hashed passwords and low-privilege database accounts |
| **Man-in-the-middle** | ARP poisoning with Cain & Abel to capture an FTP login | Replace FTP with encrypted protocols, and use ARP inspection |
| **Denial of service** | SYN and oversized-packet floods with hping3, observed in Wireshark and Task Manager | Know normal traffic, and use rate limits and SYN cookies |

## SentinelMind AI

A security operations platform that I'm building on my own. [Selected code](https://github.com/Haris-Ali-CybersecurityAnalyst/SentinelMind-AI)

- **Collect:** a lightweight Python agent for Windows gathers endpoint inventory, heartbeats and telemetry.
- **Detect:** rules for key Windows events are mapped to MITRE ATT&CK, and related alerts are correlated.
- **Investigate:** enrichment and AI-written incident summaries help an analyst review faster.
- **Protect:** separate workspaces, MFA, role-based access and API key management, on FastAPI and PostgreSQL.

## Tools

| Area | Tools |
|---|---|
| Monitoring and detection | Microsoft Sentinel, KQL, Splunk, ELK Stack, Wazuh, Suricata, MITRE ATT&CK |
| Vulnerability and network | Nessus, OpenVAS, Nmap, Wireshark, pfSense, Windows Firewall |
| Systems and identity | Windows Server, Active Directory, Group Policy, Ubuntu, Entra ID |
| Cloud and infrastructure | Azure, Key Vault, Private Link, Ansible, HAProxy, Nginx |
| Code | Python, PowerShell, Bash |

## SOC references

- **Detection:** [Splunk queries](https://github.com/Haris-Ali-CybersecurityAnalyst/Splunk-Detection-Queries), [Sentinel KQL hunting queries](https://github.com/Haris-Ali-CybersecurityAnalyst/Sentinel-KQL-Hunting-Queries) and [MITRE ATT&CK mapping](https://github.com/Haris-Ali-CybersecurityAnalyst/MITRE-ATTACK-Detection-Mapping)
- **Response:** [analyst playbooks](https://github.com/Haris-Ali-CybersecurityAnalyst/SOC-Analyst-Playbooks), [incident response runbook](https://github.com/Haris-Ali-CybersecurityAnalyst/Incident-Response-Runbook) and [automation scripts](https://github.com/Haris-Ali-CybersecurityAnalyst/SOC-Automation-Scripts)
- **Hardening:** [Active Directory](https://github.com/Haris-Ali-CybersecurityAnalyst/Active-Directory-Hardening-Guide), [firewalls](https://github.com/Haris-Ali-CybersecurityAnalyst/Firewall-Hardening-pfSense-Windows) and [vulnerability management](https://github.com/Haris-Ali-CybersecurityAnalyst/Vulnerability-Management-Framework)

## Certifications and education

- CompTIA Security+ (SY0-701)
- Fortinet NSE Certified Associate
- ISO/IEC 27001 Information Security Management
- Google IT Automation with Python Professional Certificate
- BSc Computer Science, City University of Science & Information Technology, Pakistan

## In the media

Cited on device security in [*Lebanon Pager Attack: Could Your Smartphone Become the Next Threat?*](https://www.newsgd.com/node_99363c4f3b/b3a9cca650.shtml), GD-Today.
