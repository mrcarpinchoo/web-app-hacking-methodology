---
title: "Phase 14 - Reporting & Documentation"
tags:
  - methodology
  - reporting
  - documentation
  - bug-bounty
  - pentest
phase: 14
created: 2026-05-27
status: active
---

# Phase 14 - Reporting & Documentation

## Purpose

A vulnerability that isn't clearly communicated might as well not exist. Good reporting is what separates a professional security tester from someone who just runs tools. The report is your deliverable - make it count.

> **OWASP WSTG principle:** The quality of the technical testing is completely irrelevant if the client can't understand your findings.


## 14.1 Report Structure

### For Penetration Testing Engagements

```
1. Cover Page
   - Target name, date, tester name, classification (Confidential)

2. Executive Summary (1-2 pages, non-technical)
   - Scope and objectives
   - Overall risk rating
   - Key findings summary
   - High-level recommendations

3. Methodology
   - Testing approach used
   - Tools used
   - Limitations (time, access, out-of-scope items)

4. Findings (one section per vulnerability)
   - See finding template below

5. Appendix
   - Full request/response logs
   - Tool output
   - References
```

### For Bug Bounty Reports

Keep it concise but complete. Triagers read dozens of reports - make yours easy to action.

```
Title: [Vulnerability Type] in [Feature/Endpoint] leads to [Impact]
Example: "Stored XSS in profile bio leads to account takeover"

Sections:
- Summary (2-3 sentences)
- Steps to Reproduce
- Impact
- Proof of Concept (screenshots/video)
- Suggested Fix
```


## 14.2 Finding Template

Use this template for each vulnerability:

```markdown
## [VULN-001] Vulnerability Title

**Severity:** Critical / High / Medium / Low / Informational
**CVSS Score:** (optional) e.g., 8.1 (High)
**CWE:** e.g., CWE-79 (XSS), CWE-639 (IDOR), CWE-918 (SSRF)
**Affected URL:** https://target.com/endpoint?param=value
**Authentication Required:** Yes / No

### Description

Clear explanation of the vulnerability - what it is, why it exists,
and what an attacker could do with it.

### Steps to Reproduce

1. Log in to https://target.com with a standard user account
2. Navigate to [feature]
3. Enter the following payload: `<payload>`
4. Observe: [what happens]

### Proof of Concept

[Screenshot or video]
[Burp request/response]

### Impact

Describe the real-world impact. Be specific:

- "An attacker can steal session cookies of any user who views the
  affected profile page, leading to full account takeover."
- NOT: "This could potentially be used to do bad things."

### Remediation

- Encode output using context-appropriate encoding (HTML entity encoding for HTML context)
- Implement Content Security Policy
- Reference: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
```


## 14.3 Severity Rating Guide

### CVSS-Based (for formal engagements)

Use the [CVSS Calculator](https://www.first.org/cvss/calculator/3.1) for precise scoring.

### Impact-Based (for bug bounties)

| Severity          | Examples                                                                                                        |
| ----------------- | --------------------------------------------------------------------------------------------------------------- |
| **Critical**      | Unauthenticated RCE, SQLi with full DB dump, account takeover without user interaction                          |
| **High**          | Authenticated RCE, stored XSS on high-traffic page, SSRF to cloud metadata, IDOR on sensitive PII               |
| **Medium**        | Reflected XSS, CSRF on sensitive action, open redirect, IDOR on non-sensitive data, auth bypass with conditions |
| **Low**           | Self-XSS, clickjacking on low-impact page, missing security headers, verbose error messages                     |
| **Informational** | Best practice issues, no exploitability demonstrated                                                            |

**Factors that increase severity:**

- No authentication required
- No user interaction required
- Affects all users (not just self)
- Sensitive data exposed (PII, credentials, financial)
- Easily automated/scalable


## 14.4 Writing Good Reproduction Steps

Bad reproduction steps get reports closed as "not reproducible":

```
❌ BAD:
"Go to the profile page and enter an XSS payload."

✅ GOOD:
1. Log in at https://target.com/login with credentials:
   Username: testuser@example.com
   Password: TestPass123!
2. Navigate to https://target.com/profile/edit
3. In the "Display Name" field, enter: <img src=x onerror=alert(document.domain)>
4. Click "Save Changes"
5. Navigate to https://target.com/profile/testuser
6. Observe: An alert box appears displaying "target.com"

Note: Tested on Chrome 124.0 on Linux. The XSS also fires when any
other user views the profile page.
```


## 14.5 Note-Taking During Testing

Good notes during testing make reporting much faster.

**What to record as you test:**

```
- Interesting endpoints and parameters
- Unexpected behavior (even if not yet exploitable)
- Filters you've identified and bypass attempts
- Requests/responses worth revisiting
- Things to come back to with a fresh perspective
- Custom wordlist entries (keywords specific to this target)
```

**Note format (ZSeano's approach):**

```
[endpoint] /api/user/profile
[method] GET + POST
[params] user_id, format, include_private
[behavior] GET returns public data, POST updates profile
[interesting] POST doesn't validate user_id - possible IDOR
[tested] Changed user_id to 2 → returned user 2's private data ✓
[status] REPORTED
```


## 14.6 Bug Bounty Report Tips

- **Title matters** - triagers scan titles. Be specific: "Stored XSS in /profile/bio via display name field" beats "XSS vulnerability"
- **Show impact, don't just describe it** - a working PoC is worth 1000 words
- **One bug per report** - don't bundle multiple issues unless they're a chain
- **Mention the chain** - if you chained bugs for higher impact, explain each step
- **Be professional** - no demands, no threats, no "I'll disclose in 24 hours"
- **Follow up politely** - if no response in 2 weeks, a single polite follow-up is fine


## 14.7 Remediation References

Always include a remediation suggestion. Link to OWASP where possible:

| Vulnerability | Reference                                                                                                                             |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| XSS           | [XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)         |
| SQLi          | [SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)      |
| CSRF          | [CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)  |
| Auth          | [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)                          |
| Session       | [Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)                  |
| SSRF          | [SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) |
| File Upload   | [File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)                                |
| IDOR          | [IDOR Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)        |


## 14.8 Reporting Checklist

```
[ ] Each finding has a clear title, severity, and affected URL
[ ] Reproduction steps are numbered and specific
[ ] PoC screenshots or video included
[ ] Impact is clearly stated (not vague)
[ ] Remediation suggestion included with reference
[ ] Report reviewed for typos and clarity
[ ] Sensitive data (real user PII) redacted from screenshots
[ ] Report encrypted before sending (for formal engagements)
[ ] Version control tracked (v1.0, v1.1 with change log)
```


## 14.9 Continuous Improvement

After each engagement or program:

- What did you miss on the first pass?
- What techniques worked well?
- What new vulnerability class did you encounter?
- What would you add to your methodology?

Update this document. The methodology grows with you.
