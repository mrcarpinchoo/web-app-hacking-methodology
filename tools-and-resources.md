---
title: Tools & Resources Reference
tags:
  - tools
  - resources
  - reference
  - wordlists
  - payloads
created: 2026-05-27
status: active
---

# Tools & Resources Reference

A curated list of tools organized by phase. Prefer understanding a tool before using it - knowing what a tool does and why is more valuable than running it blindly.


## Reconnaissance & OSINT

| Tool            | Purpose                             | Command / Link                                        |
| --------------- | ----------------------------------- | ----------------------------------------------------- |
| **Amass**       | Subdomain enumeration               | `amass enum -brute -active -d target.com`             |
| **Subfinder**   | Passive subdomain discovery         | `subfinder -d target.com -silent`                     |
| **httprobe**    | Probe live HTTP/HTTPS hosts         | `cat subs.txt \| httprobe -c 50`                      |
| **aquatone**    | Screenshot live hosts               | `cat hosts.txt \| aquatone`                           |
| **waybackurls** | Historical URLs from WaybackMachine | `echo target.com \| waybackurls`                      |
| **gau**         | Get all URLs (multiple sources)     | `gau target.com`                                      |
| **dnsgen**      | Subdomain permutation               | `cat subs.txt \| dnsgen - \| httprobe`                |
| **anew**        | Append new lines only               | `cat new.txt \| anew old.txt`                         |
| **trufflehog**  | Secret scanning in git repos        | `trufflehog github --org=targetorg`                   |
| **shodan**      | Internet-wide scanning data         | [shodan.io](https://www.shodan.io)                    |
| **crt.sh**      | Certificate transparency search     | `curl "https://crt.sh/?q=%25.target.com&output=json"` |


## Content Discovery

| Tool             | Purpose                          | Command / Link                                                |
| ---------------- | -------------------------------- | ------------------------------------------------------------- |
| **ffuf**         | Directory/file/parameter fuzzing | `ffuf -ac -v -u https://target.com/FUZZ -w wordlist.txt`      |
| **feroxbuster**  | Recursive content discovery      | `feroxbuster -u https://target.com -w wordlist.txt`           |
| **gobuster**     | Directory/DNS/vhost brute force  | `gobuster dir -u https://target.com -w wordlist.txt`          |
| **arjun**        | HTTP parameter discovery         | `arjun -u https://target.com/endpoint`                        |
| **x8**           | Fast parameter discovery         | `x8 -u "https://target.com/endpoint" -w params.txt`           |
| **LinkFinder**   | Extract endpoints from JS        | `python3 linkfinder.py -i https://target.com/app.js -o cli`   |
| **SecretFinder** | Find secrets in JS files         | `python3 SecretFinder.py -i https://target.com/app.js -o cli` |
| **CeWL**         | Generate wordlists from target   | `cewl https://target.com -d 3 -m 5 -w wordlist.txt`           |


## Proxy & Interception

| Tool           | Purpose                      | Notes                               |
| -------------- | ---------------------------- | ----------------------------------- |
| **Burp Suite** | Web proxy, scanner, intruder | Industry standard - learn it deeply |
| **OWASP ZAP**  | Free alternative to Burp     | Good for automated scanning         |
| **mitmproxy**  | CLI-based proxy              | Useful for scripting                |

### Essential Burp Extensions

| Extension                 | Purpose                                  |
| ------------------------- | ---------------------------------------- |
| **Autorize**              | Automated authorization testing          |
| **Param Miner**           | Hidden parameter discovery               |
| **Turbo Intruder**        | High-speed fuzzing / race conditions     |
| **Logger++**              | Advanced request logging                 |
| **JS Miner**              | Extract endpoints from JS                |
| **Retire.js**             | Detect vulnerable JS libraries           |
| **InQL**                  | GraphQL testing                          |
| **HTTP Request Smuggler** | Request smuggling detection              |
| **DOM Invader**           | DOM XSS source/sink detection (built-in) |
| **Active Scan++**         | Enhanced active scanning                 |


## Vulnerability-Specific Tools

| Tool           | Vulnerability               | Command                                                      |
| -------------- | --------------------------- | ------------------------------------------------------------ |
| **sqlmap**     | SQL injection               | `sqlmap -u "https://target.com/search?q=test" --dbs --batch` |
| **jwt_tool**   | JWT attacks                 | `python3 jwt_tool.py <token> -X a`                           |
| **tplmap**     | SSTI detection/exploitation | `python3 tplmap.py -u "https://target.com/page?name=test"`   |
| **XSStrike**   | XSS detection with bypass   | `python3 xsstrike.py -u "https://target.com/search?q=test"`  |
| **dalfox**     | XSS scanner                 | `dalfox url "https://target.com/search?q=test"`              |
| **nuclei**     | Template-based scanning     | `nuclei -u https://target.com -t cves/`                      |
| **nikto**      | Web server misconfiguration | `nikto -h https://target.com`                                |
| **testssl.sh** | TLS/SSL analysis            | `testssl.sh https://target.com`                              |
| **git-dumper** | Dump exposed .git repos     | `git-dumper https://target.com/.git/ ./output/`              |
| **subjack**    | Subdomain takeover          | `subjack -w subs.txt -t 100 -ssl`                            |
| **gitleaks**   | Secret scanning             | `gitleaks detect --source=./repo -v`                         |


## Wordlists

| Wordlist                            | Use Case               | Location                                                                           |
| ----------------------------------- | ---------------------- | ---------------------------------------------------------------------------------- |
| **SecLists**                        | Everything             | [github.com/danielmiessler/SecLists](https://github.com/danielmiessler/SecLists)   |
| `raft-large-directories.txt`        | Directory fuzzing      | SecLists/Discovery/Web-Content/                                                    |
| `raft-large-files.txt`              | File fuzzing           | SecLists/Discovery/Web-Content/                                                    |
| `api-endpoints.txt`                 | API endpoint discovery | SecLists/Discovery/Web-Content/api/                                                |
| `common-api-endpoints-mazen160.txt` | API endpoints          | SecLists/Discovery/Web-Content/                                                    |
| `burp-parameter-names.txt`          | Parameter fuzzing      | SecLists/Discovery/Web-Content/                                                    |
| `top-usernames-shortlist.txt`       | Username enumeration   | SecLists/Usernames/                                                                |
| `CommonSpeak\*\*                    | Real-world wordlists   | [github.com/pentester-io/commonspeak](https://github.com/pentester-io/commonspeak) |


## Payload References

| Resource                             | Content                      | Link                                                                                                                                  |
| ------------------------------------ | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **PayloadsAllTheThings**             | Payloads for every vuln type | [github.com/swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)                                    |
| **HackTricks**                       | Techniques and payloads      | [book.hacktricks.xyz](https://book.hacktricks.xyz)                                                                                    |
| **PortSwigger Web Security Academy** | Labs + theory                | [portswigger.net/web-security](https://portswigger.net/web-security)                                                                  |
| **XSS Filter Bypass Cheat Sheet**    | XSS bypasses                 | [github.com/masatokinugawa/filterbypass](https://github.com/masatokinugawa/filterbypass/wiki/Browser's-XSS-Filter-Bypass-Cheat-Sheet) |
| **d3adend XSS**                      | XSS ghetto bypass            | [d3adend.org/xss/ghettoBypass](https://d3adend.org/xss/ghettoBypass)                                                                  |
| **Open Redirect Payloads**           | Redirect bypasses            | [github.com/cujanovic/Open-Redirect-Payloads](https://github.com/cujanovic/Open-Redirect-Payloads)                                    |
| **Awesome WAF**                      | WAF bypass research          | [github.com/0xInfection/Awesome-WAF](https://github.com/0xInfection/Awesome-WAF)                                                      |


## Learning Resources

| Resource                             | Type                     | Link                                                                                                              |
| ------------------------------------ | ------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| **OWASP WSTG 4.2**                   | Reference guide          | [owasp.org/www-project-web-security-testing-guide](https://owasp.org/www-project-web-security-testing-guide/v42/) |
| **OWASP Cheat Sheet Series**         | Quick references         | [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org)                                                  |
| **PortSwigger Web Security Academy** | Free labs                | [portswigger.net/web-security](https://portswigger.net/web-security)                                              |
| **HackerOne Hacktivity**             | Disclosed reports        | [hackerone.com/hacktivity](https://hackerone.com/hacktivity)                                                      |
| **Bug Bounty Writeups**              | Community writeups       | [medium.com/bugbountywriteup](https://medium.com/bugbountywriteup)                                                |
| **Pentester.land**                   | Newsletter + resources   | [pentester.land](https://pentester.land)                                                                          |
| **BugBountyHunter**                  | ZSeano's platform        | [bugbountyhunter.com](https://www.bugbountyhunter.com)                                                            |
| **Jhaddix TBHM**                     | Bug Hunter's Methodology | [github.com/jhaddix/tbhm](https://github.com/jhaddix/tbhm)                                                        |


## Online Utilities

| Tool                  | Purpose                   | Link                                                                                        |
| --------------------- | ------------------------- | ------------------------------------------------------------------------------------------- |
| **CyberChef**         | Encoding/decoding/crypto  | [gchq.github.io/CyberChef](https://gchq.github.io/CyberChef)                                |
| **JWT.io**            | Decode/inspect JWTs       | [jwt.io](https://jwt.io)                                                                    |
| **CSP Evaluator**     | Analyze CSP headers       | [csp-evaluator.withgoogle.com](https://csp-evaluator.withgoogle.com)                        |
| **SSL Labs**          | TLS configuration test    | [ssllabs.com/ssltest](https://www.ssllabs.com/ssltest/)                                     |
| **Security Headers**  | HTTP header analysis      | [securityheaders.com](https://securityheaders.com)                                          |
| **Burp Collaborator** | Out-of-band detection     | Built into Burp Suite Pro                                                                   |
| **interactsh**        | Free OOB alternative      | [github.com/projectdiscovery/interactsh](https://github.com/projectdiscovery/interactsh)    |
| **JSFiddle / JSBin**  | Test JS/HTML payloads     | [jsfiddle.net](https://jsfiddle.net) / [jsbin.com](https://jsbin.com)                       |
| **URL Encoder**       | URL encoding reference    | [degraeve.com/reference/urlencoding.php](http://www.degraeve.com/reference/urlencoding.php) |
| **PublicWWW**         | Search HTML/JS/CSS source | [publicwww.com](https://publicwww.com)                                                      |
| **APK Scan**          | Android APK analysis      | [apkscan.nviso.be](https://apkscan.nviso.be)                                                |
| **GraphQL Voyager**   | Visualize GraphQL schema  | [ivangoncharov.github.io/graphql-voyager](https://ivangoncharov.github.io/graphql-voyager/) |


## Bug Bounty Platforms

| Platform      | Link                                               |
| ------------- | -------------------------------------------------- |
| HackerOne     | [hackerone.com](https://www.hackerone.com)         |
| Bugcrowd      | [bugcrowd.com](https://www.bugcrowd.com)           |
| Intigriti     | [intigriti.com](https://www.intigriti.com)         |
| YesWeHack     | [yeswehack.com](https://www.yeswehack.com)         |
| Synack        | [synack.com](https://www.synack.com)               |
| OpenBugBounty | [openbugbounty.org](https://www.openbugbounty.org) |
