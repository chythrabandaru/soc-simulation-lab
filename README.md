# Enterprise SOC Simulation & Threat Detection Lab
[![CI](https://github.com/chythrabandaru/soc-simulation-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/chythrabandaru/soc-simulation-lab/actions/workflows/ci.yml)

> **Production-grade home lab SOC · MTTD under 4 minutes · 15+ MITRE ATT&CK-mapped detection rules · Zero missed SLAs**

![Splunk](https://img.shields.io/badge/Splunk-Enterprise-green?style=flat-square&logo=splunk)
![Elastic](https://img.shields.io/badge/Elastic-SIEM-blue?style=flat-square&logo=elastic)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-red?style=flat-square)
![Kali Linux](https://img.shields.io/badge/Kali-Linux-557C94?style=flat-square&logo=kalilinux)
![Python](https://img.shields.io/badge/Python-Automation-yellow?style=flat-square&logo=python)

---

## What It Does

A fully functional home lab replicating a production Security Operations Centre (SOC) environment. Simulates advanced attack scenarios — ransomware deployment, APT lateral movement, data exfiltration — and detects them using custom-built Splunk and Elastic SIEM detection rules mapped directly to MITRE ATT&CK TTPs.

Built from hands-on experience triaging 200+ alerts/day in a real SOC environment at CyberShield India.

---

## Impact

| Metric | Result |
|--------|--------|
| Mean Time to Detect (MTTD) | Under 4 minutes for all simulated attack categories |
| Custom detection rules deployed | 15+ rules |
| MITRE ATT&CK TTPs covered | Lateral movement, ransomware, data exfiltration, brute force, phishing |
| Incident response runbooks authored | 8 (adopted by 3 peers in cybersecurity community) |
| False positive rate reduction | 30% (from real SOC experience mirrored in lab) |

---

## Lab Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        SOC Lab Environment                   │
│                                                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │  Attack     │    │  Victim     │    │  SIEM / SOC     │  │
│  │  Machine    │───▶│  Network    │───▶│  Platform       │  │
│  │             │    │             │    │                 │  │
│  │  Kali Linux │    │  Win Server │    │  Splunk         │  │
│  │  Metasploit │    │  Ubuntu     │    │  Elastic SIEM   │  │
│  │  C2 (Sliver)│    │  AD DC      │    │  Wazuh (EDR)    │  │
│  └─────────────┘    └─────────────┘    └─────────────────┘  │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Log Sources: Windows Event Logs · Sysmon · Zeek    │    │
│  │  Network Flows · Linux Auditd · PowerShell Logs     │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

---

## Detection Rules — MITRE ATT&CK Mapping

| Rule Name | Tactic | Technique | MTTD |
|-----------|--------|-----------|------|
| Lateral Movement via Pass-the-Hash | Lateral Movement | T1550.002 | < 3 min |
| Ransomware File Encryption Activity | Impact | T1486 | < 2 min |
| Data Exfiltration via DNS Tunnelling | Exfiltration | T1048.003 | < 4 min |
| Credential Dumping (LSASS) | Credential Access | T1003.001 | < 3 min |
| PowerShell Encoded Command Execution | Execution | T1059.001 | < 2 min |
| Suspicious Scheduled Task Creation | Persistence | T1053.005 | < 3 min |
| RDP Brute Force Detection | Credential Access | T1110.001 | < 2 min |
| Living off the Land (LOLBins) | Defence Evasion | T1218 | < 4 min |
| C2 Beacon Detection (Periodic Traffic) | Command & Control | T1071 | < 4 min |
| Phishing Attachment Execution | Initial Access | T1566.001 | < 3 min |
| Privilege Escalation via Token Impersonation | Privilege Escalation | T1134 | < 3 min |
| Suspicious Registry Modification | Persistence | T1547.001 | < 2 min |
| Large Data Transfer Anomaly | Exfiltration | T1030 | < 4 min |
| Account Discovery via Net Commands | Discovery | T1087 | < 2 min |
| Shadow Copy Deletion | Impact | T1490 | < 1 min |

---

## Attack Scenarios Simulated

### 1. Ransomware Deployment
- Initial access via phishing email with malicious macro
- Privilege escalation via token impersonation
- Shadow copy deletion, file encryption across network shares
- Detection: Rules 2, 11, 15 trigger within 4 minutes

### 2. APT Lateral Movement
- Pass-the-Hash for lateral movement across AD environment
- LSASS credential dumping, Mimikatz simulation
- C2 beacon using Sliver framework
- Detection: Rules 1, 4, 9 trigger in under 3 minutes

### 3. Data Exfiltration
- Internal reconnaissance via net commands
- Data staged in temp directory
- Exfiltration via DNS tunnelling (dnscat2)
- Detection: Rules 3, 13, 14 trigger in under 4 minutes

---

## Incident Response Runbooks

Eight IR runbooks are included in `/runbooks/`:

| Runbook | Scenario | Avg Response Time |
|---------|----------|-------------------|
| `IR-001-phishing.md` | Phishing campaign response | 25 min |
| `IR-002-ransomware.md` | Ransomware containment & recovery | 45 min |
| `IR-003-bruteforce.md` | Brute force / account lockout | 15 min |
| `IR-004-lateral-movement.md` | APT lateral movement | 35 min |
| `IR-005-data-exfil.md` | Data exfiltration response | 40 min |
| `IR-006-malware.md` | Malware infection containment | 30 min |
| `IR-007-insider-threat.md` | Insider threat indicators | 30 min |
| `IR-008-c2-detection.md` | Command & Control beacon | 20 min |

---

## Setup

### Requirements

- VMware Workstation / VirtualBox (min 16GB RAM recommended)
- Splunk Free / Enterprise trial
- Elastic Stack (free tier)
- Kali Linux ISO
- Windows Server 2019 evaluation ISO

### Installation

```bash
git clone https://github.com/chythrabandaru/soc-simulation-lab
cd soc-simulation-lab

# Follow setup guide
cat docs/SETUP.md

# Deploy Splunk detection rules
python scripts/deploy_rules.py --siem splunk --rules rules/splunk/

# Deploy Elastic detection rules
python scripts/deploy_rules.py --siem elastic --rules rules/elastic/
```

Full setup guide: [`docs/SETUP.md`](docs/SETUP.md)

---

## Professional Context

Built to replicate and extend experience gained as SOC Analyst (L1) at CyberShield India, where I:
- Triaged 200+ alerts/day using Splunk SIEM
- Engineered 20+ custom detection rules reducing false positives by 30%
- Investigated 15 confirmed security incidents with zero missed SLAs
- Conducted proactive threat hunting using MITRE ATT&CK, identifying 3 previously undetected lateral movement attempts

---

## Author

**Chythra Bandaru** — SOC Analyst | Penetration Tester | Cybersecurity Professional  
[LinkedIn](https://linkedin.com/in/chythrabandaru) · [GitHub](https://github.com/chythrabandaru) · [TryHackMe Top 5% Global](https://tryhackme.com/p/chythrabandaru)
