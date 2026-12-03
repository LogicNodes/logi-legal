---
layout: legal
title: Responsible Disclosure Policy
last_updated: 2026-12-02
lang: en
lang_equivalent: /da/ansvarlig-offentliggorelse/
---

# Logi AI — Responsible Disclosure Policy

<p class="last-updated">Last Updated: {{ page.last_updated | date: "%B %-d, %Y" }}</p>

---

## 1. Introduction

LogicNodes ApS, which provides Logi AI, welcomes reports of security vulnerabilities. This policy sets out what you may test, how to report and how we respond. By submitting a report, you agree to it.

---

## 2. Scope

### 2.1 In-Scope Systems

The following systems are authorized for security testing:

| System | Target |
|--------|--------|
| Web Application | https://app.logicnodes.ai |
| API | https://api.logicnodes.ai |
| Apps built on Logi AI | https://&lt;app id&gt;.logiusercontent.ai (only apps you built in your own account) |
| Phone app | The Logi AI app, signed in to your own account |

A vulnerability in a third-party dependency is in scope if it affects Logi AI; report it to us and to the upstream vendor.

### 2.2 Out-of-Scope Systems

The following are **not authorized** for testing:

- Third-party services (for example Supabase, Vercel, Hetzner, Mailgun, Stripe and the AI providers — report directly to them)
- Customers' own domains connected to their apps or e-mail
- Bank Connect itself and the banks' systems (report to your bank or to Bank Connect). The Bank Connect integration inside Logi AI is in scope, on your own organization and agreement only
- Physical security (offices, data centers)
- Social engineering (phishing, vishing, pretexting)
- Denial of Service (DoS/DDoS)
- Spam or bulk email testing
- Other customers' accounts or data

---

## 3. Vulnerability Classification

### 3.1 Severity and Fix Targets

| Severity | Examples | Fix target |
|---|---|---|
| Critical (P0) | Authentication bypass; access to another organization's data; remote code execution (RCE); SQL injection with data access or modification; exposure of API keys, signing secrets or vault secrets | Within 24 hours of confirmation |
| High (P1) | Cross-site scripting (XSS: reflected, stored or DOM-based); CSRF on authenticated actions; IDOR bypassing authorization; SSRF; XXE | Within 7 days of confirmation |
| Medium (P2) | Privilege escalation (e.g. member → admin); disclosure of sensitive information (stack traces, internal config); weak cryptography or short keys; session fixation or insecure session storage; subdomain takeover with demonstrated impact | Within 30 days |
| Low (P3) | Missing security headers (HSTS, CSP, X-Frame-Options); clickjacking; open redirects; verbose errors exposing versions or paths; mixed content or insecure cookies | Within 90 days |
| Informational | Version disclosure | Backlog |

### 3.2 Out-of-Scope Vulnerability Types

The following will not be accepted as valid reports:

- The activities excluded in section 2.2 (DoS, social engineering, physical attacks)
- Brute force attacks
- SPF/DKIM/DMARC misconfigurations (unless they lead to account compromise)
- Rate limiting absence (unless it enables DoS or brute force)
- Software version disclosure in headers (informational only)

---

## 4. Testing Rules

### 4.1 You must

- Test only on accounts you own or have explicit permission to test
- Use test/demo accounts (available on request via kontakt@logicnodes.ai)
- Limit testing to non-destructive methods
- Respect rate limits
- Stop testing immediately if you encounter real user data
- Report findings within 24 hours of discovery

### 4.2 You must not

- Access, modify, or delete other users' data
- Perform DoS/DDoS attacks or load testing
- Use automated scanners without prior approval (ask at kontakt@logicnodes.ai)
- Exploit vulnerabilities beyond proof-of-concept
- Publicly disclose vulnerabilities before the 90-day embargo expires
- Demand payment or issue ransom for a disclosure

---

## 5. Reporting a Vulnerability

### 5.1 Contact

Email **kontakt@logicnodes.ai**, encrypted with our [PGP key](/en/pgp/) if you wish; plain email is fine. Response times are in section 6.1, and our other contacts on the [Support](/en/support/#contact) page.

### 5.2 Report Format

**Required:**

1. Vulnerability type (e.g., XSS, authorization bypass)
2. Affected system or endpoint
3. Severity assessment (your view: Critical / High / Medium / Low)
4. Steps to reproduce (numbered, detailed)
5. Proof of concept (screenshots, HTTP requests, or sample code)

**Optional:**

6. Impact assessment
7. Suggested remediation
8. Your name or handle (if you want credit)
9. Preferred disclosure timeline

### 5.3 Anonymous Reporting

You may report from an anonymous mailbox (such as Proton Mail or Tutanota). If you say in your report that you wish to remain anonymous, we will not publish your identity.

---

## 6. Response Process

### 6.1 Timeline

| Milestone | Target |
|---|---|
| Acknowledgment | Within 24 hours |
| Severity assessment & validation | Within 72 hours |
| Fix | By severity (section 3.1) |
| Public disclosure | After remediation, by mutual agreement (section 6.2) |

### 6.2 Communication

During investigation we will provide weekly progress updates on Critical and High findings. After remediation we will notify you, offer an optional re-test window, and coordinate public disclosure.

**Standard embargo:** 90 days from initial report.

- **Early disclosure:** If the fix is deployed within 30 days, we may agree to earlier coordinated disclosure.
- **Extended embargo:** For complex architectural issues we may request up to 180 days (with researcher consent).
- **Researcher-initiated disclosure:** If LogicNodes has not remediated within 90 days, the researcher may disclose publicly. We request 7 days' notice to warn affected parties.

---

## 7. Recognition & Rewards

### 7.1 Hall of Fame

Researchers who report valid, in-scope vulnerabilities are listed below (with permission). We publish name or handle, severity, and month/year — never exploit details.

Anonymous reporters are not listed (section 5.3). A duplicate report is acknowledged but gets no additional credit.

| Researcher | Handle | Severity | Month |
|------------|--------|----------|-------|
| — | — | — | — |

*No reports have been received yet. Be the first.*

### 7.2 Bug Bounty Program

There is no bug bounty program yet. One is planned, on HackerOne or Bugcrowd with rewards of $500–$5,000 depending on severity, subject to revenue milestones. Until then we offer the Hall of Fame, direct communication with the engineering team and priority handling for severe reports; for exceptional findings (0-day, Critical) write to us to discuss recognition.

---

## 8. Safe Harbor

LogicNodes will not initiate legal action against researchers who:

1. Comply with this policy, including the testing rules (section 4) and the embargo (section 6.2)
2. Make a good-faith effort to avoid harm (no data theft, DoS, privacy violations)

**What safe harbor covers:**
- Accessing in-scope systems for testing purposes
- Creating test accounts for vulnerability research
- Viewing your own data or publicly accessible data

It does not cover breaking the testing rules (section 4), violating third-party terms of service (for example Supabase, Vercel, Stripe) or using vulnerabilities for personal gain.

You are responsible for compliance with all applicable laws.

---

## 9. CVE Assignment

For vulnerabilities meeting CVE criteria, LogicNodes will request a CVE via MITRE or GitHub Security Advisories. CVEs will credit the reporter (with permission) and be accompanied by a published advisory.

---

## 10. Excluded Parties

The following are not eligible to participate:

- LogicNodes employees, contractors, or immediate family members
- Individuals in countries subject to EU or U.S. sanctions
- Minors under 18 years old (without verified parental consent)

---

## 11. Policy Updates

LogicNodes may update this policy. Material changes are announced on this page at least 14 days before they take effect, and by email to past reporters. Minor changes take effect when posted and are reflected in the "Last Updated" date. Existing reports are governed by the policy version in effect at the time of submission.

---

LogicNodes ApS · Sletvej 2D, 8310 Tranbjerg, Denmark · CVR: DK45318362
