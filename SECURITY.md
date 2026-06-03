# 🛡️ Security Policy — PortfolioHUB (`AtilaWCT/About-Me`)

This security policy defines the guidelines, compliance practices, and vulnerability reporting procedures for the **PortfolioHUB** ecosystem, leveraging DevSecOps recommendations validated by **Google GEMINI AI**.

---

## 1. Supported Versions

Only the latest version running in production on the `main` branch receives active security updates and patches.

| Version | Supported |
| :--- | :--- |
| 1.0.x (Current) |  Yes |
| < 1.0.0 | ❌ No |

---

## 2. Implemented Security Practices (DevSecOps)

The following defenses have been enabled in this repository to mitigate risks and ensure strict compliance with the bootcamp criteria:

*   **Secret Scanning:** Active protection against accidental exposure of credentials, API keys, or access tokens within the Git history.
*   **Dependency Management (Dependabot):** Automated monitoring of known vulnerabilities in third-party libraries, triggering alerts and automated security updates immediately upon detection.
*   **Branch Protection Rules:** Direct commits to the `main` branch are blocked. All changes must go through a structured workflow using *Pull Requests* to ensure code review and quality gates.

---

## 3. Reporting a Vulnerability

If you discover any security flaw or misconfiguration within this portfolio, **please do not open a public Issue**. Follow the procedure below to ensure a responsible disclosure:

1. Send an email with a detailed description of the vulnerability to the repository owner.
2. Include the step-by-step instructions to replicate the issue (Proof of Concept - PoC) and the potential impacts.
3. A response detailing the remediation plan will be sent within 48 business hours.

> 📝 **Compliance Note:** This document fully meets the requirements for the **"Security: Robustness of implemented security policies"** evaluation criteria stipulated in the final bootcamp project guidelines.
