# OWASP Juice Shop — Web Application Penetration Testing Assessment

A structured Web Application Penetration Testing (VAPT) project performed against **OWASP Juice Shop** in a local Docker lab, following the **OWASP Web Security Testing Guide (WSTG)** methodology and classified using **OWASP Top 10:2021**, **CWE**, and **CVSS v3.1**.

![Scoreboard](Screenshots/00-scoreboard.png)

---

## Project Overview

| Item | Details |
|---|---|
| **Target** | OWASP Juice Shop |
| **Environment** | Local Docker container |
| **Operating System** | Kali Linux |
| **Target URL** | `http://localhost:3000` |
| **Tools** | Burp Suite Professional, Firefox DevTools, Python 3, cURL |
| **Methodology** | OWASP WSTG v4.2 |
| **Classification** | OWASP Top 10:2021, CWE, CVSS v3.1 |
| **Scope** | Local lab only (isolated) |
| **Confirmed Findings** | 9 |

---

## Objectives

- Perform structured manual security testing against OWASP Juice Shop
- Identify, validate, and document vulnerabilities with real security impact
- Map each finding to OWASP Top 10, CWE, and CVSS v3.1
- Produce a professional VAPT report suitable for a security portfolio
- Publish sanitized evidence (tokens, cookies, and credentials redacted)

---

## Methodology

Testing followed the **OWASP WSTG** phases:

1. Information Gathering & Reconnaissance
2. Configuration & Deployment Management Testing
3. Identity Management Testing
4. Authentication Testing
5. Authorization Testing
6. Session Management Testing
7. Input Validation Testing
8. Error Handling
9. Cryptography Testing
10. Business Logic Testing

All HTTP traffic was intercepted, replayed, and modified using **Burp Suite Professional** (Proxy → Repeater → Decoder).

---

## Tools Used

- **Burp Suite Professional v2024.11.1** — interception, Repeater, Decoder
- **Firefox Developer Tools** — DOM/JS source inspection
- **Python 3** — encoding and payload crafting
- **cURL** — direct endpoint validation

---

## Findings Summary

| ID | Finding | OWASP Top 10 | CWE | CVSS v3.1 | Severity |
|---|---|---|---|---|---|
| 01 | Improper Error Handling (Stack Trace & Internal Path Disclosure) | A05 / A09 | CWE-209 | 5.3 | Medium |
| 02 | Broken Access Control — IDOR (View Another User's Basket) | A01 | CWE-639 | 6.5 | Medium |
| 03 | SQL Injection Authentication Bypass (Login Admin) | A03 / A07 | CWE-89 / CWE-287 | 9.8 | Critical |
| 04 | DOM-based Cross-Site Scripting (Search) | A03 | CWE-79 | 6.1 | Medium |
| 05 | Business Logic — Negative Quantity (Negative Order) | A04 | CWE-840 / CWE-20 | 6.5 | Medium |
| 06 | Cryptographic Failure — Unsalted MD5 Password Hash in JWT | A02 | CWE-916 / CWE-759 | 7.5 | High |
| 07 | Weak Password Reset Mechanism (OSINT Security Question) | A07 | CWE-640 | 8.1 | High |
| 08 | Mass Assignment — Forged Feedback (UserId Spoofing) | A01 / A04 | CWE-915 | 6.5 | Medium |
| 09 | Privilege Escalation — Admin Registration (Role Mass Assignment) | A01 / A04 | CWE-269 / CWE-915 | 8.8 | High |

**Severity Distribution:** 1 Critical · 3 High · 5 Medium

---

## Evidence Screenshots

All evidence is stored in [`Screenshots/`](Screenshots/) with tokens, cookies, and sensitive values redacted.

| # | Screenshot | Finding |
|---|---|---|
| 00 | `Screenshots/00-scoreboard.png` | Challenge scoreboard |
| 01 | `Screenshots/01-error-handling.png` | Improper Error Handling |
| 02 | `Screenshots/02-broken-access-control.png` | Broken Access Control (IDOR) |
| 03 | `Screenshots/03-authentication-failure-sqli-bypass.png` | SQLi Auth Bypass |
| 04 | `Screenshots/04-xss.png` | DOM XSS |
| 05 | `Screenshots/05-business-logic-negative-qty.png` | Negative Quantity |
| 06 | `Screenshots/06-jwt-payload-hash-disclosure.png` | Cryptographic Failure |
| 07 | `Screenshots/07-weak-password-reset.png` | Weak Password Reset |
| 08 | `Screenshots/08-forged-feedback.png` | Forged Feedback (Mass Assignment) |
| 09 | `Screenshots/09-admin-registration.png` | Admin Registration (Privilege Escalation) |

---

## Full Report

See [`VAPT-Report.md`](VAPT-Report.md) (or `VAPT-Report.pdf`) for the complete assessment report, including detailed descriptions, reproduction steps, evidence, impact analysis, and remediation recommendations.

---

## Key Recommendations

1. Parameterize all SQL queries and enforce least-privilege database access
2. Enforce server-side authorization on every object access
3. Replace security questions with time-bound, single-use reset tokens
4. Use bcrypt/Argon2id with per-user salts for password storage; never embed hashes in JWTs
5. Enforce strict allowlists for mass-assignable fields
6. Implement centralized error handling without stack traces
7. Sanitize and encode all user input rendered in the DOM
8. Validate all business-logic inputs (quantities, discounts, totals) server-side

---

## Disclaimer

This assessment was conducted in a **local, isolated lab environment** (`localhost:3000`) for educational and portfolio purposes only. All testing was performed against OWASP Juice Shop, an intentionally vulnerable application. No external systems were targeted. Tokens, cookies, hashes, and credentials shown in screenshots are redacted or environment-specific and invalid outside the lab.

---

## Author

**[Your Name]**  
Web Application Penetration Testing Portfolio  
[LinkedIn](https://linkedin.com/in/yourprofile) · [GitHub](https://github.com/yourusername)
