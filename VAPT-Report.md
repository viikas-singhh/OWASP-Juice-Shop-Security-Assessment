
# Web Application Penetration Testing Report

## OWASP Juice Shop

---

| Attribute | Details |
|---|---|
| **Client / Target** | OWASP Juice Shop (Local Lab) |
| **Assessment Type** | Web Application Penetration Test |
| **Target URL** | `http://localhost:3000` |
| **Testing Period** | December 2026 |
| **Tester** | Vikas Singh |
| **Report Version** | 1.0 |
| **Classification** | Sanitized — Portfolio Publication |

---

## Table of Contents

1. Executive Summary
2. Scope
3. Methodology
4. Tools Used
5. Findings Summary
6. Detailed Findings
7. Conclusion
8. Appendices

---

## 1. Executive Summary

A structured Web Application Penetration Test was conducted against an instance of **OWASP Juice Shop** deployed in a local Docker container on Kali Linux.

Testing followed **OWASP WSTG v4.2**, and findings were classified using **OWASP Top 10:2021**, **CWE**, and **CVSS v3.1**.

A total of **9 vulnerabilities** were reported:

- **1 Critical:** SQL Injection authentication bypass.
- **3 High:** Privilege escalation, weak password reset, and cryptographic failure.
- **5 Medium:** IDOR, DOM XSS, business logic abuse, mass assignment, and improper error handling.

The most severe finding involves an SQL Injection vulnerability in the authentication mechanism, resulting in unauthorized administrative access.

### Severity Distribution

| Severity | Count |
|---|---:|
| Critical | 1 |
| High | 3 |
| Medium | 5 |
| Low | 0 |
| Informational | 0 |
| **Total** | **9** |

### Key Recommendations

1. Parameterize all SQL queries.
2. Implement server-side authorization checks.
3. Implement secure password recovery mechanisms.
4. Use bcrypt or Argon2id for password storage.
5. Remove sensitive information from JWT payloads.
6. Enforce allowlists for mass-assignable fields.
7. Implement centralized error handling.
8. Sanitize and safely render user-controlled input.

---

## 2. Scope

### 2.1 In Scope

| Component | Details |
|---|---|
| Target Application | OWASP Juice Shop |
| Target URL | `http://localhost:3000` |
| Environment | Local Docker Container |
| Operating System | Kali Linux |
| Network | Localhost Only |
| Testing Type | Web Application and API Security Testing |

### 2.2 Out of Scope

- External websites and third-party services.
- Denial-of-Service testing.
- Social engineering.
- Physical security.
- Systems outside the local lab environment.

---

## 3. Methodology

Testing followed the **OWASP Web Security Testing Guide (WSTG v4.2)**.

The assessment covered the following categories:

- Information Gathering
- Configuration and Deployment Management
- Identity Management Testing
- Authentication Testing
- Authorization Testing
- Session Management Testing
- Input Validation Testing
- Error Handling
- Cryptography Testing
- Business Logic Testing

### Testing Workflow

1. Application exploration and reconnaissance.
2. Application attack surface identification.
3. HTTP request and response analysis.
4. Vulnerability identification.
5. Manual vulnerability validation.
6. Evidence collection.
7. Risk and severity classification.
8. Documentation and remediation recommendations.

---

## 4. Tools Used

| Tool | Purpose |
|---|---|
| Burp Suite Professional v2024.11.1 | HTTP interception, request analysis and validation |
| Firefox Developer Tools | DOM and JavaScript analysis |
| Python 3 | Data processing and encoding |
| cURL | HTTP endpoint validation |
| Docker | Local application deployment |
| Kali Linux | Testing environment |

---

## 5. Findings Summary

| ID | Vulnerability | OWASP Top 10 | CWE | CVSS | Severity |
|---|---|---|---|---:|---|
| VAPT-01 | Improper Error Handling | A05 / A09 | CWE-209 | 5.3 | Medium |
| VAPT-02 | Broken Access Control (IDOR) | A01 | CWE-639 | 6.5 | Medium |
| VAPT-03 | SQL Injection Authentication Bypass | A03 / A07 | CWE-89 | 9.8 | Critical |
| VAPT-04 | DOM-based Cross-Site Scripting | A03 | CWE-79 | 6.1 | Medium |
| VAPT-05 | Business Logic — Negative Quantity | A04 | CWE-840 | 6.5 | Medium |
| VAPT-06 | Cryptographic Failure — MD5 Hash Disclosure | A02 | CWE-916 | 7.5 | High |
| VAPT-07 | Weak Password Reset Mechanism | A07 | CWE-640 | 8.1 | High |
| VAPT-08 | Mass Assignment — Forged Feedback | A01 / A04 | CWE-915 | 6.5 | Medium |
| VAPT-09 | Privilege Escalation — Admin Registration | A01 / A04 | CWE-269 | 8.8 | High |

---

## 6. Detailed Findings

### VAPT-01 — Improper Error Handling

| Attribute | Details |
|---|---|
| Severity | Medium |
| CVSS v3.1 | 5.3 |
| OWASP Top 10 | A05:2021 — Security Misconfiguration |
| CWE | CWE-209 |
| Affected Components | Basket, registration and profile endpoints |
| Status | Reported Confirmed |

#### Description

The application returns verbose error responses containing stack traces, internal file paths, SQL queries and internal network information.

These responses expose implementation details that should not be accessible to application users.

#### Evidence

The application disclosed:

- Sequelize database errors.
- Internal SQL query information.
- Internal application file paths.
- Express framework stack traces.
- Internal Docker network addresses.

![Improper Error Handling](Screenshots/01-Error-Handling-Challenge.png.png)

#### Impact

- Disclosure of internal application architecture.
- Exposure of database implementation details.
- Disclosure of internal network information.
- Increased risk of targeted attacks.

#### Remediation

- Implement centralized error handling.
- Return generic error messages to users.
- Store detailed errors in server-side logs.
- Disable production stack traces.
- Prevent sensitive information from appearing in HTTP responses.

---

### VAPT-02 — Broken Access Control (IDOR)

| Attribute | Details |
|---|---|
| Severity | Medium |
| CVSS v3.1 | 6.5 |
| OWASP Top 10 | A01:2021 — Broken Access Control |
| CWE | CWE-639 |
| Affected Endpoint | `GET /rest/basket/{id}` |
| Status | Reported Confirmed |

#### Description

The application fails to enforce proper object-level authorization when accessing shopping baskets.

Basket resources are identified using numeric identifiers, but the application does not adequately verify whether the requested resource belongs to the authenticated user.

#### Evidence

During testing, an authenticated lab user was able to access basket information belonging to another lab account.

The application returned an HTTP `200 OK` response and confirmed the **View Basket** challenge.

![Broken Access Control](Screenshots/02a-broken-access-control.png)

#### Impact

- Unauthorized access to customer basket information.
- Violation of user data confidentiality.
- Exposure of customer purchase information.
- Potential privacy violations.

#### Remediation

- Implement server-side object ownership validation.
- Verify authorization for every resource request.
- Return appropriate `403 Forbidden` or `404 Not Found` responses.
- Implement centralized authorization controls.
- Consider UUIDs as an additional defense-in-depth measure.

---

### VAPT-03 — SQL Injection Authentication Bypass

| Attribute | Details |
|---|---|
| Severity | Critical |
| CVSS v3.1 | 9.8 |
| OWASP Top 10 | A03:2021 — Injection |
| CWE | CWE-89 / CWE-287 |
| Affected Endpoint | `POST /rest/user/login` |
| Status | Reported Confirmed |

#### Description

The application authentication mechanism is vulnerable to SQL Injection due to improper handling of user-controlled input within database queries.

The vulnerability allows authentication checks to be bypassed, resulting in unauthorized access to administrative functionality.

#### Evidence

During local laboratory testing, the authentication endpoint returned a valid administrative session despite an incorrect password being supplied.

The application confirmed the **Login Admin** challenge.

![SQL Injection Authentication Bypass](Screenshots/03-auth-bypass-sqli.png)

#### Impact

- Unauthorized administrative access.
- Authentication bypass.
- Potential account takeover.
- Unauthorized access to sensitive application data.
- Compromise of confidentiality and integrity.

#### Remediation

- Use parameterized SQL queries.
- Use secure ORM query bindings.
- Avoid constructing SQL queries using string concatenation.
- Enforce least-privilege database permissions.
- Implement authentication monitoring.
- Validate user-controlled input.

---

### VAPT-04 — DOM-based Cross-Site Scripting

| Attribute | Details |
|---|---|
| Severity | Medium |
| CVSS v3.1 | 6.1 |
| OWASP Top 10 | A03:2021 — Injection |
| CWE | CWE-79 |
| Affected Component | Application Search Functionality |
| Status | Reported Confirmed |

#### Description

The application processes user-controlled search parameters through an unsafe DOM rendering mechanism.

Improper handling of untrusted input allows JavaScript execution within the browser context.

#### Evidence

JavaScript execution was observed within the local application during testing.

The application confirmed the **DOM XSS** challenge.

![DOM-based Cross-Site Scripting](Screenshots/04_xss_dom.png)

#### Impact

- Execution of unauthorized JavaScript.
- Potential exposure of sensitive browser-accessible data.
- Unauthorized modification of page content.
- Potential phishing and session-related attacks.

#### Remediation

- Avoid unsafe DOM sinks such as `innerHTML`.
- Use Angular's default safe interpolation.
- Apply context-aware output encoding.
- Sanitize untrusted HTML when rendering is necessary.
- Implement a restrictive Content Security Policy.
- Avoid bypassing framework security protections.

---

### VAPT-05 — Business Logic Vulnerability (Negative Quantity)

| Attribute | Details |
|---|---|
| Severity | Medium |
| CVSS v3.1 | 6.5 |
| OWASP Top 10 | A04:2021 — Insecure Design |
| CWE | CWE-840 / CWE-20 |
| Affected Endpoint | `PUT /api/BasketItems/{id}` |
| Status | Reported Confirmed |

#### Description

The application fails to enforce appropriate server-side validation for shopping basket quantities.

Negative quantity values are accepted by the application, resulting in invalid basket totals and potential abuse of the checkout process.

#### Evidence

The application accepted an invalid negative quantity and reflected the modified value in the shopping basket.

![Business Logic Vulnerability](Screenshots/05-business-logic-negative-qty.png)

#### Impact

- Manipulation of shopping basket totals.
- Violation of application business rules.
- Potential financial losses.
- Incorrect order processing.

#### Remediation

- Enforce positive integer quantity validation.
- Implement server-side business rule validation.
- Recalculate order totals on the server.
- Reject invalid or unexpected input values.
- Implement automated business logic security tests.

---

### VAPT-06 — Cryptographic Failure (Password Hash Disclosure in JWT)

| Attribute | Details |
|---|---|
| Severity | High |
| CVSS v3.1 | 7.5 |
| OWASP Top 10 | A02:2021 — Cryptographic Failures |
| CWE | CWE-916 / CWE-759 |
| Affected Component | JWT Authentication Tokens |
| Status | Reported Confirmed |

#### Description

The application includes sensitive user information, including password hashes, within JWT payloads.

The reported password hash uses an insecure MD5 hashing mechanism.

JWT payloads are Base64URL-encoded rather than encrypted by default. Consequently, sensitive information included in the payload can be decoded by anyone possessing the token.

#### Evidence

Analysis of the JWT payload revealed the following fields:

- User ID.
- Email address.
- Password hash.
- User role.

Sensitive values have been omitted from this public report.

![JWT Password Hash Disclosure](Screenshots/06-jwt-payload-hash-disclosure.png)

#### Impact

- Exposure of password hashes.
- Risk of offline password cracking.
- Potential credential compromise.
- Increased risk associated with password reuse.
- Exposure of unnecessary sensitive information.

#### Remediation

- Never include password hashes in JWT payloads.
- Use Argon2id, bcrypt or scrypt for password hashing.
- Implement unique salts for password storage.
- Minimize JWT payloads to required claims.
- Implement secure token expiration and revocation.
- Rotate affected credentials and tokens where necessary.

---

### VAPT-07 — Weak Password Reset Mechanism

| Attribute | Details |
|---|---|
| Severity | High |
| CVSS v3.1 | 8.1 |
| OWASP Top 10 | A07:2021 — Identification and Authentication Failures |
| CWE | CWE-640 |
| Affected Components | Security Questions and Password Reset |
| Status | Reported Confirmed |

#### Description

The application relies on security questions as part of its password recovery mechanism.

Security questions may contain answers that are publicly available, predictable or easily discoverable.

The password recovery mechanism does not provide sufficient identity verification.

#### Evidence

During testing, the password recovery mechanism permitted a password reset using a discoverable security question answer associated with a laboratory account.

![Weak Password Reset](Screenshots/07-weak-password-reset.png)

#### Impact

- Unauthorized password resets.
- Potential account takeover.
- Loss of account confidentiality.
- Unauthorized access to customer information.

#### Remediation

- Replace security questions with secure reset tokens.
- Use cryptographically random, single-use tokens.
- Implement short token expiration periods.
- Deliver reset tokens through verified communication channels.
- Apply rate limiting to password recovery requests.
- Notify users of password changes.
- Implement additional identity verification where appropriate.

---

### VAPT-08 — Mass Assignment (Forged Feedback)

| Attribute | Details |
|---|---|
| Severity | Medium |
| CVSS v3.1 | 6.5 |
| OWASP Top 10 | A01:2021 — Broken Access Control |
| CWE | CWE-915 |
| Affected Endpoint | `POST /api/Feedbacks/` |
| Status | Reported Confirmed |

#### Description

The feedback functionality improperly trusts client-supplied ownership attributes.

The application does not consistently associate submitted feedback with the authenticated user's identity.

This allows feedback to be incorrectly attributed to another user.

#### Evidence

During local laboratory testing, feedback was created under an identity different from that of the authenticated user.

The application confirmed the **Forged Feedback** challenge.

![Forged Feedback](Screenshots/08-forged-feedback.png)

#### Impact

- User identity spoofing.
- Unauthorized feedback attribution.
- Reputation manipulation.
- Loss of application data integrity.

#### Remediation

- Derive user identity from the authenticated session.
- Reject unauthorized ownership attributes.
- Implement strict server-side field allowlists.
- Use dedicated Data Transfer Objects (DTOs).
- Enforce authorization checks before creating resources.

---

### VAPT-09 — Privilege Escalation (Admin Registration)

| Attribute | Details |
|---|---|
| Severity | High |
| CVSS v3.1 | 8.8 |
| OWASP Top 10 | A01:2021 — Broken Access Control |
| CWE | CWE-269 / CWE-915 |
| Affected Endpoint | `POST /api/Users/` |
| Status | Reported Confirmed |

#### Description

The registration functionality fails to restrict modification of sensitive account privilege attributes.

The application improperly trusts client-controlled registration data, allowing unauthorized assignment of administrative privileges.

#### Evidence

During local laboratory testing, a newly registered account was assigned administrative privileges without an authorized administrative approval process.

The application confirmed the **Admin Registration** challenge.

![Admin Registration Privilege Escalation](Screenshots/09-admin-registration.png)

#### Impact

- Unauthorized administrative privileges.
- Vertical privilege escalation.
- Unauthorized access to administrative functionality.
- Potential compromise of application data.
- Violation of the principle of least privilege.

#### Remediation

- Assign user roles exclusively on the server.
- Reject client-supplied privilege attributes.
- Implement strict registration field allowlists.
- Assign minimum privileges to newly registered users.
- Require administrative authorization for role changes.
- Log and monitor privilege modifications.
- Implement Role-Based Access Control (RBAC).

---

## 7. Conclusion

The penetration testing assessment of OWASP Juice Shop identified nine security vulnerabilities across authentication, authorization, input validation, cryptography, error handling and business logic.

The assessment highlighted the following security weaknesses:

- Insufficient server-side authorization.
- Improper database query handling.
- Insecure password recovery mechanisms.
- Sensitive information disclosure.
- Unsafe DOM manipulation.
- Insufficient business logic validation.
- Improper privilege management.
- Unrestricted modification of sensitive object attributes.

Implementing the recommended remediation measures would significantly improve the application's security posture.

This assessment was conducted exclusively within an intentionally vulnerable local laboratory environment for educational purposes and practical cybersecurity skill development.

---

## 8. Appendices

### Appendix A — Severity Classification

The findings were classified using the Common Vulnerability Scoring System (CVSS v3.1).

| Severity | CVSS Score |
|---|---|
| Critical | 9.0–10.0 |
| High | 7.0–8.9 |
| Medium | 4.0–6.9 |
| Low | 0.1–3.9 |
| None | 0.0 |

### Appendix B — Evidence Screenshots

All evidence screenshots are stored in the `Screenshots/` directory and referenced throughout this report.

### Appendix C — References

- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Top 10:2021](https://owasp.org/Top10/2021/)
- [Common Weakness Enumeration](https://cwe.mitre.org/)
- [CVSS v3.1 Calculator](https://www.first.org/cvss/calculator/3.1)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)

---

## Disclaimer

This project was conducted against OWASP Juice Shop, an intentionally vulnerable web application deployed in an isolated local laboratory.

All testing activities were performed for educational and professional portfolio purposes. No unauthorized third-party systems were targeted.

---

**Prepared by:** Vikas Singh

**Date:** December 2026

**Report Version:** 1.0

---

**End of Report**
