---
title: "Phase 11 - Misconfiguration & Infrastructure Testing"
tags:
  - methodology
  - misconfiguration
  - security-headers
  - cloud-storage
  - subdomain-takeover
  - information-disclosure
phase: 11
created: 2026-05-27
status: active
---

# Phase 11 - Misconfiguration & Infrastructure Testing

## Purpose

Misconfigurations are often the easiest wins - exposed admin panels, missing security headers, default credentials, and overly permissive cloud storage. These don't require complex exploitation, just knowing what to look for.


## 11.1 HTTP Security Headers

```bash
# Check all security headers
curl -I https://target.com

# Headers to look for:
```

| Header                            | Purpose                        | Missing = Risk    |
| --------------------------------- | ------------------------------ | ----------------- |
| `Strict-Transport-Security`       | Force HTTPS                    | Downgrade attacks |
| `Content-Security-Policy`         | Restrict resource loading      | XSS amplification |
| `X-Frame-Options`                 | Prevent clickjacking           | Clickjacking      |
| `X-Content-Type-Options: nosniff` | Prevent MIME sniffing          | Content injection |
| `Referrer-Policy`                 | Control Referer header         | Info leakage      |
| `Permissions-Policy`              | Restrict browser features      | Feature abuse     |
| `Cache-Control`                   | Prevent sensitive data caching | Data exposure     |

```bash
# Automated header check
# Use: https://securityheaders.com/
# Or: nikto -h https://target.com
```


## 11.2 TLS/SSL Configuration

```bash
# Check TLS configuration
# Use: https://www.ssllabs.com/ssltest/

# Command line
nmap --script ssl-enum-ciphers -p 443 target.com
testssl.sh https://target.com

# Look for:
# - TLS 1.0/1.1 still supported (deprecated)
# - Weak cipher suites (RC4, DES, 3DES)
# - Missing HSTS header
# - Certificate expiry
# - Self-signed certificate
# - Mixed content (HTTP resources on HTTPS page)
```


## 11.3 Exposed Admin & Sensitive Panels

```bash
# Common admin paths
/admin
/admin/
/administrator
/admin.php
/admin/login
/wp-admin/
/manager/
/management/
/console
/dashboard
/panel
/cpanel
/phpmyadmin
/pma
/adminer
/adminer.php
/jenkins
/jira
/confluence
/grafana
/kibana
/elasticsearch
/solr

# Spring Boot Actuator endpoints
/actuator
/actuator/env
/actuator/heapdump
/actuator/mappings
/actuator/beans
/actuator/configprops
/actuator/logfile
/actuator/shutdown   # POST to this = shutdown the app

# Debug endpoints
/debug
/trace
/server-status      # Apache
/server-info        # Apache
/nginx_status       # Nginx
```


## 11.4 Default Credentials

> Source: Jamie O'Hare Abertay Web App Hacking Lab

Default credentials are the first thing automated scanners and attackers try — always change them before deployment. Shodan and similar tools index thousands of internet-facing devices still running vendor defaults. Tools like Hydra and Medusa automate default-credential testing against common services (SSH, RDP, HTTP portals).

A forced password-change flow on first login prevents default credentials from surviving into production. Secrets scanning in CI/CD pipelines should flag hardcoded credentials in seed files and configuration.

If you find an admin panel or third-party software, try default credentials:

```
admin:admin
admin:password
admin:123456
admin:admin123
root:root
root:toor
administrator:administrator
test:test
guest:guest

# Application-specific defaults:
# Jenkins: admin:admin
# Tomcat: tomcat:tomcat, admin:admin
# Grafana: admin:admin
# Kibana: elastic:changeme
# phpMyAdmin: root:(empty)
# Jira: admin:admin
```


## 11.5 Debug & Maintenance Bypass

> Source: Jamie O'Hare Abertay Web App Hacking Lab

Debug and maintenance routes left enabled in production are a form of security misconfiguration (OWASP A05). Response headers leak server internals — always review headers in Burp Suite or DevTools on any target.

**Testing approach:**
1. Log in with any credentials and examine the full server response — not just the body
2. Look for headers like `X-Debug-Info`, `X-Internal`, or custom diagnostic headers
3. Query parameters are part of the request surface — test common debug params

**Common debug parameters to try:**

```
?debug=1
?debug=true
?test=true
?admin=1
?maintenance=1
?diag=1
?verbose=1
```

Maintenance bypass mechanisms should not exist in production code at all — use infrastructure-level controls (VPN, IP allowlist) for break-glass access.


## 11.6 Cloud Storage Misconfiguration

```bash
# AWS S3 bucket enumeration
# Common bucket naming patterns:
target-com
target.com
target-assets
target-backup
target-dev
target-staging
target-prod
target-uploads
target-static

# Test bucket access
aws s3 ls s3://target-com --no-sign-request
aws s3 ls s3://target-assets --no-sign-request

# Check if bucket allows public listing
curl https://target-com.s3.amazonaws.com/
curl https://s3.amazonaws.com/target-com/

# GCP Storage
curl https://storage.googleapis.com/target-com/

# Azure Blob Storage
curl https://target.blob.core.windows.net/public/
```


## 11.7 Information Disclosure

```bash
# Error messages - trigger errors to reveal stack traces
GET /nonexistent-page
POST /api/endpoint with malformed JSON
Send unexpected data types

# Version disclosure
curl -I https://target.com
# Server: Apache/2.4.41 (Ubuntu)
# X-Powered-By: PHP/7.4.3

# Source code exposure
/.git/
/.git/config
/.git/HEAD
/.svn/
/.env
/.env.local
/.env.production
/config.php
/config.yml
/database.yml
/settings.py
/web.config
/app.config
/backup.zip
/backup.tar.gz
/dump.sql

# Check .git exposure
git-dumper https://target.com/.git/ ./dumped-repo/
```


## 11.8 Subdomain Takeover

```bash
# Check for dangling DNS records pointing to unclaimed services
# Common services vulnerable to takeover:
# GitHub Pages, Heroku, Netlify, Vercel, AWS S3, Azure, Fastly

# Use subjack or nuclei
subjack -w subdomains.txt -t 100 -timeout 30 -o results.txt -ssl
nuclei -l subdomains.txt -t subdomain-takeover/

# Manual check: if a subdomain returns a "404 Not Found" from a cloud provider
# or "There isn't a GitHub Pages site here" → potentially claimable
```


## 11.9 HTTP Request Smuggling

```bash
# Test for HTTP request smuggling
# Use Burp's HTTP Request Smuggler extension (James Kettle)

# Manual CL.TE test:
POST / HTTP/1.1
Host: target.com
Content-Length: 13
Transfer-Encoding: chunked

0

SMUGGLED

# Manual TE.CL test:
POST / HTTP/1.1
Host: target.com
Content-Length: 3
Transfer-Encoding: chunked

8
SMUGGLED
0
```


## 11.10 Misconfiguration Checklist

```
[ ] Checked all HTTP security headers
[ ] Checked TLS configuration (SSLLabs)
[ ] Fuzzed for admin/management panels
[ ] Tested default credentials on discovered panels
[ ] Checked for exposed .git, .env, config files
[ ] Checked cloud storage buckets for public access
[ ] Checked for subdomain takeover
[ ] Checked Spring Boot Actuator endpoints
[ ] Checked for verbose error messages / stack traces
[ ] Checked server version disclosure in headers
[ ] Tested HTTP request smuggling (Burp extension)
[ ] Checked for open ports beyond 80/443 (from Shodan/nmap)
```


## Decision Points

| Finding                     | Next Action                                    |
| --------------------------- | ---------------------------------------------- |
| Admin panel found           | Test default creds, auth bypass, functionality |
| .git exposed                | Dump repo with git-dumper, search for secrets  |
| .env exposed                | Check for DB credentials, API keys             |
| S3 bucket public            | Check for sensitive files, test write access   |
| Subdomain takeover possible | Claim the service, demonstrate impact          |
| Actuator /env exposed       | Look for credentials, internal URLs            |

→ Proceed to **[Phase 12 - Automation & Continuous Monitoring](./12-automation.md)**
