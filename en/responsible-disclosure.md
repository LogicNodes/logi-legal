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

- Third-party services, including our sub-processors (report to them directly)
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
| Critical (P0) | Authentication bypass; access to another organization's data; RCE; SQL injection with data access or modification; exposure of keys or secrets | 24 hours from confirmation |
| High (P1) | XSS; CSRF on authenticated actions; IDOR; SSRF; XXE | 7 days from confirmation |
| Medium (P2) | Privilege escalation; sensitive information disclosure; weak cryptography; insecure sessions; subdomain takeover with demonstrated impact | 30 days |
| Low (P3) | Missing security headers; clickjacking; open redirects; verbose errors; mixed content; insecure cookies | 90 days |
| Informational | Version disclosure | Backlog |

### 3.2 Out-of-Scope Vulnerability Types

The following will not be accepted as valid reports:

- The activities excluded in section 2.2
- Brute force attacks
- SPF/DKIM/DMARC misconfigurations (unless they lead to account compromise)
- Absence of rate limiting (unless it enables DoS or brute force)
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

Email **kontakt@logicnodes.ai**, encrypted with our [PGP key](/en/pgp/) if you wish. Response times are in section 6.1.

### 5.2 Report Format

**Required:** vulnerability type; affected system or endpoint; your severity assessment; numbered steps to reproduce; proof of concept.

**Optional:** impact, suggested fix, your name or handle for credit, preferred disclosure timeline.

### 5.3 Anonymous Reporting

You may report anonymously. If you say in your report that you wish to remain anonymous, we will not publish your identity.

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

We give weekly updates on Critical and High findings during investigation. After remediation we notify you, offer a re-test, and coordinate public disclosure.

**Standard embargo:** 90 days from initial report.

- **Early disclosure:** If the fix is deployed within 30 days, we may agree to earlier coordinated disclosure.
- **Extended embargo:** For complex architectural issues we may request up to 180 days (with researcher consent).
- **Researcher-initiated disclosure:** If LogicNodes has not remediated within 90 days, the researcher may disclose publicly. We request 7 days' notice to warn affected parties.

---

## 7. Recognition & Rewards

### 7.1 Hall of Fame

Researchers who report valid, in-scope vulnerabilities are listed below, with permission: name or handle, severity and month, never exploit details. Anonymous reporters are not listed, and duplicate reports get no additional credit.

| Researcher | Handle | Severity | Month |
|------------|--------|----------|-------|
| — | — | — | — |

*No reports have been received yet.*

### 7.2 Bug Bounty Program

There is no bug bounty program yet. For exceptional findings (0-day, Critical), write to us to discuss recognition.

---

## 8. Safe Harbor

LogicNodes will not initiate legal action against researchers who:

1. Comply with this policy, including the testing rules (section 4) and the embargo (section 6.2)
2. Make a good-faith effort to avoid harm (no data theft, DoS, privacy violations)

**What safe harbor covers:**
- Accessing in-scope systems for testing purposes
- Creating test accounts for vulnerability research
- Viewing your own data or publicly accessible data

It does not cover breaking the testing rules (section 4), violating third parties' terms of service or using vulnerabilities for personal gain.

You are responsible for compliance with all applicable laws.

---

## 9. CVE Assignment

For vulnerabilities meeting CVE criteria, LogicNodes will request a CVE (via MITRE or GitHub Security Advisories) and publish an advisory crediting the reporter (with permission).

---

## 10. Excluded Parties

The following are not eligible to participate:

- LogicNodes employees, contractors, or immediate family members
- Individuals in countries subject to EU or U.S. sanctions
- Minors under 18 years old (without verified parental consent)

---

## 11. Policy Updates

LogicNodes may update this policy. Material changes are announced on this page at least 14 days before they take effect, and by email to past reporters. Minor changes take effect when posted and are reflected in the "Last Updated" date. Existing reports are governed by the policy version in effect when they were submitted.

---

LogicNodes ApS · Sletvej 2D, 8310 Tranbjerg, Denmark · CVR: DK45318362
