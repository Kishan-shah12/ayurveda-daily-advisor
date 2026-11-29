<div align="center">

# 🛡️ Security Policy & Privacy Guidelines
### *AyurvedaDaily — Protecting User Wellness, Health Privacy, and Systems*

[![Security: Policy](https://img.shields.io/badge/Security-Policy%20v1.0-2ea44f?style=for-the-badge&logo=shield)](file:///Users/kishansah/Ayruveda/SECURITY.md)
[![Privacy: On--Device](https://img.shields.io/badge/Privacy-On--Device%20First-blue?style=for-the-badge&logo=lock)](file:///Users/kishansah/Ayruveda/README.md)
[![Response Time](https://img.shields.io/badge/Response%20Time-%3C%2048%20Hours-orange?style=for-the-badge&logo=clock)](file:///Users/kishansah/Ayruveda/SECURITY.md#-%EF%B8%8F-reporting-a-vulnerability)
[![Safe Harbor](https://img.shields.io/badge/Safe%20Harbor-Active-success?style=for-the-badge&logo=checkmarx)](file:///Users/kishansah/Ayruveda/SECURITY.md#-safe-harbor-promise)

<p align="center">
  We take the security of <b>AyurvedaDaily</b> and the privacy of our community’s personal wellness data with the utmost seriousness. This document outlines our supported versions, vulnerability reporting process, architectural security practices, and responsible disclosure commitment.
</p>

</div>

---

## 📌 Supported Versions

We actively provide security patches and dependency updates for the following versions:

| Version | Supported | Status | Recommended Action |
| :--- | :---: | :--- | :--- |
| **`main` branch (Latest)** | ✅ | Active Support & Security Patches | Recommended for development & production |
| **Older Releases / Forks** | ❌ | Unsupported | Please rebase or pull latest `main` changes |

---

## 🚨 Reporting a Vulnerability

If you discover a security vulnerability, privacy leak, or architectural flaw in AyurvedaDaily, **please do not create a public GitHub issue**. Public disclosure before a fix is ready can put users at risk.

Instead, please report vulnerabilities privately through one of the following methods:

### 1. Primary Reporting Channel (Private Email)
Send an email with the subject line `[SECURITY] AyurvedaDaily Vulnerability Report` to:
- ✉️ **Primary Security Contact:** [jnkishansah@gmail.com](mailto:jnkishansah@gmail.com)
- ✉️ **Alternative Contact:** [kishansah574@gmail.com](mailto:kishansah574@gmail.com)

### 2. GitHub Private Vulnerability Reporting
You can also report directly on GitHub:
1. Navigate to the [AyurvedaDaily Repository](https://github.com/Kishan-shah12/ayurveda-daily-advisor).
2. Click the **Security** tab at the top of the repository.
3. Click **Report a vulnerability** to open an advisory draft accessible only to maintainers.

---

## 📋 What to Include in Your Report

To help us triage and resolve the issue quickly, please provide as much context as possible:

```text
[Vulnerability Report Checklist]
-------------------------------------------------------------------------
1. Vulnerability Type    : (e.g., API key leak, Prompt Injection, XSS, SSRF)
2. Affected Component     : (e.g., api/chat.js, ProfileService, DailyRoutine)
3. Severity Assessment   : (Low / Medium / High / Critical)
4. Steps to Reproduce     : Clear, step-by-step instructions or cURL commands
5. Proof of Concept (PoC): Code snippet, payload, or screenshot
6. Proposed Remediation  : (Optional) Suggested fix or pull request reference
-------------------------------------------------------------------------
```

---

## ⏱️ Security Response Timeline & SLA

We follow a structured responsible disclosure timeline:

```mermaid
graph LR
    A[📩 Report Received] -->|Within 24-48 Hours| B[🔍 Triage & Acknowledgment]
    B -->|Within 3-5 Days| C[🛠️ Patch Development & Review]
    C -->|Within 24 Hours of Fix| D[🚀 Deploy & Public Advisory]
```

1. **Initial Acknowledgment:** Within **24 to 48 hours**, we will acknowledge receipt of your report and begin verification.
2. **Investigation & Triage:** Within **3 to 5 business days**, we will confirm reproducibility, determine severity, and coordinate on a patch.
3. **Fix & Release:** We will develop, test, and merge a hotfix to `main`.
4. **Public Recognition:** Once the patch is deployed, we will publicly credit the reporter (unless you prefer anonymity) in our release notes and Hall of Fame.

---

## 🏛️ Core Security & Privacy Architecture

AyurvedaDaily is engineered with safety, confidentiality, and data minimization at its core:

### 1. 🔐 API Key & Credential Isolation
* **Zero Client-Side Secrets:** Gemini AI API keys (`GEMINI_API_KEY`) are **never bundled or exposed** in the Angular client application.
* **Server-Side Reverse Proxy:** All AI interactions route through a secured Node.js backend proxy (`api/chat.js` and `api/remedy.js`) running in an isolated environment.
* **Rigorous Git Hygiene:** `.env` files and local secrets are explicitly ignored via `.gitignore` to prevent accidental commits.

### 2. 🛡️ User Privacy & Health Data Minimization
* **On-Device Storage Only:** Dosha assessment answers, user body constitution profiles, and symptom history are strictly kept in client-side `localStorage`.
* **Zero Health Surveillance:** We do not collect, track, or transmit your individual health questionnaires to third-party marketing databases or remote analytics brokers.
* **Browser Sandbox:** Daily Dinacharya routine alerts utilize the native Web Notification API without requiring external push services.

### 3. 🧠 Responsible AI & Health Safety
* **System Prompt Boundaries:** The AI assistant operates within bounded Ayurvedic wellness principles and includes built-in disclaimers reminding users that lifestyle advice does not replace licensed medical consultations.
* **Input Sanitization:** User symptom and query strings are sanitized to avoid payload injection or server-side prototype pollution.

---

## 🤝 Safe Harbor Promise

We consider security research conducted in good faith to be an invaluable service to our users. We pledge **not to pursue legal action** against security researchers who:

- ✅ Make a good-faith effort to avoid privacy violations, data destruction, and interruption of services.
- ✅ Give us reasonable time to investigate and fix the reported issue before publicly discussing it.
- ✅ Do not exploit a vulnerability beyond the minimum necessary proof of concept.
- ✅ Comply with all applicable data protection and cybersecurity laws.

---

## 🏆 Hall of Fame & Acknowledgments

We believe in recognizing researchers who help keep AyurvedaDaily secure:

| Contributor / Researcher | Date | Description | Status |
| :--- | :--- | :--- | :--- |
| *Kishan Sah* | 2026 | Initial Architecture & Security Design | Maintained |

*(Found a verified security bug? Your name will be featured here upon patch deployment!)*

---

*Thank you for helping us maintain a safe and private holistic wellness platform for everyone!* 🌿
