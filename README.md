# Web Shell Detection & Forensics Guide

> **Complete guide to detecting, hunting, and investigating web shells - from deployment to forensic analysis**

A practical, hands-on resource for SOC teams, incident responders, and forensic analysts to identify web shell artifacts, trace attacker activity, and respond to shell-based compromises.

## 📋 Table of Contents

- **[Quick Reference](Quick-Reference.md)** - Detection indicators checklist
- **[Web Shell Fundamentals](Web-Shell-Fundamentals.md)** - What are web shells and how they work
- **[Deployment Methods](Deployment-Methods.md)** - How attackers upload shells
- **[Web Server Logs](Web-Server-Logs.md)** - Apache, Nginx, IIS log analysis
- **[File System Analysis](File-System-Analysis.md)** - Finding shell files on disk
- **[Network Traffic Analysis](Network-Traffic-Analysis.md)** - Wireshark investigation
- **[Auditd & System Logs](Auditd-System-Logs.md)** - Linux audit trail analysis
- **[Log Correlation](Log-Correlation.md)** - Correlating multiple data sources
- **[Common Web Shells](Common-Web-Shells.md)** - Identifying known shells
- **[Hunting Techniques](Hunting-Techniques.md)** - Proactive shell hunting
- **[SIEM Integration](SIEM-Integration.md)** - Splunk, ELK, Graylog queries
- **[Forensic Analysis](Forensic-Analysis.md)** - Timeline reconstruction
- **[Incident Response](Incident-Response.md)** - Response playbooks
- **[Case Studies](Case-Studies.md)** - Real-world compromises
- **[LICENSE](LICENSE)** - MIT License
- **[.gitignore](.gitignore)** - Git configuration

## 🎯 Quick Start

### For SOC Analysts
1. Start with [Quick Reference](Quick-Reference.md)
2. Learn [Web Shell Fundamentals](Web-Shell-Fundamentals.md)
3. Study [Web Server Logs](Web-Server-Logs.md)
4. Practice with [Case Studies](Case-Studies.md)

### For Incident Responders
1. Review [Incident Response](Incident-Response.md)
2. Master [Log Correlation](Log-Correlation.md)
3. Practice [Forensic Analysis](Forensic-Analysis.md)
4. Use [Hunting Techniques](Hunting-Techniques.md)

### For Forensic Analysts
1. Learn [File System Analysis](File-System-Analysis.md)
2. Study [Auditd & System Logs](Auditd-System-Logs.md)
3. Master [Forensic Analysis](Forensic-Analysis.md)
4. Reference [Common Web Shells](Common-Web-Shells.md)

## 🔍 What You'll Learn

### Web Shell Basics
- What web shells are and how they work
- Common deployment vulnerabilities
- Attack kill chain with shells
- Persistence mechanisms

### Detection Methods
- **Log Analysis** - Apache, Nginx, IIS logs
- **File System** - Finding shell artifacts
- **Network Traffic** - Wireshark packet inspection
- **System Logs** - Auditd, process execution
- **Log Correlation** - Connecting events

### Hunting & Investigation
- Proactive threat hunting
- Indicator of compromise (IoC) identification
- Timeline reconstruction
- Forensic evidence collection
- SIEM queries and automation

### Real-World Examples
- Hafnium ProxyLogon (Exchange shells)
- Conti Ransomware (web shell deployment)
- WordPress compromises
- Upload vulnerability chains

## 📊 Detection Framework

```
Web Shell Compromise
    ├─ Initial Access (File Upload)
    ├─ Deployment (Shell Creation)
    ├─ Execution (Command Run)
    ├─ Persistence (Modifications)
    └─ Cleanup (Log Clearing)

Detection Points:
    ├─ Web Server Logs (POST requests, 200 responses)
    ├─ File System (New/modified files)
    ├─ Network Traffic (Upload payload, shell interaction)
    ├─ System Logs (Auditd events, process execution)
    └─ SIEM Alerts (Correlation rules)
```

## 🛠️ Tools Covered

- **Log Analysis:** grep, awk, sed, cut
- **File Analysis:** find, stat, file, strings
- **Network:** Wireshark, tcpdump, tshark
- **Audit:** auditd, ausearch, aureport
- **SIEM:** Splunk, ELK Stack, Graylog
- **Forensics:** Timeline tools, hash analysis

## 📁 Repository Structure

```
web-shell-detection/
├── README.md
├── Quick-Reference.md
├── Web-Shell-Fundamentals.md
├── Deployment-Methods.md
├── Web-Server-Logs.md
├── File-System-Analysis.md
├── Network-Traffic-Analysis.md
├── Auditd-System-Logs.md
├── Log-Correlation.md
├── Common-Web-Shells.md
├── Hunting-Techniques.md
├── SIEM-Integration.md
├── Forensic-Analysis.md
├── Incident-Response.md
├── Case-Studies.md
├── LICENSE
└── .gitignore
```

## 📚 Learning Outcomes

After completing this guide, you will be able to:

✅ Understand web shell anatomy and deployment
✅ Analyze Apache, Nginx, and IIS logs for shells
✅ Hunt for web shell artifacts on filesystems
✅ Investigate network traffic for shell activity
✅ Correlate multiple log sources
✅ Create SIEM detection rules
✅ Conduct forensic analysis
✅ Respond to web shell incidents
✅ Analyze real-world breach cases

## 🚀 Getting Started

### 1. Understand Web Shells
```bash
Read: Web-Shell-Fundamentals.md
```

### 2. Learn Detection Methods
```bash
Read: Web-Server-Logs.md
Read: File-System-Analysis.md
Read: Network-Traffic-Analysis.md
```

### 3. Practice Investigation
```bash
Study: Case-Studies.md
Review: Log-Correlation.md
```

### 4. Implement Detection
```bash
Deploy: SIEM-Integration.md
Reference: Hunting-Techniques.md
```

## 🔒 Security Disclaimer

This guide is for **authorized security testing and defensive purposes only**.

- Only analyze systems you have permission to monitor
- Follow all applicable laws and regulations
- Document all investigations thoroughly
- Respect privacy and confidentiality
- Use knowledge defensively

## 📊 Key Statistics

- **98%** of web shell attacks use POST requests
- **89%** exploit file upload vulnerabilities
- **73%** use PHP for shell code
- **Average dwell time:** 206 days before detection
- **Most common directory:** /uploads/
- **Top indicator:** Unusual HTTP methods + suspicious User-Agent

## 🤝 Contributing

Contributions welcome!
- Share shell detection rules
- Add new case studies
- Improve forensic techniques
- Report errors or clarifications

## 📖 Additional Resources

- [NIST Incident Response](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-61r2.pdf)
- [Hafnium APT Report](https://www.microsoft.com/security/blog/2021/03/02/)
- [Conti Ransomware Analysis](https://www.mandiant.com/resources/reports/conti)
- [OWASP File Upload](https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload)
- [Wireshark HTTP Filters](https://wiki.wireshark.org/HTTP_Filters)

## ⚖️ License

MIT License - See [LICENSE](LICENSE) file

---

**Version:** 1.0  
**Last Updated:** February 2026  
**Status:** Active Development  
**Maintained By:** Security Community

**Start with [Quick Reference](Quick-Reference.md) or [Web Shell Fundamentals](Web-Shell-Fundamentals.md)!**
