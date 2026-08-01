![OSINT](https://img.shields.io/badge/OSINT-Passive%20Recon-blue)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Project-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)
# 🛡️ OSINT Investigation & Intelligence Gathering

A professional Open Source Intelligence (OSINT) investigation conducted on **chicken-road2.app** using publicly available information and passive reconnaissance techniques.

---

# 📖 Project Overview

This project demonstrates how an OSINT investigation is performed using publicly available information to analyze a target website's infrastructure, DNS records, SSL/TLS configuration, HTTP security headers, hosting provider, technology stack, and publicly exposed resources.

The investigation was conducted using passive reconnaissance techniques without interacting with or exploiting the target system.

---

# 🎯 Objectives

- Gather publicly available intelligence.
- Perform WHOIS and Domain Analysis.
- Analyze DNS infrastructure.
- Identify hosting provider.
- Assess SSL/TLS implementation.
- Review HTTP Security Headers.
- Identify technologies used.
- Produce a professional investigation report.

---

# 🔍 Scope

- Passive Reconnaissance Only
- No Exploitation
- No Port Scanning
- No Vulnerability Scanning
- No Unauthorized Access

---

# 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| ICANN Lookup | Domain Information |
| WHOIS Lookup | Domain Registration |
| DNSChecker | DNS Analysis |
| IPinfo | IP Address Analysis |
| Qualys SSL Labs | SSL Assessment |
| SecurityHeaders.com | HTTP Security Headers |
| BuiltWith | Technology Detection |
| Browser | robots.txt & sitemap.xml |

---

# 🔄 Investigation Workflow

```text
                    TARGET WEBSITE
              https://chicken-road2.app
                         │
                         ▼
                🌐 WHOIS Lookup
                         │
                         ▼
                🌍 DNS Enumeration
                         │
                         ▼
               🖥️ IP Address Analysis
                         │
                         ▼
              ☁️ Hosting Identification
                         │
                         ▼
             🔒 SSL Certificate Analysis
                         │
                         ▼
          🛡️ HTTP Security Headers Review
                         │
                         ▼
           ⚙️ Technology Stack Detection
                         │
                         ▼
        📄 robots.txt & sitemap.xml Review
                         │
                         ▼
          📝 Documentation & Final Report
```

---

# 📊 Key Findings

| Category | Finding |
|-----------|----------|
| Domain Registrar | Key-Systems LLC |
| DNS Provider | Cloudflare |
| Hosting | Cloudflare CDN |
| HTTPS | ✅ Enabled |
| SSL Certificate | ✅ Valid |
| TLS Support | TLS 1.2 & TLS 1.3 |
| Framework | Next.js |
| Frontend | React |
| Technology | Cloudflare + Vercel |
| Security Headers | Several recommended headers missing |
| robots.txt | Publicly Accessible |
| sitemap.xml | Reviewed during investigation |

---

# 📂 Repository Structure

```text
OSINT-Investigation-and-Intelligence-Gathering/
│
├── README.md
│
├── Report/
│   ├── OSINT_Report.docx
│   └── OSINT_Report.pdf
│
├── Screenshots/
│   ├── 01_Website_Homepage.png
│   ├── 02_WHOIS.png
│   ├── 03_DNS_Records.png
│   ├── 04_IP_Address.png
│   ├── 05_SSL_Labs.png
│   ├── 06_Security_Headers.png
│   ├── 07_BuiltWith.png
│   ├── 08_robots.txt.png
│   └── 09_sitemap.xml.png
│
└── Sources/
    ├── OSINT_Findings.xlsx
    ├── Tools_Used.txt
    └── References.txt
```

---

# 📸 Investigation Gallery

## 🌐 Target Website

<img src="Screenshots/01_Website_Homepage.png" width="900">

---

## 📄 WHOIS Information

<img src="Screenshots/02_WHOIS.png" width="900">

---

## 🌍 DNS Records

<img src="Screenshots/03_DNS_Records.png" width="900">

<img src="Screenshots/04_DNS_Records.png" width="900">

<img src="Screenshots/05_DNS_Records.png" width="900">

<img src="Screenshots/06_DNS_Records.png" width="900">

<img src="Screenshots/07_DNS_Records.png" width="900">

<img src="Screenshots/08_DNS_Records.png" width="900">

---

## 🌎 IP Information

### Primary IP

<img src="Screenshots/09_IPInfo_104.21.38.193.png" width="900">

### Secondary IP

<img src="Screenshots/10_IPInfo_172.67.137.239.png" width="900">

---

## 🔒 SSL Certificate Analysis

### SSL Overview

<img src="Screenshots/11_SSL_Overview.png" width="900">

### Certificate Details

<img src="Screenshots/12_SSL_Certificate.png" width="900">

### Supported TLS Protocols

<img src="Screenshots/13_TLS_Protocols.png" width="900">

### Cipher Suites

<img src="Screenshots/14_Cipher_Suites.png" width="900">

### SSL Handshake

<img src="Screenshots/15_Handshake.png" width="900">

---

## 🛡️ Security Headers

<img src="Screenshots/16_Security_Headers.png" width="900">

---

## ⚙️ Technology Stack

<img src="Screenshots/17_Technologies.png" width="900">

---

## 🗺️ Sitemap

<img src="Screenshots/18_sitemap.xml.png" width="900">
---

## ⚙️ Technology Stack

![BuiltWith](Screenshots/07_BuiltWith.png)

---

# 🔍 Investigation Methodology

1. Domain Registration Analysis
2. WHOIS Lookup
3. DNS Enumeration
4. IP Address Analysis
5. Hosting Provider Identification
6. SSL/TLS Assessment
7. HTTP Security Headers Review
8. Technology Fingerprinting
9. robots.txt Review
10. sitemap.xml Analysis
11. Documentation of Findings

---

# 💡 Skills Demonstrated

- Open Source Intelligence (OSINT)
- WHOIS Investigation
- DNS Analysis
- IP Intelligence
- SSL/TLS Assessment
- HTTP Security Header Analysis
- Technology Fingerprinting
- Threat Intelligence
- Technical Documentation
- Security Reporting

---

# 📈 Security Observations

### ✅ Positive Findings

- HTTPS Enabled
- Valid SSL Certificate
- Cloudflare CDN Protection
- Modern Technology Stack
- DNS Successfully Configured

### ⚠️ Areas for Improvement

- Missing Content Security Policy (CSP)
- Missing X-Frame-Options
- Missing X-Content-Type-Options
- Missing Referrer-Policy
- Missing Permissions-Policy

---

# 🚀 Future Improvements

- Passive Subdomain Enumeration
- Google Dorking
- Shodan Intelligence
- Certificate Transparency Monitoring
- Security Header Automation
- DNS Change Monitoring

---

# ⚠️ Disclaimer

This investigation was conducted strictly for educational purposes using publicly available information. No unauthorized access, vulnerability scanning, exploitation, or intrusive testing was performed.

---

# 👩‍💻 Author

**Shrishti Pandey**

Cybersecurity Student | SOC Analyst Aspirant

**Skills:** OSINT • SOC • Splunk • Threat Detection • Defensive Security
