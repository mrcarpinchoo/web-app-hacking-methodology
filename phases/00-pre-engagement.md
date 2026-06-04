---
title: "Phase 0 - Pre-Engagement & Scoping"
tags:
  - methodology
  - pre-engagement
  - scoping
  - bug-bounty
phase: 0
created: 2026-05-27
status: active
---

# Phase 0 - Pre-Engagement & Scoping

## Purpose

Before touching a single endpoint, you need to understand the rules of the game. Skipping this phase leads to wasted effort, out-of-scope findings, and potential legal issues.


## 0.1 Define Scope

- What domains, subdomains, and IP ranges are **in scope**?
- What is explicitly **out of scope**? (e.g., third-party services, production databases, DoS testing)
- Are mobile apps, APIs, or thick clients included?
- Are there specific test accounts provided?
- What is the testing window? (time-boxed or open-ended)

> **ZSeano's tip:** When choosing a bug bounty program, prefer wide-scope programs with well-known names. Bigger companies = more teams = more chances for mistakes. Spend months on the same program rather than jumping around.


## 0.2 Understand the Program Rules

For bug bounty programs, always read the policy page carefully:

- [ ] Identify what vulnerability types are accepted (e.g., is rate limiting in scope?)
- [ ] Note any testing restrictions (no automated scanning, no account enumeration, etc.)
- [ ] Check reward tiers and what constitutes a valid report
- [ ] Understand the disclosure policy (coordinated vs. public)

**Checklist for evaluating a bug bounty program:**

- [ ] Does the team communicate directly or rely 100% on the platform?
- [ ] When was the scope last updated? (check the Updates tab)
- [ ] How do they handle chained/low-severity bugs?
- [ ] What is their average response time? (3+ months with no reply = move on)


## 0.3 Pre-Engagement Research

Before opening the target application:

1. **Search for disclosed reports** - Has anyone found bugs here before?
   ```
   site:hackerone.com "target.com"
   site:openbugbounty.org "target.com"
   target.com vulnerability writeup
   ```
2. **Search for public CVEs** - Is the target running known vulnerable software?
3. **Check GitHub** - Any leaked credentials, API keys, or source code?
   ```
   "target.com" api_key
   "target.com" password
   "target.com" secret
   ```
4. **Review past patches** - If bugs were fixed, were they fixed everywhere or just in the reported endpoint?

> **AI Tip:** Paste a disclosed HackerOne report into an AI assistant and ask: _"What other endpoints or parameters might be vulnerable to the same class of issue? What should I look for?"_ Use it to generate a targeted checklist before you start.


## 0.4 Set Up Your Environment

### Proxy Setup (Burp Suite)

- Configure browser to route traffic through Burp (`127.0.0.1:8080`)
- Install Burp CA certificate in browser
- Set scope in Burp to avoid capturing noise
- Enable logging to project file

### Recommended Burp Extensions

- **Autorize** - automated authorization testing
- **Param Miner** - discover hidden parameters
- **Logger++** - advanced request logging
- **Turbo Intruder** - high-speed fuzzing
- **JS Miner** - extract endpoints from JS files
- **Retire.js** - detect vulnerable JS libraries

### Note-Taking Setup

- Use a plain text editor (Sublime, VS Code, Obsidian) for notes
- Create a file per target: `target-notes.txt`
- Track: interesting endpoints, parameters, behaviors, things to revisit
- Start building custom wordlists from day one

### Test Accounts

- Create at least **two accounts** at different privilege levels
- Use accounts you control - never test on real user accounts
- If roles exist (admin, moderator, user, guest), create one of each


## 0.5 Define Your Testing Goals

Ask yourself before starting:

- What is the most sensitive data this application handles?
- What would be the highest-impact vulnerability here? (account takeover, data exfiltration, RCE?)
- What features are core to the business? (payments, authentication, file storage?)
- What attack surface is unique to this application?


## Decision Point

→ Scope defined and environment ready? Proceed to **[Phase 1 - Reconnaissance & OSINT](./01-recon-osint.md)**
