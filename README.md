![OSINT](https://img.shields.io/badge/OSINT-Passive%20Recon-blue)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Project-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)

# 🛡️ OSINT Investigation & Intelligence Gathering

A professional Open Source Intelligence (OSINT) investigation conducted on **https://www.chicken-road2.app** using publicly available information and passive reconnaissance techniques.

---

# 📖 Project Overview

This project demonstrates how Open Source Intelligence (OSINT) techniques can be used to gather publicly available information about a target website without interacting with or exploiting the system.

The investigation focuses on identifying publicly available intelligence including domain registration, DNS records, IP infrastructure, hosting provider, SSL/TLS configuration, HTTP Security Headers, technologies used, and exposed resources such as robots.txt and sitemap.xml.

---

# 🎯 Objectives

- Gather publicly available intelligence
- Perform WHOIS Investigation
- Analyze DNS Infrastructure
- Identify Hosting Provider
- Assess SSL/TLS Configuration
- Review HTTP Security Headers
- Identify Technologies Used
- Document Findings
- Prepare a Professional Intelligence Report

---

# 🔍 Scope

✔ Passive Reconnaissance Only

✔ Public Information Only

✔ No Port Scanning

✔ No Vulnerability Scanning

✔ No Exploitation

✔ No Unauthorized Access

---

# 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| ICANN Lookup | Domain Registration |
| DNSChecker | DNS Records |
| IPinfo | IP Intelligence |
| Qualys SSL Labs | SSL/TLS Analysis |
| SecurityHeaders.com | Security Header Analysis |
| BuiltWith | Technology Fingerprinting |
| Browser | robots.txt & sitemap.xml |

---

# 🔄 Investigation Workflow

```text
                  TARGET WEBSITE
            https://www.chicken-road2.app
                       │
                       ▼
               🌐 Domain Investigation
                       │
                       ▼
                 📄 WHOIS Lookup
                       │
                       ▼
                 🌍 DNS Analysis
                       │
                       ▼
                 🌎 IP Analysis
                       │
                       ▼
              ☁ Hosting Identification
                       │
                       ▼
            🔒 SSL Certificate Analysis
                       │
                       ▼
         🛡 HTTP Security Header Review
                       │
                       ▼
         ⚙ Technology Fingerprinting
                       │
                       ▼
        📄 robots.txt & sitemap.xml
                       │
                       ▼
             📝 Final Intelligence Report
```

---

# 📊 Key Findings

| Category | Result |
|-----------|--------|
| Domain Registrar | Key-Systems LLC |
| DNS Provider | Cloudflare |
| Hosting | Cloudflare CDN |
| HTTPS | Enabled |
| SSL Certificate | Valid |
| TLS Versions | TLS 1.2 & TLS 1.3 |
| Framework | Next.js |
| Frontend | React |
| Hosting Platform | Vercel |
| CDN | Cloudflare |
| robots.txt | Publicly Accessible |
| sitemap.xml | Available |
| Security Headers | Several Recommended Headers Missing |

---

# 📂 Repository Structure

```text
OSINT-Investigation-and-Intelligence-Gathering
│
├── README.md
│
├── Report
│   ├── OSINT_Report.docx
│   └── OSINT_Report.pdf
│
├── Screenshots
│   ├── 01_Website_Homepage.png
│   ├── 02_WHOIS.png
│   ├── 03_DNS_Records.png
│   ├── 04_DNS_Records.png
│   ├── 05_DNS_Records.png
│   ├── 06_DNS_Records.png
│   ├── 07_DNS_Records.png
│   ├── 08_DNS_Records.png
│   ├── 09_IPInfo_104.21.38.193.png
│   ├── 10_IPInfo_172.67.137.239.png
│   ├── 11_SSL_Overview.png
│   ├── 12_SSL_Certificate.png
│   ├── 13_TLS_Protocols.png
│   ├── 14_Cipher_Suites.png
│   ├── 15_Handshake.png
│   ├── 16_Security_Headers.png
│   ├── 17_Technologies.png
│   └── 18_sitemap.xml.png
│
└── Sources
    ├── OSINT_Findings.xlsx
    ├── References.txt
    └── Tools_Used.txt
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

## 🔒 SSL/TLS Analysis

### SSL Overview

<img src="Screenshots/11_SSL_Overview.png" width="900">

### Certificate Details

<img src="Screenshots/12_SSL_Certificate.png" width="900">

### Supported TLS Versions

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

## 🗺️ Sitemap.xml

<img src="Screenshots/18_sitemap.xml.png" width="900">

---


# 🤖 robots.txt

The `robots.txt` file was publicly accessible and contained crawler directives for search engines and automated bots.

### Key Observations

- General search engine crawlers are allowed to crawl the website.
- Access is restricted to several internal application paths:
  - `/api/*`
  - `/go/*`
  - `/pages/condition-utilisation`
- Several automated crawlers have custom restrictions, including:
  - AhrefsBot
  - SemrushBot
  - dotbot
  - Screaming Frog SEO Spider
  - ChatGPT-User
- The robots.txt file publicly discloses the location of the sitemap.

**robots.txt Contents**

```text
User-Agent: *
Allow: /
Disallow: /api/*
Disallow: /go/*
Disallow: /pages/condition-utilisation

User-Agent: AhrefsBot
Disallow: *

User-Agent: SemrushBot
Disallow: /

User-Agent: dotbot
Disallow: *

User-Agent: Screaming Frog SEO Spider
Disallow: *

User-Agent: ChatGPT-User
Disallow: /

Sitemap: https://www.chicken-road2.app/sitemap.xml
```

<img src="Screenshots/19_robots.txt.png" width="900">

### Security Observation

The robots.txt file follows standard practices by allowing normal indexing while restricting selected internal paths. No sensitive directories or confidential information were exposed. The sitemap location is publicly available, which is common and assists search engine indexing.

---

# 🔍 Investigation Methodology

1. Domain Information Collection
2. WHOIS Investigation
3. DNS Record Enumeration
4. IP Address Intelligence
5. Hosting Provider Identification
6. SSL/TLS Assessment
7. HTTP Security Header Review
8. Technology Fingerprinting
9. robots.txt Review
10. sitemap.xml Review
11. Documentation & Reporting

---

# 💻 Skills Demonstrated

- Open Source Intelligence (OSINT)
- Passive Reconnaissance
- WHOIS Investigation
- DNS Analysis
- IP Intelligence
- SSL/TLS Assessment
- HTTP Security Header Analysis
- Technology Fingerprinting
- Technical Documentation
- Intelligence Reporting

---

# 📈 Security Observations

## ✅ Positive Findings

- HTTPS Enabled
- Valid SSL Certificate
- Cloudflare CDN Protection
- Modern Web Stack (Next.js + React)
- Cloudflare DNS
- Vercel Hosting
- robots.txt Present
- sitemap.xml Available

---

## ⚠ Areas for Improvement

- Missing Content Security Policy (CSP)
- Missing X-Frame-Options
- Missing X-Content-Type-Options
- Missing Referrer-Policy
- Missing Permissions-Policy
- SSL Grade B (Additional hardening recommended)

---

# 🚀 Future Improvements

- Passive Subdomain Enumeration
- Google Dorking
- Certificate Transparency Monitoring
- ASN Investigation
- Historical WHOIS Analysis
- Security Header Hardening Assessment
- Threat Intelligence Correlation

---

# 📚 References

- ICANN Lookup
- DNSChecker
- IPinfo
- Qualys SSL Labs
- SecurityHeaders.com
- BuiltWith

---

# ⚠ Disclaimer

This investigation was performed strictly for educational and learning purposes using publicly available information. No exploitation, vulnerability scanning, intrusive testing, or unauthorized access was performed.

---

# 👩‍💻 Author

**Shrishti Pandey**

Cybersecurity Student | SOC Analyst Aspirant

### Skills

- SOC Analysis
- OSINT
- Splunk
- Threat Detection
- Defensive Security
- Security Monitoring

⭐ If you found this project useful, consider giving the repository a star.
