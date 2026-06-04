---
title: "Phase 12 - Automation & Continuous Monitoring"
tags:
  - methodology
  - automation
  - nuclei
  - recon
  - monitoring
  - scripting
phase: 12
created: 2026-05-27
status: active
---

# Phase 12 - Automation & Continuous Monitoring

## Purpose

Automation frees you from repetitive tasks so you can focus on manual, creative testing. The goal is not to replace manual testing - it's to ensure you never miss new assets, endpoints, or changes while you're focused elsewhere.

> **ZSeano's principle:** The last step is simply rinse & repeat. Keep running tools to check for new changes, continue to play with interesting endpoints, keep dorking, test new features as they come out. Make bug bounties work for you.


## 12.1 What to Automate

**High value to automate:**

- Subdomain enumeration (new subdomains appear regularly)
- Content discovery (new endpoints added with new features)
- JavaScript file monitoring (new code appears before features go live)
- Certificate transparency monitoring (new domains)
- GitHub secret scanning (new commits may leak credentials)

**Keep manual:**

- Business logic testing
- Chaining vulnerabilities
- Understanding application behavior
- Anything requiring context and creativity


## 12.2 Recon Automation Pipeline

```bash
#!/bin/bash
# Basic recon pipeline for a target domain
TARGET=$1
OUTPUT_DIR="./recon/$TARGET"
mkdir -p $OUTPUT_DIR

echo "[*] Running subfinder..."
subfinder -d $TARGET -silent -o $OUTPUT_DIR/subfinder.txt

echo "[*] Running amass..."
amass enum -passive -d $TARGET -o $OUTPUT_DIR/amass.txt

echo "[*] Combining and deduplicating..."
cat $OUTPUT_DIR/subfinder.txt $OUTPUT_DIR/amass.txt | sort -u > $OUTPUT_DIR/all-subdomains.txt

echo "[*] Probing for live hosts..."
cat $OUTPUT_DIR/all-subdomains.txt | httprobe -c 50 | tee $OUTPUT_DIR/live-hosts.txt

echo "[*] Taking screenshots..."
cat $OUTPUT_DIR/live-hosts.txt | aquatone -out $OUTPUT_DIR/aquatone/

echo "[*] Fetching historical URLs..."
cat $OUTPUT_DIR/all-subdomains.txt | while read sub; do
  gau $sub 2>/dev/null
done | sort -u > $OUTPUT_DIR/historical-urls.txt

echo "[*] Done. Results in $OUTPUT_DIR"
```


## 12.3 JavaScript File Monitoring

Monitor JS files for changes - new endpoints and features appear here first.

```bash
# Download all JS files from a target
cat live-hosts.txt | while read host; do
  curl -s $host | grep -oP 'src="[^"]*\.js[^"]*"' | sed 's/src="//;s/"//' | while read js; do
    curl -s "$host$js" -o "js-files/$(echo $js | md5sum | cut -d' ' -f1).js"
  done
done

# Monitor for changes (run daily via cron)
# Compare current JS files with yesterday's versions
diff old-js/ new-js/

# Use watchman or inotify for real-time monitoring
# Or use a service like ChangeDetection.io for web-based monitoring
```


## 12.4 Nuclei - Automated Vulnerability Scanning

```bash
# Install nuclei
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest

# Update templates
nuclei -update-templates

# Basic scan
nuclei -u https://target.com -t cves/ -t exposures/ -t misconfigurations/

# Scan a list of hosts
nuclei -l live-hosts.txt -t cves/ -t exposures/ -severity critical,high,medium

# Specific template categories
nuclei -u https://target.com -t technologies/     # Tech detection
nuclei -u https://target.com -t exposures/        # Exposed files/panels
nuclei -u https://target.com -t misconfigurations/ # Config issues
nuclei -u https://target.com -t subdomain-takeover/ # Takeover checks
nuclei -u https://target.com -t cves/             # Known CVEs

# Output to file
nuclei -l live-hosts.txt -t cves/ -o nuclei-results.txt -json
```


## 12.5 Certificate Transparency Monitoring

```bash
# CertSpotter - monitor for new certificates
# https://sslmate.com/certspotter/

# Free API
curl "https://certspotter.com/api/v0/certs?domain=target.com&include_subdomains=true&expand=dns_names" \
  | jq '.[].dns_names[]' | sort -u

# Set up a cron job to check daily and alert on new entries
# Compare with previous results using anew:
curl "https://certspotter.com/api/v0/certs?domain=target.com&include_subdomains=true&expand=dns_names" \
  | jq '.[].dns_names[]' -r | anew known-subdomains.txt
```


## 12.6 GitHub Monitoring

```bash
# trufflehog - scan for secrets in git history
trufflehog github --org=targetorg --only-verified

# gitleaks - scan a cloned repo
gitleaks detect --source=./repo -v

# Monitor GitHub for new commits mentioning target
# Use GitHub's search API or tools like gitrob
gitrob analyze targetorg

# Manual GitHub dorks (run regularly):
# "target.com" password
# "target.com" api_key
# "target.com" secret
# "target.com" token
# "target.com" internal
```


## 12.7 Burp Suite Automation

```bash
# Burp Suite Pro - automated scanning
# 1. Add target to scope
# 2. Right-click → Scan
# 3. Use "Audit" scan type for vulnerability detection

# Burp Suite CLI (headless scanning)
java -jar burpsuite_pro.jar \
  --project-file=project.burp \
  --config-file=scan-config.json \
  --unpause-spider-and-scanner

# Custom scan configurations:
# - Reduce false positives by tuning insertion points
# - Enable passive scanning for all traffic
# - Use active scanning only on specific endpoints
```


## 12.8 Continuous Monitoring Setup

```bash
# Recommended cron schedule:
# Daily: subdomain enumeration, cert transparency, GitHub monitoring
# Hourly: JS file change detection, new endpoint discovery
# Weekly: full nuclei scan, manual review of new findings

# Example crontab:
0 6 * * * /path/to/recon.sh target.com >> /var/log/recon.log 2>&1
0 * * * * /path/to/js-monitor.sh target.com >> /var/log/js-monitor.log 2>&1
0 6 * * 1 nuclei -l /path/to/live-hosts.txt -t cves/ -o /path/to/nuclei-weekly.txt
```


## 12.9 AI-Assisted Automation

> **AI Tips for automation:**

- **Triage findings:** Paste nuclei output into an AI and ask: _"Which of these findings are most likely to be exploitable and worth manual investigation?"_
- **Generate payloads:** _"Generate 20 XSS bypass payloads for a WAF that blocks `<script>` and `onerror=`"_
- **Analyze JS:** _"Analyze this JavaScript file and identify any security vulnerabilities, hidden endpoints, or hardcoded secrets"_
- **Write custom scripts:** _"Write a Python script that monitors a list of URLs for changes in their JavaScript files and sends a Slack notification when changes are detected"_
- **Understand patches:** _"This endpoint was patched. The original code was X, the new code is Y. What other endpoints might have the same original vulnerability?"_


## 12.10 Automation Checklist

```
[ ] Set up daily subdomain enumeration
[ ] Set up certificate transparency monitoring
[ ] Set up JS file change monitoring
[ ] Set up GitHub secret scanning
[ ] Configured nuclei for regular scans
[ ] Built custom wordlists from target-specific keywords
[ ] Set up alerts for new subdomains/endpoints
[ ] Configured Burp passive scanning for all traffic
[ ] Documented automation pipeline for this target
```

→ Proceed to **[Phase 13 - Exploitation & Chaining](./13-exploitation-chaining.md)**
