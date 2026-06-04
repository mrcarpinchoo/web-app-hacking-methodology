# Lab Notes

> Source: Jamie O'Hare Abertay Web App Hacking Lab

---

# Lab Notes — Authentication Lifecycle

## What the server does on login

```
POST /login → credentials verified
 → token = crypto.randomBytes(24).toString('hex')
 → sessions.set(token, { userId, createdAt, expiresAt, active: true })
 → Set-Cookie: session_id=<token>; SameSite=Lax; Max-Age=1800
```

The cookie holds a **reference** to the session — not the session data itself. The data lives on the server.

## What the browser does automatically

After login, your browser attaches the session cookie to every request to that origin:

```
GET /profile
Cookie: session_id=<token> ← browser adds this, zero code required
```

The server looks up the token in its session store to identify you.

## What happens on logout

```
POST /logout → sessions.get(token).active = false ← server invalidates
 → Set-Cookie: session_id=; Max-Age=0 ← browser deletes cookie
```

Both happen together. Clearing only the cookie without invalidating server-side leaves the token replayable by an attacker who captured it.

## DevTools cheat sheet

| Where | What you see |
|---|---|
| Network → POST /login → Response Headers | `Set-Cookie: session_id=<token>` |
| Application → Cookies | Full cookie value, flags (HttpOnly, Secure, SameSite) |
| Network → GET /profile → Request Headers | `Cookie: session_id=<token>` |
| Network → POST /logout → Response Headers | `Set-Cookie: session_id=; Max-Age=0` |

## Key takeaways

- Sessions are **server-side**. The cookie is just a lookup key.
- Logout must invalidate the session **on the server** — deleting the client cookie is not enough.
- `HttpOnly` prevents JavaScript from reading session cookies (XSS protection). This lab disables it on purpose so you can observe the cookie.
- `SameSite=Lax` protects against cross-site request forgery by limiting when the cookie is sent.

---

# Lab Notes — Observing Sessions with Burp Suite

## What Burp Suite is doing

Burp Suite sits between your browser and the server as an HTTP proxy. Every request your browser sends, and every response the server returns, passes through Burp before reaching its destination. This lets you read, modify, and replay HTTP traffic.

## What HTTP History showed you

### POST /login → Response headers
```
HTTP/1.1 302 Found
Location: /profile
Set-Cookie: session_id=<token>; SameSite=Lax; Max-Age=1800
```
The server created a session token and sent it to the browser via Set-Cookie.

### GET /profile → Request headers
```
GET /profile HTTP/1.1
Host: localhost:<port>
Cookie: session_id=<token>
```
The browser automatically attached the cookie. The server looked it up to identify you — no password needed for subsequent requests.

### POST /logout → Response headers
```
HTTP/1.1 302 Found
Set-Cookie: session_id=; Max-Age=0
Location: /done
```
Max-Age=0 instructs the browser to delete the cookie immediately. Server-side the session is also marked inactive.

## Burp Suite vs Browser DevTools

| Feature | DevTools (Lab 1) | Burp Suite (Lab 2) |
|---|---|---|
| View HTTP traffic | ✓ | ✓ |
| Intercept & edit requests | ✗ | ✓ |
| Replay modified requests | Limited | ✓ via Repeater |
| Works across all browsers | ✓ | ✓ |
| Persistent request log | Session only | ✓ |
| Test APIs and mobile apps | ✗ | ✓ |

## Key takeaway

Burp HTTP History gives you a persistent, searchable log of every request and response. From here you can right-click any request and send it to Repeater to replay it with a modified cookie — which is exactly how session fixation and token replay attacks are tested.

---

# Lab Notes — Cookie Attribute Weaknesses

> Source: Jamie O'Hare Abertay Web App Hacking Lab

## What this lab's Set-Cookie header looks like

```
Set-Cookie: session_id=<token>; Path=/; Max-Age=1800
```

Three attributes are missing: HttpOnly, Secure, SameSite.

## What each missing attribute allows

### HttpOnly (missing)
Without HttpOnly, any JavaScript running on the page can read the session cookie:
```javascript
document.cookie // returns "session_id=<full token>"
```
An XSS payload on any page of this site can steal the session token and send it to an attacker-controlled server.

### Secure (missing)
Without Secure, the browser sends the cookie over plain HTTP as well as HTTPS:
```
GET /profile HTTP/1.1 ← plain HTTP, no encryption
Cookie: session_id=<token> ← token visible to any network observer
```
Anyone on the same network (coffee shop Wi-Fi, corporate proxy, ISP) can capture the token.

### SameSite (missing)
Without SameSite, the browser attaches the cookie to cross-site requests:
```html
<!-- Attacker's page -->
<img src="https://forum.example.com/delete-account?id=123">
<!-- Browser attaches Cookie: session_id=<token> automatically -->
```
This enables CSRF attacks — the attacker tricks the victim's browser into making authenticated requests.

## The secure version

```
Set-Cookie: session_id=<token>;
 Path=/;
 Max-Age=1800;
 HttpOnly;
 Secure;
 SameSite=Lax
```

## Where to spot this in your tools

| Tool | Where to look |
|---|---|
| DevTools Network | POST /login → Response Headers → Set-Cookie |
| DevTools Application | Application → Cookies → session_id → flags columns |
| Burp HTTP History | POST /login → Response tab → headers |
| Burp Cookie Jar | Proxy → Options → Cookie Jar |

---

# Lab Notes — Missing Secure Flag

> Source: Jamie O'Hare Abertay Web App Hacking Lab

## What this lab's Set-Cookie header looks like

```
Set-Cookie: session_id=<token>; Path=/; Max-Age=1800; HttpOnly; SameSite=Lax
```

HttpOnly and SameSite are present. The Secure attribute is missing.

## What Secure does

The Secure attribute tells the browser: only send this cookie over an encrypted HTTPS connection. Without it, the browser will also include the cookie in plain HTTP requests.

## How the exposure works

The lab runs over HTTP, so the token is in plaintext right now:

```
GET /profile HTTP/1.1
Host: localhost:<port>
Cookie: session_id=<full token here> ← visible to any network observer
```

An attacker with a packet capture tool (Wireshark, tcpdump) or a man-in-the-middle position on the same network can read this directly from the wire.

## Why "mostly HTTPS" is not enough

Even if a site enforces HTTPS on most pages, a single HTTP request to the same domain will leak the cookie:

- An HTTP redirect before the HTTPS upgrade
- A mixed-content resource (image, script, tracker loaded over HTTP)
- An HTTP link clicked from an email or another site
- An HTTP favicon or health-check endpoint

Each of these causes the browser to attach the cookie to an unencrypted request.

## The fix

```
Set-Cookie: session_id=<token>;
 Path=/;
 Max-Age=1800;
 HttpOnly;
 Secure; ← add this
 SameSite=Lax
```

Pair with HSTS (HTTP Strict Transport Security) to prevent the browser from ever making plain HTTP requests to the domain at all.

## Comparison across the four fundamentals labs

| Lab | Missing attribute | Attack enabled |
|---|---|---|
| Lab 3 | HttpOnly | XSS steals cookie via document.cookie |
| Lab 3 | SameSite | CSRF — cross-site requests carry the cookie |
| Lab 3 | Secure | Network interception over HTTP |
| Lab 4 | Secure only | Network interception (HttpOnly + SameSite present) |

---

> Source: Jamie O'Hare Abertay Web App Hacking Lab

▸
HTML comments are stripped from the rendered view but remain in the transmitted source.
▸
View source (Ctrl+U / Cmd+U) or the browser's Network tab reveals the raw HTML exactly as sent.
▸
Credentials, API keys, and internal URLs are frequently left in comments during development.
▸
Automated scanners (Burp Suite, nikto) search for credential patterns in HTML source as a first pass.
▸
Code review and secrets-scanning tools (truffleHog, git-secrets) should run before every deployment.

---

> Source: Jamie O'Hare Abertay Web App Hacking Lab

▸
JavaScript sent to the browser is fully readable — minification and obfuscation slow an attacker down but never stop them.
▸
Client-side authentication is not authentication — it is presentation. Any secret in JS is public.
▸
Browser DevTools → Sources → Search (Ctrl+Shift+F) scans all loaded scripts instantly.
▸
Sensitive logic (auth checks, licence validation, role enforcement) must always run server-side.
▸
Even a server-side check over HTTP can be intercepted — use TLS and verify on the server, every time

---

> Source: Jamie O'Hare Abertay Web App Hacking Lab

▸
Default credentials are the first thing automated scanners and attackers try — always change them before deployment.
▸
Shodan and similar tools index thousands of internet-facing devices still running vendor defaults.
▸
Tools like Hydra and Medusa automate default-credential testing against common services (SSH, RDP, HTTP portals).
▸
A forced password-change flow on first login prevents default credentials from surviving into production.
▸
Secrets scanning in CI/CD pipelines should flag hardcoded credentials in seed files and configuration.

---

> Source: Jamie O'Hare Abertay Web App Hacking Lab

▸
Unauthenticated API endpoints that return sensitive data are one of the most common real-world vulnerabilities (OWASP API1, API3).
▸
Encoding (Base64, hex) is reversible without a key — it is not a security control. Never use it in place of hashing or encryption.
▸
Developers frequently leave internal or debug routes accessible in production because they are not linked from the UI.
▸
Tools like Burp Suite's crawler and content discovery wordlists (e.g. SecLists) automate the search for hidden endpoints.
▸
Passwords must be stored as salted hashes (bcrypt, Argon2) — even if an API endpoint is later secured, a plain-text or encoded store is already a breach.

---

> Source: Jamie O'Hare Abertay Web App Hacking Lab

▸
Username enumeration (WSTG-IDNT-04) lets an attacker build a confirmed list of valid accounts before attempting passwords.
▸
All authentication failure responses should return the same message, status code, and take the same time to respond.
▸
Timing side channels can also leak account existence even when error text is identical — constant-time comparison matters.
▸
Confirmed account lists dramatically improve the success rate of credential stuffing and targeted brute-force attacks.
▸
In production systems, account lockout, CAPTCHA, and rate limiting all become more important once valid accounts are known.

---

> Source: Jamie O'Hare Abertay Web App Hacking Lab

**Hints:**

[01]
When sending JSON, you control the field names and data types — not just the values. Experiment with both.

[02]
Servers often process every field in a JSON body, including fields the normal login form never sends.

[03]
Think about what additional fields might exist in the server's authentication logic beyond username and password.

[04]
Consider what happens if a field conveying privilege is passed as a boolean. Try constructing a request that includes such a field.

**Notes:**

▸JavaScript == coerces types; always use === with explicit typeof checks.
▸Never trust client-supplied privilege fields like isAdmin or role.
▸Hash passwords with bcrypt — never compare plaintext.
▸Validate and reject unexpected data types before any comparison.

---

> Source: Jamie O'Hare Abertay Web App Hacking Lab

**Hints:**

[01]
Try logging in with any credentials and look at the full server response — not just the body. HTTP headers can carry diagnostic information that was never meant to be production-facing.

[02]
Response headers are shown in the terminal below. A header with a name like X-Debug-Info or X-Internal is a strong signal that developer tooling was left enabled.

[03]
The header tells you exactly what to do. HTTP endpoints can accept parameters via the URL query string, appended after a ? character: /path?key=value.

[04]
Send a new login request with the parameter the header describes appended to the endpoint path, then check whether the response changes.

**Notes:**

▸Debug and maintenance routes left enabled in production are a form of security misconfiguration (OWASP A05).
▸Response headers leak server internals — always review headers in Burp Suite or DevTools on any target.
▸Query parameters are part of the request surface and must be validated and access-controlled like any other input.
▸Maintenance bypass mechanisms should not exist in production code at all — use infrastructure-level controls (VPN, IP allowlist) for break-glass access.
▸Automated scanners check for common debug parameter names: ?debug=1, ?test=true, ?admin=1, ?maintenance=1.

---

> Source: Jamie O'Hare Abertay Web App Hacking Lab

**Hints:**

[01]
Open the lab and try to log in. The request goes to the server and comes back as a JSON response. Think about where the authentication decision actually happens — client or server?

[02]
Use a browser proxy tool (such as Burp Suite) to intercept traffic between your browser and the lab. Look at the raw response body the server sends after a login attempt.

[03]
If the server sends a value that the browser uses to decide what to display, that value is under your control once it reaches your machine. What would happen if you changed it before the browser reads it?

[04]
In Burp Suite: Proxy → Intercept → turn on interception, then submit the login form. When the response is captured, modify the JSON body so it reflects a successful result, then forward it.

**Notes:**

▸Authentication decisions must be enforced server-side — a client that trusts its own received data can always be manipulated.
▸HTTP 200 does not mean success: status codes and body fields are independent. Never use a body field as the sole access gate.
▸Burp Suite's response interception (Proxy → Options → Intercept Server Responses) is a core skill for web security testing.
▸This class of vulnerability is common in single-page applications where the API response drives UI state without server-side session enforcement.
▸The fix: authenticate with a server-issued session token or JWT, not a success flag. The server must validate state on every protected request.

---

> Source: Jamie O'Hare Abertay Web App Hacking Lab

THE FORMULA

The number of possible passwords for a given policy is:
combinations = charset_sizelength

For variable-length policies (minimum to maximum), sum across each valid length:
Σ charset_sizeL for L from min to max

COMMON CHARSET SIZES
Numeric (0–9)10
Lowercase alpha (a–z)26
Upper + lowercase (a–z, A–Z)52
Alphanumeric (a–z, A–Z, 0–9)62
All printable ASCII (inc. symbols)95

ATTACK SPEED REFERENCE

Online attacks (against a live login page) are typically rate-limited to a few requests per second. Offline attacks (against a stolen hash file with a GPU) can reach billions of attempts per second.
Online, no rate limit
~100 req/s · 10k passwords exhausted in 100 seconds
Online, mild rate limit
~5 req/s · 10k passwords exhausted in 33 minutes
Offline (MD5, 1 GPU)
~10 billion/s · 10k passwords exhausted in < 1 µs
Offline (bcrypt, 1 GPU)
~10,000/s · 10k passwords exhausted in 1 second

PASSWORD POLICY COMPARISON

Work through each policy below, calculate the space yourself, then reveal the answer.
4-digit numeric PIN
Charset: 10 digits (0–9) · Length: 4 characters
10⁴= 10,000
6-character lowercase
Charset: 26 letters (a–z) · Length: 6 characters
26⁶= 308,915,776
8-character alphanumeric
Charset: 62 (a–z, A–Z, 0–9) · Length: 8 characters
62⁸= 218,340,105,584,896
8-character with symbols
Charset: 95 printable ASCII · Length: 8 characters
95⁸= 6,634,204,312,890,625
12-character with symbols
Charset: 95 printable ASCII · Length: 12 characters
95¹²= 540,360,087,662,636,962,890,625

LEARNING NOTES

 ▸Each additional character multiplies the space by the charset size — length matters exponentially more than charset size.
 ▸NIST SP 800-63B recommends a minimum of 8 characters and discourages complexity rules in favour of length and breach checking.
 ▸Password space is a theoretical upper bound — human password choice collapses the effective space dramatically (dictionary words, patterns, dates).
 ▸A large password space only provides real protection when combined with appropriate hashing (bcrypt, Argon2) and rate limiting.
 ▸The 4-digit PIN (10,000 combinations) at NeverGonna Radio had no rate limiting — its tiny space was exhausted in under 2 minutes.
