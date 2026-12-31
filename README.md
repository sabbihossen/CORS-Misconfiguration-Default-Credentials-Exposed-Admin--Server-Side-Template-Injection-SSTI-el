# Web Application Security Assessment — Module 024

**Author:** Sheikh Sabbir Hossain  
**Program:** Cyber Security & Ethical Hacking Career Track — Batch 12  
**Module / Assignment:** 024 / 024  
**Submission date:** 28 December 2026  
**Focus:** CORS misconfiguration, authentication weaknesses, SSTI, and command-execution risk

---

## Executive Summary

This portfolio documents practical web-application security exercises completed in intentionally vulnerable or explicitly authorized lab environments. The source assignment records successful demonstrations of:

- **CORS misconfiguration:** arbitrary-origin reflection with credentialed requests, and a separate case in which the application trusted the `null` origin.
- **Weak/default credentials:** successful authentication to DVWA using its documented lab credentials, with Burp Suite Intruder response analysis.
- **SSH credential testing:** a Metasploit SSH login scanner exercise against a private lab host, with a successful SSH session reported in the assignment.
- **Server-Side Template Injection (SSTI):** expression evaluation and command-execution demonstrations involving ERB, Tornado, and FreeMarker template engines.

The assignment cover also lists **OS Command Injection** as a topic. However, the body of the supplied 32-page document does not contain a separate OS Command Injection task, methodology, finding, or evidence section. This repository therefore does **not** claim an independent OS Command Injection assessment. Command execution is documented only where the SSTI labs explicitly demonstrate it.

> **Scope and ethics:** All active testing described here was performed in PortSwigger Web Security Academy, DVWA, or the private lab environment identified in the assignment. These techniques must only be used where explicit authorization exists.

## Assessment Overview

| Area | Environment / technology | Recorded outcome |
|---|---|---|
| CORS — arbitrary origin reflection | PortSwigger Web Security Academy | Solved; credentialed account-data read demonstrated |
| CORS — trusted `null` origin | PortSwigger Web Security Academy | Exploitation successful; account data/API key exposure demonstrated |
| Default credentials / exposed DVWA panel | DVWA on authorized lab | Successful authentication using `admin:password` |
| SSH credential testing | Metasploit `auxiliary/scanner/ssh/ssh_login` | Successful SSH authentication and shell session reported |
| SSTI — ERB | PortSwigger Web Security Academy | `7*7` evaluated to `49`; lab objective completed |
| SSTI — Tornado | PortSwigger Web Security Academy | Template expression evaluated to `49`; command-execution objective completed |
| SSTI — FreeMarker | PortSwigger Web Security Academy | `${7*7}` evaluated to `49`; documented Execute utility used in lab objective |
| OS Command Injection | Listed on assignment cover | No separate task evidence in supplied document |

## 1. CORS Misconfiguration

### 1.1 Arbitrary Origin Reflection with Credentials

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Recorded status:** Solved

The first lab demonstrated an unsafe CORS policy in which the application reflected an arbitrary request `Origin` in `Access-Control-Allow-Origin` while also permitting credentialed cross-origin requests.

The assignment describes this workflow:

1. Open the PortSwigger lab and its assigned Exploit Server.
2. Create a JavaScript proof of concept using `XMLHttpRequest`.
3. Set `withCredentials = true`.
4. Request the authenticated `/accountDetails` endpoint.
5. Deliver the exploit through the lab-provided mechanism.
6. Review the Exploit Server access log for the victim-browser request and returned data.

**Recorded evidence:** the source report states that the response was `200 OK`, the username `administrator` was returned, and an API key was captured. Sensitive key material is intentionally redacted from the repository screenshots.

**Security significance:** when a browser is allowed to send credentials and read a sensitive response from an untrusted origin, an attacker-controlled site may be able to read data belonging to an authenticated user. The risk depends on the affected endpoint, browser credential behavior, and the application's authentication model.

### 1.2 Trusted `null` Origin

**Platform:** PortSwigger Web Security Academy  
**Recorded status:** Exploitation successful

The second lab tested whether the application trusted a `null` origin. The assignment records this request header:

```http
Origin: null
```

The observed response was:

```http
HTTP/2 200 OK
Access-Control-Allow-Origin: null
Access-Control-Allow-Credentials: true
```

The lab proof of concept used a sandboxed iframe to create a `null` origin and a credentialed cross-origin request to `/accountDetails`. The report states that the victim request returned account information, including the API key.

**Recommended controls**

- Use an explicit allowlist of trusted origins.
- Do not reflect arbitrary `Origin` values.
- Do not trust `null` unless there is a documented and narrowly controlled requirement.
- Allow credentialed CORS only for specific trusted origins.
- Apply server-side authorization to every sensitive endpoint; CORS is not an authorization mechanism.
- Avoid exposing secrets in browser-readable responses unless the requesting application genuinely needs them.

## 2. Default Credentials and Exposed Admin Panel — DVWA

**Platform:** Damn Vulnerable Web Application (DVWA)  
**Environment:** Kali Linux / Metasploitable-2 lab  
**Tool:** Burp Suite, including Intruder  
**Recorded outcome:** Successful authentication

The assignment tested the DVWA login interface for weak/default credentials and used Burp Suite Intruder to analyze authentication responses.

### Methodology recorded

1. Identify the DVWA login interface in the authorized lab.
2. Test the default lab credential pair `admin:password`.
3. Intercept the login request with Burp Suite.
4. Configure Intruder to test the supplied username/password combinations against the DVWA Brute Force module.
5. Compare HTTP status codes, response lengths, and application messages.
6. Verify the successful authentication response.

### Finding

The assignment reports a successful authentication response with:

- Username: `admin`
- Password: `password`
- HTTP status: `200 OK`
- Response length: `4980`
- Application message: `Welcome to the password protected area admin`

This is evidence of weak credentials in the deliberately vulnerable DVWA environment, not evidence that an unrelated production application uses the same credentials.

### Security impact

Weak credentials combined with insufficient brute-force defenses may enable unauthorized administrative access, account compromise, sensitive-data exposure, and unauthorized changes to application data.

### Recommended controls

- Remove or force rotation of all default credentials before deployment.
- Enforce appropriate password policy and breached-password screening.
- Add MFA for administrative and other high-impact accounts.
- Apply rate limiting and progressive delays to authentication attempts.
- Use carefully designed lockout or risk-based controls to reduce brute-force abuse without enabling easy denial of service.
- Monitor repeated failures, unusual login patterns, and successful logins after suspicious failure bursts.
- Restrict administrative interfaces to trusted networks or approved identity-aware access paths.

## 3. Additional Evidence — SSH Credential Testing

**Tool:** Metasploit Framework  
**Module:** `auxiliary/scanner/ssh/ssh_login`  
**Target recorded in assignment:** `192.168.5.131:22`

The assignment reports that the SSH login scanner identified valid credentials on the authorized private lab host and opened an SSH session, providing access to a remote Linux shell.

This is documented as a lab observation. The report does not provide a production-system assessment or a broader SSH hardening review.

**Defensive recommendations:** disable password authentication where operationally feasible, use strong key-based authentication, prohibit shared/default accounts, restrict SSH network exposure, apply MFA or an identity-aware access gateway where appropriate, and monitor authentication logs for repeated failures and unexpected successful sessions.

## 4. Server-Side Template Injection (SSTI)

SSTI occurs when untrusted input is interpreted as part of a server-side template rather than treated as ordinary data. The assignment contains three PortSwigger labs using different template engines and contexts.

### 4.1 ERB — Basic SSTI

**Template engine:** ERB (Embedded Ruby)  
**Recorded status:** Lab solved

The report identified a user-controlled `message` parameter and tested the expression:

```erb
<%= 7*7 %>
```

The URL-encoded expression was sent through Burp Suite Repeater. The server returned `49`, confirming server-side template evaluation.

The assignment then used the lab's predefined objective payload to remove the lab file `/home/carlos/morale.txt`. This destructive action is described only as part of the intentionally vulnerable PortSwigger exercise; it is not a general-purpose testing recommendation.

**Impact described by the assignment:** depending on engine behavior and process privileges, SSTI can expose server-side data, modify files, or escalate to operating-system command execution.

### 4.2 Tornado — SSTI in Code Context

**Template engine:** Tornado  
**Recorded status:** Lab objective completed

The assignment describes changing the blog-post author display preference, capturing the `POST /my-account/change-blog-post-author-display` request, and testing the parameter with:

```text
user.name}}{{7*7}}
```

The rendered comment page displayed `49`, confirming template evaluation in the code context. The report then describes obtaining a fresh CSRF token and using the lab-provided Tornado/Python command-execution objective.

**Key lesson:** template context matters. A value inserted into a template expression or code context can behave differently from a value safely rendered as plain text.

### 4.3 FreeMarker — SSTI Using Documentation

**Template engine:** FreeMarker  
**Recorded status:** Lab solved

The assignment describes access to a product template editor using the lab account, followed by a mathematical probe:

```text
${7*7}
```

The preview returned `49`, identifying FreeMarker-style expression evaluation. The report then used the FreeMarker `Execute` utility in the authorized lab objective to demonstrate command execution.

**Key lesson:** powerful template utilities and object access can turn an injection primitive into server-side command execution when dangerous functionality is exposed to attacker-controlled templates.

### SSTI remediation

- Never concatenate untrusted input into template source code.
- Pass user input as data variables to a trusted, precompiled template.
- Use context-appropriate escaping and safe rendering APIs.
- Restrict or remove dangerous template utilities, object access, and reflection features.
- Apply template sandboxing where supported and verify its limits.
- Run application workers with least-privilege OS permissions.
- Keep template engines and dependencies patched.
- Log template errors and suspicious expression patterns without logging secrets.

## 5. OS Command Injection — Source Coverage Note

Although **OS Command Injection** appears on the assignment cover, the supplied report does not include a standalone task section or independent evidence for this vulnerability class. The ERB, Tornado, and FreeMarker SSTI labs do document server-side command execution through template injection, which is a distinct root cause and should not be mislabeled as a separate OS Command Injection finding.

A dedicated OS Command Injection assessment would need its own target/context, input point, safe validation methodology, proof of impact, evidence, and remediation. It is intentionally marked as **not separately evidenced** here.

## 6. Tools and Platforms

- Kali Linux
- Burp Suite and Burp Suite Intruder / Repeater
- PortSwigger Web Security Academy
- Damn Vulnerable Web Application (DVWA)
- Metasploitable-2
- Metasploit Framework
- Web browser

## 7. Evidence Gallery

The screenshots below are selected from the supplied assignment. API-key values visible in source screenshots have been redacted before publication.

| Evidence | Description |
|---|---|
| [Page 05](evidence/page-05.png) | CORS basic-origin-reflection PoC and solved lab |
| [Page 06](evidence/page-06.png) | CORS lab response/access-log evidence; sensitive value redacted |
| [Page 07](evidence/page-07.png) | Trusted `null` origin lab overview |
| [Page 08](evidence/page-08.png) | `Origin: null` and credentialed CORS response headers |
| [Page 09](evidence/page-09.png) | Trusted-null-origin remediation and lab evidence |
| [Page 10](evidence/page-10.png) | Account-data exposure screenshot; API key redacted |
| [Page 11](evidence/page-11.png) | Trusted-null-origin solved status and lab description |
| [Page 14](evidence/page-14.png) | DVWA successful authentication response |
| [Page 15](evidence/page-15.png) | Intruder evidence and authentication recommendations |
| [Page 16](evidence/page-16.png) | DVWA conclusion and SSH testing description |
| [Page 17](evidence/page-17.png) | Metasploit SSH session evidence |
| [Page 18](evidence/page-18.png) | SSH scanner configuration and successful session |
| [Page 22](evidence/page-22.png) | ERB SSTI conclusion and solved lab screenshot |
| [Page 23](evidence/page-23.png) | ERB lab terminal/request evidence |
| [Page 24](evidence/page-24.png) | ERB SSTI test methodology |
| [Page 25](evidence/page-25.png) | ERB lab completion evidence |
| [Page 26](evidence/page-26.png) | ERB impact and Tornado SSTI workflow |
| [Page 27](evidence/page-27.png) | Tornado SSTI / lab objective evidence |
| [Page 28](evidence/page-28.png) | Tornado payload evidence |
| [Page 29](evidence/page-29.png) | Tornado explanation, impact, and remediation |
| [Page 30](evidence/page-30.png) | FreeMarker expression and documented lab objective |
| [Page 31](evidence/page-31.png) | FreeMarker explanation and impact |

## 8. Limitations and Reporting Integrity

- The work is based on the supplied 32-page assignment document.
- Lab outcomes are reported as described in that document; they are not independent retests.
- The CORS and SSTI exercises are PortSwigger Academy labs, and the credential exercises are described as authorized DVWA/private-lab activity.
- No production target is claimed.
- No standalone OS Command Injection assessment is evidenced in the source.
- Secrets shown in selected screenshots have been redacted for portfolio publication.

## 9. References

1. [PortSwigger Web Security Academy — Cross-origin resource sharing (CORS)](https://portswigger.net/web-security/cors)
2. [PortSwigger Web Security Academy — Server-side template injection](https://portswigger.net/web-security/server-side-template-injection)
3. [PortSwigger — Burp Suite Intruder documentation](https://portswigger.net/burp/documentation/desktop/tools/intruder)
4. [Damn Vulnerable Web Application (DVWA)](https://github.com/digininja/DVWA)
5. [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
6. [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)
7. [Rapid7 Metasploit Framework — SSH login scanner](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/ssh/ssh_login.md)

---

**Author:** Sheikh Sabbir Hossain  
**Portfolio focus:** Web Application Security · Vulnerability Research · Offensive Security · Security Testing
