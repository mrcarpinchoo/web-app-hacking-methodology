---
title: "Phase 10 - Business Logic Testing"
tags:
  - methodology
  - business-logic
  - race-condition
  - price-manipulation
  - workflow-bypass
phase: 10
created: 2026-05-27
status: active
---

# Phase 10 - Business Logic Testing

## Purpose

Business logic vulnerabilities are flaws in the design and implementation of application workflows. There are no payloads to spray - these require understanding how the application is supposed to work and then finding ways to make it behave differently. They are the most creative and often highest-impact bugs.

> **ZSeano's principle:** Business/application logic vulnerabilities are often overlooked as most people are spraying payloads hoping for the best. It's actually less about the payload and more about simply understanding the flows of the web application and circumventing these.


## 10.1 The Business Logic Mindset

Before testing, ask:

1. **How is this feature supposed to work?** (read the docs, use it normally)
2. **What assumptions did the developer make?** (users will always do X before Y)
3. **What happens if I violate those assumptions?** (skip a step, send unexpected values)
4. **What is the business impact if this breaks?** (financial loss, data exposure, privilege gain)

> **ZSeano's tip:** Why create yourself work when all the ingredients are right in front of you? By simply understanding how a website should work and then trying various techniques to create weird behavior can lead to some interesting finds.


## 10.2 Multi-Step Process Bypass

Many workflows assume users complete steps in order. Test skipping steps:

```
Example: Checkout flow
Step 1: Add items to cart
Step 2: Enter shipping address
Step 3: Enter payment details
Step 4: Confirm order

Tests:
[ ] Access Step 4 directly without completing Steps 1-3
[ ] Complete Step 1, skip to Step 4
[ ] Complete Steps 1-3, then modify cart contents before Step 4
[ ] Complete checkout, then replay the confirmation request
```

```
Example: Account verification
Step 1: Register
Step 2: Verify email
Step 3: Access account features

Tests:
[ ] Access Step 3 features without completing Step 2
[ ] Use a different account's verification token
[ ] Reuse an already-used verification token
```


## 10.3 Price & Quantity Manipulation

```
Tests:
[ ] Change item price in the request (if price is sent client-side)
[ ] Change quantity to negative numbers
[ ] Change quantity to 0
[ ] Change quantity to very large numbers
[ ] Apply discount codes multiple times
[ ] Apply discount codes that shouldn't apply (wrong category, expired)
[ ] Combine discounts that shouldn't stack
[ ] Change currency to a lower-value one
[ ] Modify total amount in the final payment request
```

```bash
# Example: intercept checkout request in Burp
POST /checkout/confirm
{"items": [{"id": 1, "qty": 1, "price": 99.99}], "total": 99.99}

# Modify:
{"items": [{"id": 1, "qty": 1, "price": 0.01}], "total": 0.01}
{"items": [{"id": 1, "qty": -1, "price": 99.99}], "total": -99.99}
```


## 10.4 Race Conditions

Race conditions occur when multiple concurrent requests interact with shared state in unexpected ways.

```bash
# Classic race condition: redeem a coupon/gift card
# Send the same redemption request simultaneously
# Use Burp Turbo Intruder for precise timing

# Turbo Intruder script for race condition:
def queueRequests(target, wordlists):
    engine = RequestEngine(endpoint=target.endpoint,
                           concurrentConnections=30,
                           requestsPerConnection=100,
                           pipeline=False)
    for i in range(30):
        engine.queue(target.req)

def handleResponse(req, interesting):
    table.add(req)

# Other race condition targets:
[ ] Coupon/voucher redemption
[ ] Gift card balance usage
[ ] Limited-quantity item purchase
[ ] Free trial activation
[ ] Referral bonus claiming
[ ] Vote/like counting
[ ] Account balance transfers
```


## 10.5 Feature Interaction Bugs

New features interacting with old features often create unexpected behavior:

```
Example from ZSeano:
- Old feature: claim page ownership requires phone verification
- New feature: upgrade page for ads only requires payment details
- Bug: new feature bypasses old verification requirement

Tests:
[ ] Can a new feature bypass a security check in an older feature?
[ ] Does upgrading an account grant access to features that should require verification?
[ ] Can you use a new OAuth integration to bypass email verification?
[ ] Does a new API endpoint skip validation that the old UI enforces?
```


## 10.6 Account/Role Logic

```
Tests:
[ ] Sign up with @target.com email - does it grant special privileges?
[ ] Can a free user access paid features?
[ ] Can a guest perform actions reserved for authenticated users?
[ ] Can a regular user perform moderator/admin actions?
[ ] What happens when you downgrade from paid to free? Is access revoked?
[ ] Can you reactivate a deleted/banned account?
[ ] Does account deletion actually delete data, or just hide it?
[ ] Can you claim ownership of another user's content?
```

```bash
# Test: sign up with target's own domain
POST /register
{"email": "test@target.com", "password": "Password123!"}
# Does this bypass verification? Grant admin? Skip rate limiting?
```


## 10.7 Privacy & Visibility Logic

```
Tests:
[ ] Is a "private" post actually private? (test direct URL access)
[ ] Can you access private content via API even if UI hides it?
[ ] Does "delete" actually remove data or just hide it?
[ ] Can you access another user's private profile via a direct link?
[ ] Are draft/unpublished items accessible via direct URL?
[ ] Does changing privacy settings take effect immediately?
```


## 10.8 Limit & Restriction Bypass

```
Tests:
[ ] Can you exceed file size limits?
[ ] Can you exceed character limits in text fields?
[ ] Can you exceed rate limits by using different accounts?
[ ] Can you bypass geographic restrictions?
[ ] Can you bypass age verification?
[ ] Can you use sandbox/test payment credentials in production?
[ ] Can you bypass "coming soon" / feature flags?
```

```bash
# Feature flag bypass (from ZSeano's example)
# If you see "Coming soon" or a disabled button, check the request
# Try sending the API request directly even if the UI blocks it
POST /api/premium/activate
# Even if the button is disabled in the UI, the endpoint may still work

# Burp Match & Replace to flip feature flags:
# Match: "isPremium":false
# Replace: "isPremium":true
```


## 10.9 Payment & Financial Logic

```
Tests:
[ ] Can you use test/sandbox credit card numbers in production?
[ ] Can you initiate a refund without making a purchase?
[ ] Can you refund more than you paid?
[ ] Can you transfer a negative balance?
[ ] Can you apply a coupon after checkout?
[ ] Does the application validate payment server-side or trust client-side values?
[ ] Can you purchase items at a price of $0?
```

**Test credit card numbers (for authorized testing only):**

- Stripe test: `4242 4242 4242 4242`
- PayPal sandbox: use sandbox.paypal.com credentials


## 10.10 Business Logic Checklist

```
[ ] Mapped all multi-step workflows
[ ] Tested step-skipping in all multi-step flows
[ ] Tested price/quantity manipulation in checkout
[ ] Tested race conditions on redemption/limited features
[ ] Tested feature interaction (new features bypassing old checks)
[ ] Tested account role logic (free vs paid, guest vs user)
[ ] Tested privacy settings (is private content actually private?)
[ ] Tested limit bypasses (file size, character count, rate limits)
[ ] Tested feature flags (can disabled features be enabled?)
[ ] Tested payment logic (sandbox cards, negative amounts)
[ ] Signed up with @target.com email
[ ] Tested "Coming soon" features via direct API calls
```

> **AI Tip:** Describe a specific application workflow to an AI and ask: _"What business logic assumptions might a developer make here, and how could an attacker violate each assumption?"_ This is excellent for generating test cases you might not think of.


## Decision Points

| Finding                             | Next Action                                    |
| ----------------------------------- | ---------------------------------------------- |
| Step-skipping works                 | Test all multi-step flows for the same pattern |
| Price manipulation works            | Test all purchase flows                        |
| Race condition found                | Test all redemption/limited-use features       |
| Feature flag bypass works           | Test all disabled/beta features                |
| @target.com email grants privileges | Document full impact (what privileges?)        |

→ Proceed to **[Phase 11 - Misconfiguration & Infrastructure Testing](./11-misconfigurations.md)**
