---
layout: legal
title: Security Architecture
description: "Logi AI – security architecture, data protection and compliance commitments of LogicNodes ApS."
last_updated: 2026-12-07
lang: en
lang_equivalent: /da/sikkerhedsarkitektur/
---

# Logi AI - Security Architecture

<p class="last-updated">Last Updated: {{ page.last_updated | date: "%B %-d, %Y" }}</p>
**Audience:** Prospective customers, security teams, compliance officers

**Distribution:** This is a high-level security overview. The detailed Security Architecture is available to qualified customers under NDA from [kontakt@logicnodes.ai](mailto:kontakt@logicnodes.ai).

## Executive Summary

This page describes how Logi AI (the web app, the phone app and the apps customers build on it) protects data. The binding measures are in [DPA Annex III](/en/data-processing-agreement/#annex-iii). We do **not** use customer data to train or fine-tune AI models.

## Authentication & Access Control

### Sign-in and Access

Sign-in, two-step sign-in, sessions, app visitors and the access model are set out in [Annex III, section 5](/en/data-processing-agreement/#annex-iii). In addition:

- Passwords are hashed and salted by our authentication provider (SOC 2 Type II); LogicNodes stores no passwords itself.
- Biometric unlock in the phone app is a convenience alongside e-mail and password: when it is on, the app keeps the person's e-mail and password on the device, readable only after the device's biometric check. If the check fails or the person is signed out, they sign in with e-mail and password.
- An app's visitor passes can be invalidated for all visitors at once.
- Access levels are re-read on every change, so a person whose access is lowered cannot write with a token they still hold. Permissions are enforced in the database (row-level security) and in the application.

## Data Security

### Multi-Tenant Isolation

Organizations are logically isolated by row-level security in the database, keyed on each request's signed token; every data access needs an explicit organization context, and isolation is covered by tests. Where data crosses organizations by the Customer's choice is listed in [Annex III, section 2](/en/data-processing-agreement/#annex-iii).

### Environment Isolation

- Production and non-production run in separate Supabase projects, with distinct databases, keys and secret stores.
- Production data is not copied into development or test environments. Restore drills of production backups run regularly and before every irreversible migration step, only on the backup host in Helsinki, in a temporary database deleted afterwards.
- Backend access to production is restricted, MFA-protected and audit-logged.

### Encryption {#encryption}

- **At rest:** the database and file storage are encrypted by the hosting providers. Secrets for connections (passwords, keys and tokens) are kept in an encrypted secret store, and secrets received when an integration is activated, such as a Bank Connect key, are additionally encrypted. Writes of secrets are audit-logged.
- **Backups:** database backups are encrypted before they leave the server.
- **In transit:** TLS 1.2 or higher, with HTTPS enforced.

### Integrations That Act With the Customer's Own Identity

LogicNodes holds these keys and passwords only to act for the Customer.

- **Bank Connect:** the signing key (RSA-2048) is created by the platform at activation, the bank issues a certificate for it, and the key is stored encrypted, used only in memory to sign the Customer's requests and payments, and never returned. The bank's activation code is used once and deleted in the same step, never passing through a conversation. Every request to the bank is signed (WS-Security, RSA-SHA256), the bank's replies are encrypted to the Customer's certificate (AES-256, key wrapped with RSA-OAEP), and the bank's signatures are verified against pinned root certificates, with anything unsigned refused. The certificate renews itself about 60 days before expiry, with a new key; the bank revokes the old certificate 48 hours later. Use and approvals are governed by the [Terms](/en/terms/#bank-connect).
- **Websites (in preview):** website passwords and two-step codes can only be filled in, never read back, and only on that sign-in's own websites. MitID, NemLog-in and personal bank sign-ins are never stored. Browser traffic is restricted to the public internet and logged.
- **Private databases (SQL Query):** reached only through a site-to-site IPsec tunnel into the Customer's network, one per organization and destination, firewalled to the platform's addresses, with its key in the encrypted secret store.

### Staff and Admin Access {#staff-access}

Staff reach an organization's data only through support visits. Support access is **on by default**; editors and workspace admins can switch it off under **Settings → Support**, where every visit is listed. Staff with access have signed an NDA, completed security and GDPR training and use two-step sign-in, with a fresh second factor for sensitive actions, and every action in the staff tools is tied to them and audit-logged. The rules are in [DPA B.11](/en/data-processing-agreement/#staff-access).

### Logs and Monitoring

Logs and their retention are set out on the [Data Retention](/en/data-retention/#logs) page and in [Annex III, section 9](/en/data-processing-agreement/#annex-iii). Audit records are write-protected, written only by the platform, and kept when an organization is deleted. An alert about a failed conversation carries its id and error code, not its content.

## Retention and Deletion

Retention, deletion, export and backups are on the [Data Retention](/en/data-retention/) page ([periods](/en/data-retention/#periods), [deletion](/en/data-retention/#deletion), [backups](/en/data-retention/#backups)).

## Compliance & Certifications

### Roles and Agreements

The Customer is the controller for the content its organizations process through Logi AI, and LogicNodes is its processor under the [Data Processing Agreement](/en/data-processing-agreement/#roles). LogicNodes is the controller for account data, as the [Privacy Policy](/en/privacy-policy/#controller) explains, together with [your rights](/en/privacy-policy/#your-rights).

### Data Location

Data is stored and hosted in the EU. Where it is processed is set out under [Where processing happens](/en/subprocessors/#where-processing-happens), and the transfer rules in [DPA B.13](/en/data-processing-agreement/#transfer-terms). The providers are on the [Sub-Processor List](/en/subprocessors/). The database runs on AWS in Frankfurt (Supabase, SOC 2 Type II, ISO 27001). Physical security is the hosting providers' ([Annex III, section 8](/en/data-processing-agreement/#annex-iii)).

### LogicNodes Certifications

- **SOC 2 Type II:** planned. LogicNodes is not yet certified.
- **Penetration testing:** first test scheduled for Q1 2027, annual thereafter.
- **ISO 27001:** planned.
- **Bug bounty program:** planned ([Responsible Disclosure](/en/responsible-disclosure/)).
- Security documentation is available to qualified customers under NDA, and security questionnaires are accepted ([response times](/en/support/#contact)).

## Incident Response

### Reporting a Security Issue

Report vulnerabilities as set out in the [Responsible Disclosure Policy](/en/responsible-disclosure/), to kontakt@logicnodes.ai ([PGP key](/en/pgp/)).

### Data Breach Response {#breach}

We notify the Customer of a personal data breach without undue delay and at the latest within 48 hours; the timetable and contents are in [DPA B.15](/en/data-processing-agreement/#breach-timetable). Containment includes rotating access tokens and API keys as the incident requires.

---

This page is informational and subject to change.
