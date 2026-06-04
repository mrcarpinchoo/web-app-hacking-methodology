---
title: "Phase 3 - Application Mapping & Fingerprinting"
tags:
  - methodology
  - app-mapping
  - fingerprinting
  - attack-surface
phase: 3
created: 2026-05-27
status: active
---

# Phase 3 - Application Mapping & Fingerprinting

## Purpose

Before testing for vulnerabilities, understand how the application works. Map its features, data flows, entry points, and architecture. The better your mental model of the app, the more targeted and effective your testing will be.

> **ZSeano's principle:** My methodology is all about spending months on the same program with the intention of diving as deep as possible over time as I learn their web application. The trend is your friend.


## 3.1 Manual Application Walkthrough

Walk through the application as a normal user first. Don't test yet - just observe and take notes.

**Questions to answer during walkthrough:**

- What is the core feature this business is built around?
- What user roles exist? (admin, moderator, user, guest, premium)
- What data does the application handle? (PII, payments, files, messages)
- What authentication mechanisms are used? (password, OAuth, SSO, MFA)
- What third-party integrations exist? (payment processors, OAuth providers, webhooks)
- Does the mobile app behave differently from the desktop?
- Are there different features per country/region?

**Key features to map first:**

1. Registration & login flow
2. Password reset flow
3. Account settings / profile update
4. Core business feature (e.g., file upload, messaging, payments)
5. Admin/developer tools (if accessible)
6. API console or developer documentation


## 3.2 Identifying Entry Points (OWASP WSTG 4.1.6)

Entry points are anywhere user-controlled input enters the application.

**Types of entry points:**

- URL parameters (`?id=1&action=view`)
- POST body parameters (form data, JSON, XML)
- HTTP headers (`User-Agent`, `Referer`, `X-Forwarded-For`, `Host`)
- Cookies
- File uploads
- WebSocket messages
- GraphQL queries/mutations
- JSON/XML API request bodies

```bash
# In Burp Suite: browse the app with Burp running
# Check: Proxy → HTTP History
# Filter by: in-scope items only
# Look for: parameters, headers, cookies being sent

# Export all unique parameters from Burp
# Proxy → HTTP History → right-click → "Copy URLs in this host"
```

**Burp tip:** Use the "Target → Site Map" view to get a tree of all discovered content. Right-click → "Add to scope" to keep things organized.


## 3.3 Technology Stack Fingerprinting

Understanding the stack helps you choose the right payloads and know what vulnerabilities are likely.

```bash
# Response headers reveal a lot
curl -I https://target.com
# Server: Apache/2.4.41 → Apache-specific vulns
# X-Powered-By: PHP/7.4.3 → PHP-specific payloads
# X-Generator: Drupal 8 → Drupal CVEs
# Set-Cookie: PHPSESSID → PHP session handling

# Error messages - trigger a 404 or 500 and read the error
curl https://target.com/nonexistent-page-xyz

# Framework detection from URL patterns
# /wp-admin/ → WordPress
# /administrator/ → Joomla
# /_next/ → Next.js
# /rails/ → Ruby on Rails
# /actuator/ → Spring Boot (check /actuator/env, /actuator/heapdump)
```

**Common framework indicators:**

| Indicator                    | Framework            |
| ---------------------------- | -------------------- |
| `PHPSESSID` cookie           | PHP                  |
| `JSESSIONID` cookie          | Java (Tomcat/Spring) |
| `_rails_session` cookie      | Ruby on Rails        |
| `csrftoken` cookie           | Django               |
| `__RequestVerificationToken` | ASP.NET MVC          |
| `/_next/static/` paths       | Next.js              |
| `/wp-content/` paths         | WordPress            |
| `X-Powered-By: Express`      | Node.js/Express      |


## 3.4 Mapping Authentication Flows

Document every authentication mechanism:

```
[ ] Username/password login
[ ] Social OAuth (Google, Facebook, GitHub, etc.)
[ ] SSO / SAML
[ ] Magic link / passwordless
[ ] API key authentication
[ ] JWT tokens
[ ] Multi-factor authentication (TOTP, SMS, email)
```

For each OAuth provider:

- What scopes are requested?
- Where is the `redirect_uri`? Is it validated?
- Is the `state` parameter used? (CSRF protection for OAuth)
- What happens if you cancel the OAuth flow?


## 3.5 Mapping Data Flows

Trace how sensitive data moves through the application:

- Where is user input accepted?
- Where is it stored? (database, file system, cache)
- Where is it reflected back? (same page, other pages, emails, mobile app)
- Is it processed server-side or client-side?
- Is it passed to third-party services?

> **ZSeano's tip:** When signing up, note every field you fill in. Then after signup, find every place that data is reflected - profile page, emails, mobile app, API responses. Each reflection point is a potential XSS or injection vector.


## 3.6 Architecture Notes

```
[ ] Single-page application (SPA) or server-rendered?
[ ] REST API, GraphQL, or SOAP?
[ ] Microservices or monolith?
[ ] CDN in front? (Cloudflare, Akamai, Fastly)
[ ] Cloud provider? (AWS, GCP, Azure - note SSRF implications)
[ ] WebSockets used?
[ ] Third-party services? (Stripe, Twilio, SendGrid, etc.)
```


## 3.7 Application Mapping Checklist

- [ ] Walked through all major features as a normal user
- [ ] Identified all user roles and privilege levels
- [ ] Mapped all entry points (URL params, POST bodies, headers, cookies)
- [ ] Identified technology stack and framework
- [ ] Documented all authentication mechanisms
- [ ] Mapped OAuth/SSO flows
- [ ] Noted where user input is stored and reflected
- [ ] Identified third-party integrations
- [ ] Noted any feature flags or hidden/beta features


## Decision Points

| Finding                                | Next Action                                 |
| -------------------------------------- | ------------------------------------------- |
| Multiple user roles exist              | Prioritize authorization testing (Phase 5)  |
| OAuth/SSO present                      | Test for token leakage, redirect_uri bypass |
| JWT tokens used                        | Test for algorithm confusion, weak secrets  |
| GraphQL present                        | Test for introspection, batching attacks    |
| Spring Boot actuator exposed           | Check `/actuator/env`, `/actuator/heapdump` |
| Feature flags in JS (`isAdmin: false`) | Try flipping them via Burp Match & Replace  |

→ Proceed to **[Phase 4 - Authentication & Session Testing](./04-authentication-session.md)**
