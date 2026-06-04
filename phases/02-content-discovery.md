---
title: "Phase 2 - Content & Attack Surface Discovery"
tags:
  - methodology
  - content-discovery
  - fuzzing
  - javascript-analysis
  - parameter-discovery
phase: 2
created: 2026-05-27
status: active
---

# Phase 2 - Content & Attack Surface Discovery

## Purpose

Find hidden endpoints, directories, files, parameters, and JavaScript-exposed functionality that aren't linked from the visible UI. The more attack surface you map, the more bugs you find.

> **ZSeano's principle:** I'm trying to find new content, parameters, and functionality to poke at. Websites change every day and you want to be the first to know about new changes, as well as peeking into the website's history.


## 2.1 Directory & File Fuzzing

### FFuF (Fuzz Faster U Fool) - Primary Tool

```bash
# Basic directory fuzzing
ffuf -ac -v -u https://target.com/FUZZ -w /path/to/SecLists/Discovery/Web-Content/raft-medium-directories.txt

# File fuzzing with extensions
ffuf -ac -v -u https://target.com/FUZZ -w /path/to/SecLists/Discovery/Web-Content/raft-medium-files.txt -e .php,.aspx,.jsp,.bak,.txt,.xml,.json,.env,.log

# Subdirectory fuzzing (recursive)
ffuf -ac -v -u https://target.com/api/FUZZ -w wordlist.txt -recursion -recursion-depth 2

# POST parameter fuzzing
ffuf -u https://target.com/login -X POST -d "username=FUZZ&password=test" -w usernames.txt -mc 200,302

# Virtual host fuzzing
ffuf -u https://target.com -H "Host: FUZZ.target.com" -w subdomains.txt -mc 200,301,302,403

# Filter by response size to reduce noise
ffuf -ac -v -u https://target.com/FUZZ -w wordlist.txt -fs 1234
```

### Wordlist Strategy

Don't blindly use generic wordlists. Build target-specific ones:

```bash
# Start with SecLists
/SecLists/Discovery/Web-Content/raft-large-directories.txt
/SecLists/Discovery/Web-Content/raft-large-files.txt
/SecLists/Discovery/Web-Content/common.txt

# Generate wordlists from target content (CeWL)
cewl https://target.com -d 3 -m 5 -w target-wordlist.txt

# CommonSpeak - wordlists from real-world data
# https://github.com/pentester-io/commonspeak

# Build your own from notes:
# Every endpoint, parameter name, and keyword you find → add to custom wordlist
```

> **AI Tip:** Paste a list of discovered endpoints into an AI and ask: _"Based on these endpoints, what other related paths or parameters would you expect to exist on this application?"_ Use the output to extend your wordlist.


## 2.2 robots.txt, Sitemap & HTML Source Analysis

### HTML Comments & Information Leakage

> Source: Jamie O'Hare Abertay Web App Hacking Lab

HTML comments are stripped from the rendered view but remain in the transmitted source. Credentials, API keys, and internal URLs are frequently left in comments during development.

```bash
# View page source for comments
curl -s https://target.com | grep -i "<!--"
# Or: Ctrl+U / Cmd+U in browser

# Automated scanning for credential patterns in HTML source
# Burp Suite and nikto search for these as a first pass

# Secrets-scanning tools to run before deployment:
# truffleHog, git-secrets
```

### robots.txt & Sitemap

```bash
# Check robots.txt on every subdomain
curl https://target.com/robots.txt
curl https://subdomain.target.com/robots.txt

# Sitemap
curl https://target.com/sitemap.xml
curl https://target.com/sitemap_index.xml

# Automate across all live subdomains with Burp Intruder
# Set position: https://§subdomain§.target.com/robots.txt
# Load subdomain list as payload
```

> **ZSeano's tip:** robots.txt contains endpoints the owner does NOT want indexed - which is exactly what you want to find. It's a great indicator of whether a subdomain is worth deeper scanning.


## 2.3 JavaScript File Analysis

JavaScript files are goldmines - they often contain hidden endpoints, API routes, tokens, and developer comments.

```bash
# Extract all JS file URLs from a page
curl -s https://target.com | grep -oP 'src="[^"]*\.js[^"]*"' | sed 's/src="//;s/"//'

# LinkFinder - extract endpoints from JS files
python3 linkfinder.py -i https://target.com/app.js -o cli

# Run LinkFinder on all JS files
cat all-urls.txt | grep "\.js$" | while read url; do
  python3 linkfinder.py -i "$url" -o cli 2>/dev/null
done | sort -u | tee js-endpoints.txt

# SecretFinder - find secrets in JS files
python3 SecretFinder.py -i https://target.com/app.js -o cli

# JS Miner (Burp extension) - passive, runs automatically
```

**What to look for in JS files:**

- API endpoints (`/api/v1/`, `/internal/`, `/admin/`)
- Hardcoded tokens, API keys, passwords
- Feature flags (`isAdmin: false`, `betaEnabled: false`)
- Developer comments with endpoint hints
- GraphQL queries and mutations
- WebSocket URLs

> **ZSeano's tip:** Some targets use a unique `.js` file per endpoint. Discovering this pattern means you can monitor each JS file for changes and test features before they're publicly released.


## 2.4 Parameter Discovery

Hidden parameters can unlock functionality, bypass filters, or expose vulnerabilities.

```bash
# Param Miner (Burp extension) - best tool for this
# Right-click request → Extensions → Param Miner → Guess params

# Arjun - standalone parameter discovery
arjun -u https://target.com/endpoint -m GET
arjun -u https://target.com/endpoint -m POST

# x8 - fast parameter discovery
x8 -u "https://target.com/endpoint" -w /path/to/params-wordlist.txt

# Manual: look for parameters in:
# - HTML <input> name/id attributes
# - JavaScript variable names (var userId = "")
# - API documentation
# - Other requests in Burp history
```

**Common hidden parameters to always try:**

```
debug, test, admin, id, user_id, uid, account, token, key, secret,
redirect, return, url, next, goto, callback, ref, source, lang,
format, output, type, action, mode, view, page, limit, offset
```


## 2.5 API Endpoint Discovery

```bash
# Common API paths to fuzz
ffuf -u https://target.com/FUZZ -w /SecLists/Discovery/Web-Content/api/api-endpoints.txt

# Version discovery
ffuf -u https://api.target.com/FUZZ -w versions.txt
# Try: v1, v2, v3, api, rest, graphql, swagger, openapi

# Swagger/OpenAPI spec discovery
curl https://target.com/swagger.json
curl https://target.com/openapi.json
curl https://target.com/api-docs
curl https://target.com/swagger-ui.html
curl https://target.com/v2/api-docs

# GraphQL introspection
curl -X POST https://target.com/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "{ __schema { types { name } } }"}'
```


## 2.6 Mobile App Analysis

Mobile apps often use different codebases with less security hardening.

```bash
# Decompile APK
apktool d target.apk -o target-decompiled/

# Search for hardcoded strings
grep -r "api_key\|password\|secret\|token\|endpoint" target-decompiled/

# Online APK scanner
# https://apkscan.nviso.be/

# Use MobSF for automated analysis
# https://github.com/MobSF/Mobile-Security-Framework-MobSF

# Intercept mobile traffic with Burp
# Set proxy on device, install Burp CA cert
```

> **ZSeano's tip:** I've found lots of stored XSS from simply signing up via the mobile app rather than desktop. No filtering done! The mobile team is often less security-aware than the desktop team.


## 2.7 Content Discovery Checklist

- [ ] Fuzzed directories and files on main domain
- [ ] Fuzzed directories and files on all live subdomains
- [ ] Checked robots.txt and sitemap.xml on all subdomains
- [ ] Extracted and analyzed all JavaScript files
- [ ] Ran parameter discovery on key endpoints
- [ ] Checked for Swagger/OpenAPI/GraphQL specs
- [ ] Pulled historical URLs from WaybackMachine and gau
- [ ] Analyzed mobile app (if in scope)
- [ ] Built custom wordlist from discovered keywords


## Decision Points

| Finding                                 | Next Action                                        |
| --------------------------------------- | -------------------------------------------------- |
| Admin panel discovered                  | Test for default credentials, auth bypass          |
| Swagger/OpenAPI spec found              | Map all endpoints, test each for auth/authz issues |
| JS file with API keys                   | Test if keys are still valid                       |
| Hidden parameters discovered            | Test for injection, IDOR, logic flaws              |
| Old WaybackMachine endpoints still live | Test for vulnerabilities in legacy code            |

→ Proceed to **[Phase 3 - Application Mapping & Fingerprinting](./03-app-mapping.md)**
