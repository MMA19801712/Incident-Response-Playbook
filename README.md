# 🚨 Cybersecurity Incident Response Playbook

<div align="center">

![NIST SP 800-61](https://img.shields.io/badge/NIST%20SP-800--61%20Rev2-0033A0?style=for-the-badge&logoColor=white)
![SOC Analyst](https://img.shields.io/badge/SOC-Analyst%20Ready-FF4500?style=for-the-badge&logo=shield&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-SIEM-000000?style=for-the-badge&logo=splunk&logoColor=white)
![Incident Response](https://img.shields.io/badge/IR-Playbook-DC143C?style=for-the-badge&logoColor=white)

**Deborah Chidimma Chukwuezi | Cybersecurity Professional**

</div>

---

## 📋 Overview

This repository contains a comprehensive **Incident Response Playbook** aligned with **NIST SP 800-61 Rev. 2** (Computer Security Incident Handling Guide). The playbook provides structured procedures for detecting, analyzing, containing, eradicating, and recovering from cybersecurity incidents.

**This playbook covers:**
- Phishing & Business Email Compromise (BEC)
- Ransomware Attacks
- Insider Threat Incidents
- DDoS Attacks
- Data Breach Response
- Malware Infection Response

---

## 🔄 NIST SP 800-61 Incident Response Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│              INCIDENT RESPONSE LIFECYCLE                     │
│                                                             │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │ PREPARATION  │───▶│  DETECTION & │───▶│CONTAINMENT,  │  │
│  │              │    │  ANALYSIS    │    │ERADICATION & │  │
│  │• IR Plan     │    │              │    │  RECOVERY    │  │
│  │• Team roles  │    │• SIEM alerts │    │              │  │
│  │• Tools ready │    │• Triage      │    │• Isolate     │  │
│  │• Training    │    │• Scope       │    │• Remove      │  │
│  └──────────────┘    └──────────────┘    │• Restore     │  │
│          ▲                               └──────┬───────┘  │
│          │                                      │          │
│          │           ┌──────────────┐           │          │
│          └───────────│ POST-INCIDENT│◀──────────┘          │
│                      │   ACTIVITY   │                      │
│                      │              │                      │
│                      │• Lessons     │                      │
│                      │• Report      │                      │
│                      │• Improvement │                      │
│                      └──────────────┘                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 📱 Incident Severity Classification

| Severity | Response Time | Description | Examples |
|:---:|:---:|:---|:---|
| 🔴 **CRITICAL (P1)** | Immediate (< 15 min) | Active compromise, data exfiltration | Ransomware, APT, Data breach |
| 🟠 **HIGH (P2)** | < 1 hour | Significant threat, business impact | Malware infection, BEC |
| 🟡 **MEDIUM (P3)** | < 4 hours | Limited impact, suspicious activity | Phishing attempt, port scan |
| 🟢 **LOW (P4)** | < 24 hours | Policy violation, minor issues | Policy violations, spam |

---

## 🔴 Playbook 1: Ransomware Response

### Phase 1: Detection & Initial Triage (0-15 minutes)

**Detection Sources:**
- SIEM alert: Ransomware file extension creation
- EDR alert: Mass file encryption activity
- User report: Files encrypted, ransom note visible
- Backup system alert: Shadow copy deletion detected

**Immediate Actions:**
```
□ 1. Verify alert authenticity — confirm true positive
□ 2. Create incident ticket — assign P1/CRITICAL severity
□ 3. Notify Incident Response Team (IRT)
□ 4. Begin documentation — timestamps, evidence
□ 5. Identify affected system hostname/IP
□ 6. Check if system is domain-joined
□ 7. Identify logged-in user account
```

### Phase 2: Containment (15-30 minutes)

```
□ 1. NETWORK ISOLATION — Disconnect from network (NOT power off)
     - Physical: Unplug network cable
     - Virtual: Disable NIC in hypervisor
     - Wireless: Block MAC address on wireless controller
□ 2. Identify patient zero (first infected system)
□ 3. Check for lateral movement indicators
□ 4. Block IOCs at perimeter firewall
□ 5. Disable compromised user accounts
□ 6. Preserve volatile evidence (memory dump)
□ 7. Preserve disk image for forensics
□ 8. Review SIEM for scope (how many systems affected?)
```

### Phase 3: Evidence Collection

**Evidence Checklist:**
- Memory dump (RAM) — capture before power off
- Disk image — forensic copy with write blocker
- SIEM logs — 72 hours minimum prior to incident
- Network flow data — firewall/router logs
- EDR telemetry — process tree, file operations
- Email logs — initial vector identification
- Active Directory logs — account changes

**Chain of Custody Form:**

| Field | Value |
|:---|:---|
| Case Number | INC-2026-001 |
| Evidence Item | Hard Drive - WD 1TB |
| Collected By | Deborah Chukwuezi |
| Collection Date/Time | 2026-04-28 09:15 CST |
| MD5 Hash | a1b2c3d4e5f6... |
| SHA256 Hash | 1234567890abcdef... |
| Storage Location | Evidence Locker #3 |

### Phase 4: Eradication

```
□ 1. Identify ransomware variant (Ransom.WannaCry, LockBit, etc.)
□ 2. Identify entry point / initial attack vector
□ 3. Remove all malware artifacts (processes, files, registry)
□ 4. Close exploited vulnerability / patch system
□ 5. Reset all affected user credentials
□ 6. Review and update firewall rules
□ 7. Perform clean build on all affected systems (DO NOT restore infected images)
□ 8. Verify no persistence mechanisms remain
```

### Phase 5: Recovery

```
□ 1. Restore from VERIFIED clean backup (pre-infection)
□ 2. Verify backup integrity before restoration
□ 3. Apply all patches before reconnecting to network
□ 4. Deploy EDR/AV agent and update signatures
□ 5. Enable enhanced monitoring on recovered systems
□ 6. Gradually reconnect — test in isolated VLAN first
□ 7. User acceptance testing — confirm system functionality
□ 8. Remove from isolation — return to production
```

---

## 🟠 Playbook 2: Phishing & BEC Response

### Detection Indicators
- User reports suspicious email
- Email gateway alert: Failed SPF/DKIM/DMARC
- SIEM alert: Impossible travel / unusual login location
- Alert: Mass email forwarding rule created

### Response Steps

**Phase 1: Email Analysis**
```
□ 1. Obtain email headers for analysis
□ 2. Check authentication results (SPF, DKIM, DMARC)
□ 3. Analyze originating IP — check threat intelligence
□ 4. Extract and analyze URLs (sandbox test)
□ 5. Check attachments — upload to VirusTotal/Any.run
□ 6. Determine scope — how many employees received it?
```

**Phase 2: Containment**
```
□ 1. Remove phishing email from all mailboxes
□ 2. Block malicious sender domain in email gateway
□ 3. Block malicious URLs in web proxy
□ 4. If credentials compromised:
   □ a. Reset user password immediately
   □ b. Revoke all active sessions (OIDC/OAuth tokens)
   □ c. Enable MFA if not already active
   □ d. Review mailbox rules for forwarding rules
   □ e. Review Inbox for sensitive data exfiltration
□ 5. Notify affected users and management
```

**Phishing Email Analysis Template:**
```
PHISHING ANALYSIS REPORT
========================
Date Received: 2026-04-28
Subject: [URGENT] Your account will be suspended
From Display: "IT Help Desk" <helpdesk@company.com>
Actual From: it-support@companyname-help.ru

SPF Result:   FAIL (spoofed domain)
DKIM Result:  NONE (unsigned)
DMARC Result: FAIL → policy: quarantine

Originating IP: 185.220.101.45
IP Reputation: MALICIOUS (Tor exit node)
GeoIP: Russia

URLs Found:
- https://company-account-verify.xyz/login → credential harvester
- Status: MALICIOUS (VirusTotal: 45/72 detectors)

Verdict: CONFIRMED PHISHING ATTACK
Action: Remove, block domain, notify users
```

---

## 🟡 Playbook 3: Data Breach Response

### Notification Requirements Matrix

| Regulation | Notification Deadline | Notified Parties |
|:---:|:---:|:---|
| GDPR | 72 hours | Data Protection Authority (DPA) |
| HIPAA | 60 days | HHS, affected individuals |
| PCI-DSS | Immediately | Card brands, acquiring bank |
| State Laws | 30-72 hours (varies) | State AG, affected individuals |
| CCPA | Expedient | Affected California residents |

### Data Breach Response Steps

```
Hour 0-1:   Alert received, severity assessed → P1/Critical
Hour 1-4:   Containment — system isolated, access revoked
Hour 4-8:   Scope determination — what data was accessed?
Hour 8-24:  Evidence collection, forensic investigation begins
Hour 24-48: Legal team notified, privacy officer engaged
Hour 48-72: Regulatory notification prepared and submitted
Day 4-7:    Affected individual notification drafted
Day 7-14:   Eradication and recovery completed
Day 14-30:  Post-incident report, lessons learned
```

---

## 📊 Incident Response Metrics & KPIs

| Metric | Target | Definition |
|:---|:---:|:---|
| Mean Time to Detect (MTTD) | < 24 hours | Time from incident to detection |
| Mean Time to Respond (MTTR) | < 4 hours | Time from detection to containment |
| Mean Time to Recover (MTTRec) | < 24 hours | Time from containment to recovery |
| False Positive Rate | < 10% | Ratio of false to true positives |
| Incidents Escalated | < 20% | Incidents requiring senior escalation |
| Post-Incident Reports | 100% | Percentage with completed PIR |

---

## 📋 Tabletop Exercise Scenarios

### Exercise 1: Ransomware Attack

**Scenario:** Monday morning, employees cannot access files. SIEM shows mass encryption activity and shadow copy deletion on File-Server-01. Ransom note demands 50 BTC.

**Discussion Questions:**
1. What is your first action? Who do you call?
2. How do you determine the scope of impact?
3. Should you negotiate with the attackers? Why or why not?
4. When and how do you notify leadership and legal?
5. What regulatory notifications are required?

### Exercise 2: Insider Threat

**Scenario:** DLP alert shows an employee downloaded 50GB of proprietary data to a USB drive. The employee submitted their resignation last week.

**Discussion Questions:**
1. How do you preserve evidence without tipping off the suspect?
2. What access should be revoked and when?
3. How do HR, Legal, and Security coordinate the response?
4. What forensic evidence is required for potential legal action?

---

## 🗂️ Repository Structure

```
Incident-Response-Playbook/
├── README.md                          # This overview
├── playbooks/
│   ├── Ransomware-Response.md
│   ├── Phishing-BEC-Response.md
│   ├── Data-Breach-Response.md
│   ├── DDoS-Response.md
│   ├── Insider-Threat-Response.md
│   └── Malware-Infection-Response.md
├── templates/
│   ├── Incident-Report-Template.md
│   ├── Chain-of-Custody-Form.md
│   ├── Post-Incident-Report.md
│   └── Stakeholder-Communication.md
├── tabletop-exercises/
│   ├── Ransomware-TTX.md
│   ├── Insider-Threat-TTX.md
│   └── Supply-Chain-TTX.md
└── tools/
    ├── IOC-Collection-Checklist.md
    └── SIEM-Alert-Triage-Guide.md
```

---

<div align="center">

**Deborah Chidimma Chukwuezi** | SOC Analyst Ready | IR Specialist
[![GitHub](https://img.shields.io/badge/Portfolio-MMA19801712-181717?style=flat-square&logo=github)](https://github.com/MMA19801712)
[![Email](https://img.shields.io/badge/Email-debchukwuezi%40gmail.com-EA4335?style=flat-square&logo=gmail)](mailto:debchukwuezi@gmail.com)

</div>
