---
title: "Phase 1 - Reconnaissance & OSINT"
tags:
  - methodology
  - recon
  - osint
  - subdomain-enumeration
  - dorking
phase: 1
created: 2026-05-27
status: active
---

# Phase 1 - Reconnaissance & OSINT

## Purpose

Reconnaissance is about building the most complete picture of your target before you start testing. The goal is to discover assets, understand the technology stack, find historical data, and identify entry points that others may have missed.

> **Haddix's principle:** Recon is not just about finding subdomains. It's about understanding the full scope of a company's internet presence - ASNs, acquisitions, linked assets, cloud infrastructure, and leaked data.


## 1.1 Passive Reconnaissance (No Direct Interaction)

### Search Engine Dorking (Google, Bing, DuckDuckGo)

```bash
# Find indexed pages and subdomains
site:target.com

# Find login/register pages with parameters
site:target.com inurl:login inurl:&
site:target.com inurl:register inurl:&
site:target.com inurl:signup inurl:&

# Find sensitive file extensions
site:target.com ext:php
site:target.com ext:aspx
site:target.com ext:jsp
site:target.com ext:xml
site:target.com ext:bak
site:target.com ext:txt
site:target.com ext:env
site:target.com ext:log

# Find specific functionality
site:target.com inurl:upload
site:target.com inurl:api
site:target.com inurl:admin
site:target.com inurl:dashboard
site:target.com inurl:redirect
site:target.com inurl:callback

# Find open redirect parameters
site:target.com inurl:return
site:target.com inurl:returnUrl
site:target.com inurl:goto
site:target.com inurl:redirect
site:target.com inurl:next
site:target.com inurl:url

# Find exposed config/sensitive files
site:target.com "index of /"
site:target.com "wp-config"
site:target.com ".git"
```

> **Tip:** Scroll to the last page of Google results and click "repeat the search with the omitted results included" - more results appear. Also check results with a mobile user-agent as Google returns different results.

> **AI Tip:** Ask an AI: _"Generate Google dorks for finding [specific feature] on target.com"_ - useful for generating creative dork combinations you might not think of.

### Certificate Transparency Logs

Certificate transparency logs reveal subdomains without any active scanning:

```bash
# CertSpotter API
curl "https://certspotter.com/api/v0/certs?domain=target.com" | jq '.[].dns_names[]'

# crt.sh
curl "https://crt.sh/?q=%25.target.com&output=json" | jq '.[].name_value' | sort -u

# Using subfinder (passive)
subfinder -d target.com -silent
```

### ASN & IP Space Discovery (Haddix technique)

```bash
# Find ASN for a company
# Search: "target company" on https://bgp.he.net or https://www.whois.com/whois/

# Once you have the ASN, find all IP ranges
whois -h whois.radb.net -- '-i origin AS12345' | grep -Eo "([0-9.]+){4}/[0-9]+"

# Reverse IP lookup - find other sites on the same server
# https://www.yougetsignal.com/tools/web-sites-on-web-server/
```

### GitHub & Code Repository Recon

```bash
# Search GitHub for leaked secrets
# On github.com search:
"target.com" password
"target.com" api_key
"target.com" secret
"target.com" token
"target.com" apiKey
"target.com" admin_password

# Use trufflehog for automated secret scanning
trufflehog github --org=targetorg

# Use gitleaks
gitleaks detect --source=. -v
```

### Shodan & BinaryEdge

```bash
# Shodan - find exposed services
# https://www.shodan.io/
hostname:target.com
org:"Target Company"
ssl:"target.com"

# Find specific services
hostname:target.com port:8080
hostname:target.com port:8443
hostname:target.com "X-Powered-By"
```

### WaybackMachine / Historical Data

```bash
# Fetch all URLs ever indexed for a domain
curl "http://web.archive.org/cdx/search/cdx?url=*.target.com/*&output=text&fl=original&collapse=urlkey"

# Use waybackurls (TomNomNom)
echo "target.com" | waybackurls | tee wayback-urls.txt

# Use gau (GetAllUrls)
gau target.com | tee gau-urls.txt

# Combine and deduplicate
cat wayback-urls.txt gau-urls.txt | sort -u | tee all-urls.txt
```

> **ZSeano's tip:** Old files from 7 years ago may still be on the server. WaybackMachine has led to full account takeovers from forgotten endpoints. Always check historical robots.txt entries.


## 1.2 Active Reconnaissance (Direct Interaction)

### Subdomain Enumeration

```bash
# Amass - most thorough, uses many sources
amass enum -brute -active -d target.com -o amass-output.txt

# Subfinder - fast passive enumeration
subfinder -d target.com -o subfinder-output.txt

# Combine results
cat amass-output.txt subfinder-output.txt | sort -u | tee all-subdomains.txt

# Probe for live HTTP/HTTPS servers
cat all-subdomains.txt | httprobe -p http:81 -p http:3000 -p https:3000 -p http:8000 -p http:8080 -p https:8443 -c 50 | tee live-domains.txt

# DNS brute force with dnsgen (permutation-based)
cat all-subdomains.txt | dnsgen - | httprobe | tee dnsgen-live.txt

# Check for new subdomains (anew - only outputs new lines)
cat new-scan.txt | anew old-subdomains.txt | httprobe
```

### Visual Recon

```bash
# Aquatone - screenshot all live domains for visual inspection
cat live-domains.txt | aquatone -out aquatone-report/

# EyeWitness - alternative screenshotter
eyewitness --web -f live-domains.txt --no-prompt
```

### DNS Enumeration

```bash
# Zone transfer attempt (rarely works but worth trying)
dig axfr @ns1.target.com target.com

# DNS records
dig target.com ANY
dig target.com MX
dig target.com TXT   # Often reveals SPF, DMARC, verification tokens

# Reverse DNS
dig -x <IP_ADDRESS>
```


## 1.3 Technology Fingerprinting

### Web Server & Framework Detection

```bash
# Whatweb - identify technologies
whatweb https://target.com -v

# Wappalyzer - browser extension (passive, no noise)
# Install from browser extension store

# Curl headers
curl -I https://target.com
# Look for: Server, X-Powered-By, X-Generator, Set-Cookie (framework hints)
```

### WAF Detection

```bash
# wafw00f
wafw00f https://target.com

# Manual: send a basic XSS payload and observe the response
# 403 with WAF signature? Note which WAF - research known bypasses
```


## 1.4 Notes to Capture During Recon

For each target, record:

- [ ] All discovered subdomains (live and dead)
- [ ] Technology stack (language, framework, server, CDN, WAF)
- [ ] Interesting historical URLs from WaybackMachine
- [ ] Any leaked credentials or API keys found on GitHub
- [ ] ASN and IP ranges
- [ ] Interesting parameters found in indexed URLs
- [ ] Any disclosed vulnerabilities for this target


## Decision Points

| Finding                                         | Next Action                                   |
| ----------------------------------------------- | --------------------------------------------- |
| Many subdomains with login/upload functionality | Prioritize those in Phase 2                   |
| WAF detected                                    | Note WAF type, research bypass techniques     |
| Leaked API keys on GitHub                       | Immediately test if still valid (responsibly) |
| Old endpoints in WaybackMachine                 | Add to content discovery wordlist             |
| Disclosed past vulnerabilities                  | Test same class of bug across other endpoints |

→ Proceed to **[Phase 2 - Content & Attack Surface Discovery](./02-content-discovery.md)**
