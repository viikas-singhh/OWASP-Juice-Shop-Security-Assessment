# Web Application Penetration Testing Report
## OWASP Juice Shop

---

| | |
|---|---|
| **Client / Target** | OWASP Juice Shop (Local Lab) |
| **Assessment Type** | Web Application Penetration Test |
| **Target URL** | `http://localhost:3000` |
| **Testing Period** | December 2026 |
| **Tester** | [Your Name] |
| **Report Version** | 1.0 |
| **Classification** | Sanitized — Portfolio Publication |

---

## 1. Executive Summary

A structured Web Application Penetration Test was conducted against an instance of **OWASP Juice Shop** deployed in a local Docker container on Kali Linux. Testing followed **OWASP WSTG v4.2** and findings were classified using **OWASP Top 10:2021**, **CWE**, and **CVSS v3.1**.

A total of **9 confirmed vulnerabilities** were identified:

- **1 Critical** — SQL Injection authentication bypass leading to full administrator takeover
- **3 High** — Privilege escalation via mass assignment, weak password reset via OSINT, and cryptographic failure exposing password hashes
- **5 Medium** — IDOR, DOM XSS, business logic abuse, mass assignment spoofing, and improper error handling

The most severe issue allows an unauthenticated attacker to log in as the administrator using a SQL injection payload (`admin@juice-sh.op'--`), granting full control of the application. Combined with exposed password hashes inside JWT payloads and a weak password reset mechanism, an attacker can compromise multiple accounts including administrative access.

### Severity Distribution

| Severity | Count |
|---|---|
| Critical | 1 |
| High | 3 |
| Medium | 5 |
| Low | 0 |
| **Total** | **9** |

### Key Recommendations

1. Parameterize all SQL queries and enforce least-privilege database access
2. Implement server-side authorization for all object accesses
3. Move password recovery to time-bound, single-use reset tokens
4. Use bcrypt/Argon2id with salts for password storage; never embed hashes in JWTs
5. Enforce allowlists for mass-assignable fields
6. Implement centralized error handling without stack traces
7. Sanitize and encode all user input rendered in the DOM

---

## 2. Scope

### In Scope

| Component | Details |
|---|---|
| Target Application | OWASP Juice Shop |
| Target URL | `http://localhost:3000` |
| Environment | Local Docker container |
| Operating System | Kali Linux |
| Network | Localhost only (isolated) |

### Out of Scope

- Any external host or third-party service captured inadvertently by Burp (e.g., `gator.volces.com`, `chat.deepseek.com`, `mozilla-ohttp.fastly-edge.com`)
- Denial-of-Service testing
- Social engineering
- Physical security

---

## 3. Methodology

Testing followed **OWASP WSTG v4.2** across the following categories:

- Information Gathering
- Configuration & Deployment Management
- Identity Management
- Authentication
- Authorization
- Session Management
- Input Validation
- Error Handling
- Cryptography
- Business Logic

Requests were captured and manipulated using **Burp Suite Professional** (Proxy, Repeater, Decoder). Manual testing and DOM analysis were performed via **Firefox** with developer tools.

---

## 4. Tools Used

| Tool | Purpose |
|---|---|
| Burp Suite Professional v2024.11.1 | Interception, Repeater, Decoder |
| Firefox Developer Tools | DOM / JS analysis |
| Python 3 | Payload crafting / encoding |
| cURL | Endpoint validation |

---

## 5. Findings Summary

| ID | Title | OWASP Top 10 | CWE | CVSS v3.1 | Severity |
|---|---|---|---|---|---|
| 01 | Improper Error Handling | A05 / A09 | CWE-209 | 5.3 | Medium |
| 02 | Broken Access Control — IDOR (Basket) | A01 | CWE-639 | 6.5 | Medium |
| 03 | SQL Injection Authentication Bypass | A03 / A07 | CWE-89 / CWE-287 | 9.8 | Critical |
| 04 | DOM-based XSS | A03 | CWE-79 | 6.1 | Medium |
| 05 | Business Logic — Negative Quantity | A04 | CWE-840 / CWE-20 | 6.5 | Medium |
| 06 | Cryptographic Failure — MD5 Hash in JWT | A02 | CWE-916 / CWE-759 | 7.5 | High |
| 07 | Weak Password Reset (OSINT) | A07 | CWE-640 | 8.1 | High |
| 08 | Forged Feedback — Mass Assignment | A01 / A04 | CWE-915 | 6.5 | Medium |
| 09 | Admin Registration — Privilege Escalation | A01 / A04 | CWE-269 / CWE-915 | 8.8 | High |

---

## 6. Detailed Findings

---

### Finding 01 — Improper Error Handling (Stack Trace & Internal Path Disclosure)

| Attribute | Value |
|---|---|
| **Severity** | Medium |
| **OWASP Top 10** | A05:2021 — Security Misconfiguration / A09:2021 — Security Logging & Monitoring Failures |
| **CWE** | CWE-209 — Generation of Error Message Containing Sensitive Information |
| **CVSS v3.1** | 5.3 (AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N) |
| **Affected Endpoints** | `POST /api/BasketItems/`, `POST /api/Users/`, profile routes |

**Description**
The application returns verbose error responses containing stack traces, internal file paths, SQL queries, and internal network addresses.

**Evidence**
- Duplicate `ProductId` in `POST /api/BasketItems/` returned `SequelizeUniqueConstraintError` with full SQLite SQL:
  `INSERT INTO BasketItems (ProductId,BasketId,id,quantity,createdAt,updatedAt) VALUES (...)`
- Profile route leaked `/juice-shop/build/routes/userProfile.js:81` and internal Docker IP `::ffff:172.17.0.1`
- Malformed JSON leaked the Express stack: `/juice-shop/build/server.js:358`

![Error Handling](Screenshots/01-Error-Handling-Challenge.png.png)

**Impact**
- Reveals technology stack, internal paths, and database structure
- Aids attackers in crafting targeted exploits
- Leaks internal network topology (Docker bridge IP)

**Remediation**
- Implement centralized error handling returning generic messages in production
- Log detailed errors server-side only
- Disable stack traces via `NODE_ENV=production`
- Use a consistent error response schema without internal paths

---

### Finding 02 — Broken Access Control: IDOR (View Another User's Basket)

| Attribute | Value |
|---|---|
| **Severity** | Medium |
| **OWASP Top 10** | A01:2021 — Broken Access Control |
| **CWE** | CWE-639 — Authorization Bypass Through User-Controlled Key |
| **CVSS v3.1** | 6.5 (AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N) |
| **Affected Endpoint** | `GET /rest/basket/{id}` |

**Description**
The basket resource is identified by a sequential numeric ID. The server does not verify that the requested basket belongs to the authenticated user, allowing any authenticated user to read other users' shopping baskets.

**Steps to Reproduce**
1. Log in as a normal user (e.g., `userId 26`) and capture `GET /rest/basket/6`
2. Replay the request with a different basket ID (e.g., `/rest/basket/1`)
3. Observe `200 OK` with another user's basket data

**Evidence**
Juice Shop confirmed the "View Basket" challenge; the request returned another user's basket when the ID was modified.

![Broken Access Control](Screenshots/02a-broken-access-control.png)

**Impact**
- Exposure of other users' purchase intent and basket contents
- Enables targeted social engineering or business intelligence leakage

**Remediation**
- Enforce ownership check server-side: `basket.UserId == jwt.subject`
- Return `403`/`404` when IDs do not match
- Use non-sequential identifiers (UUIDs) as defense-in-depth

---

### Finding 03 — SQL Injection Authentication Bypass (Login Admin)

| Attribute | Value |
|---|---|
| **Severity** | Critical |
| **OWASP Top 10** | A03:2021 — Injection / A07:2021 — Identification and Authentication Failures |
| **CWE** | CWE-89 — SQL Injection / CWE-287 — Improper Authentication |
| **CVSS v3.1** | 9.8 (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H) |
| **Affected Endpoint** | `POST /rest/user/login` |

**Description**
The login endpoint constructs a SQL query from user input without parameterization. A `'--` comment sequence in the email field comments out the password check, allowing authentication as any known user, including the administrator.

**Steps to Reproduce**
1. Send:
   ```json
   {"email":"admin@juice-sh.op'--","password":"wrongadmin123"}
