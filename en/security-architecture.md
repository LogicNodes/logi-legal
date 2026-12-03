---
layout: legal
title: Security Architecture
description: "Logi AI – security architecture, data protection and compliance commitments of LogicNodes ApS."
last_updated: 2026-12-02
lang: en
lang_equivalent: /da/sikkerhedsarkitektur/
---

# Logi AI - Security Architecture

<p class="last-updated">Last Updated: {{ page.last_updated | date: "%B %-d, %Y" }}</p>
**Audience:** Prospective customers, security teams, compliance officers

**Distribution:** This is a high-level security overview for public evaluation. The detailed Security Architecture (implementation specifics, API endpoints, authentication flows, secrets management, audit-log schemas and operational parameters) is available to qualified customers under NDA from [kontakt@logicnodes.ai](mailto:kontakt@logicnodes.ai).

## Executive Summary

This page describes how Logi AI (the web app at app.logicnodes.ai, the phone app and the apps customers build on the platform) protects data. The binding measures are in [DPA Annex III](/en/data-processing-agreement/#annex-iii); this page adds detail. We do **not** use customer data to train or fine-tune AI models.

## Authentication & Access Control

### Sign-in and Access

Sign-in methods, two-step sign-in, sessions, app visitors and the access model (workspace seats, **Can use** and **Can edit**) are listed in [Annex III, section 5](/en/data-processing-agreement/#annex-iii). In addition:

- Passwords are managed by Supabase Auth (SOC 2 Type II), which hashes and salts them; LogicNodes stores no passwords itself, and people who sign in with Google, Microsoft or Apple give it none.
- With biometric unlock on, the phone app keeps the person's e-mail and password on the device, readable only after the device's biometric check.
- An app's visitor passes can be invalidated for all visitors at once.
- Access levels are re-read on every change, so a person whose access is lowered cannot write with a token they still hold. Permissions are enforced in the database (row-level security) and in the application. Which connection a conversation uses is in the [Terms](/en/terms/#integrations).

## Data Security

### Multi-Tenant Isolation

Organizations are logically isolated by row-level security in the database, keyed on each request's signed token; every data access in the application needs an explicit organization context, and isolation is covered by tests. Where data crosses organizations by the Customer's choice is listed in [Annex III, section 2](/en/data-processing-agreement/#annex-iii).

### Environment Isolation

- Production and non-production run in separate Supabase projects, with distinct databases, keys, API endpoints and secret stores.
- Production data is not copied into development or test environments. Restore drills of production backups run regularly and before every irreversible step of a platform migration, only on the backup host in Helsinki, in a temporary database container deleted when the drill ends.
- Backend access to production is restricted, MFA-protected and audit-logged.

### Encryption {#encryption}

- **At rest:** the database and file storage are encrypted by the hosting providers. Secrets (passwords, keys and tokens for connections) are stored in Supabase Vault; values the platform receives when an integration is activated, such as a Bank Connect key, are additionally encrypted. Writes of secrets are audit-logged.
- **Backups:** the nightly database dump is encrypted before it leaves the server.
- **In transit:** TLS 1.2 or higher, with HTTPS enforced.

### Integrations That Act With the Customer's Own Identity

LogicNodes holds these keys and passwords only to act for the Customer.

**Bank Connect** fetches the Customer's statements (camt.053), intraday account reports (camt.052) and, where the bank offers them, debit and credit notifications (camt.054) from the Customer's own bank, and sends payments from the Customer's accounts there. Schedule, approvals, limits, storage and disconnecting are in the [Terms](/en/terms/#bank-connect); periods on the [Data Retention](/en/data-retention/#periods) page.

- **Signing key:** at activation the platform generates an RSA-2048 key for the Customer's Bank Connect agreement, and the bank issues a certificate for it. Key and certificate are additionally encrypted in Supabase Vault as above. The key is decrypted in memory for each request only, signs each request and payment file, and no tool returns it. The bank's activation code is used once and deleted in the same step; it never passes through a conversation.
- **Renewal:** the certificate renews itself about 60 days before it expires, with a new key; the bank revokes the old certificate 48 hours later.
- **Message security:** every request is signed (WS-Security, RSA-SHA256), and the bank's replies are encrypted to the Customer's certificate (AES-256, key wrapped with RSA-OAEP). The platform verifies the bank's signatures against pinned root certificates and refuses anything unsigned.

**Websites (browser integration, in preview):** the password and two-step code of a website sign-in are Vault secrets that can only be filled in, never read back, and only on that sign-in's own websites. MitID, NemLog-in and personal bank sign-ins are never stored. Browser traffic is restricted to the public internet and logged.

**SQL Query:** a private database is reached only through a site-to-site IPsec tunnel into the Customer's network, one per organization and destination, firewalled to the platform's service ranges. Its pre-shared key is kept in Supabase Vault.

### Staff and Admin Access {#staff-access}

Staff reach an organization's data only through support visits. Support access is **on by default**; editors and workspace admins can switch it off under **Settings → Support**, where every visit is listed. Staff with access have signed an NDA and completed security and GDPR training, use two-step sign-in with a fresh second factor for sensitive actions, and every action in the staff tools is tied to them and audit-logged. The kinds of visit, notices, records and the rules for AI tools such as Claude Code are in [DPA B.11](/en/data-processing-agreement/#staff-access).

### Logs and Monitoring

Which logs exist, what they hold and how long each is kept is on the [Data Retention](/en/data-retention/#logs) page and in [Annex III, section 9](/en/data-processing-agreement/#annex-iii). Audit records are write-protected, written only by the platform's own service, and stay when an organization is deleted. An alert about a failed conversation carries its id and error code, not its content.

## Retention and Deletion

Retention periods, the nightly clean-up, deletion with its restore windows, export and backups are on the [Data Retention](/en/data-retention/) page ([periods](/en/data-retention/#periods), [deletion](/en/data-retention/#deletion), [backups](/en/data-retention/#backups)).

## Compliance & Certifications

### Roles and Agreements

The Customer is the controller for the content its organizations process through Logi AI, and LogicNodes is its processor under the [Data Processing Agreement](/en/data-processing-agreement/#roles). LogicNodes is the controller for account data, as the [Privacy Policy](/en/privacy-policy/#controller) explains, together with the rights of data subjects ([your rights](/en/privacy-policy/#your-rights)).

### Data Location

Data is stored and hosted in the EU. Where it is processed, by default and after the choices that move processing outside the EU, is set out under [Where processing happens](/en/subprocessors/#where-processing-happens); the transfer rules are in [DPA B.13](/en/data-processing-agreement/#transfer-terms). The providers, with their purpose, location and transfer mechanism, are on the [Sub-Processor List](/en/subprocessors/). Supabase (SOC 2 Type II, ISO 27001) runs on AWS in Frankfurt; physical security is the hosting providers' ([Annex III, section 8](/en/data-processing-agreement/#annex-iii)).

### LogicNodes Certifications

- **SOC 2 Type II:** planned; the platform is designed to meet the Trust Service Criteria. LogicNodes is not yet certified.
- **Penetration testing:** first test scheduled for Q1 2027, annual thereafter.
- **ISO 27001:** planned.
- **Bug bounty program:** planned ([Responsible Disclosure](/en/responsible-disclosure/)).
- Security documentation is available to qualified customers under NDA, and custom security questionnaires are accepted ([response times](/en/support/#contact)).

## Incident Response

### Reporting a Security Issue

Report vulnerabilities as set out in the [Responsible Disclosure Policy](/en/responsible-disclosure/), to kontakt@logicnodes.ai ([PGP key](/en/pgp/)). Contacts and response times are on the [Support](/en/support/#contact) page.

### Data Breach Response {#breach}

We notify the Customer of a personal data breach without undue delay and at the latest within 48 hours; the timetable and what each report contains are in [DPA B.15](/en/data-processing-agreement/#breach-timetable). Containment includes rotating access tokens and API keys as the incident requires.

---

This page is informational and subject to change.
