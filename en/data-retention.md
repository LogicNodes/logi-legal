---
layout: legal
title: Data Retention & Deletion
lang: en
lang_equivalent: /da/data-retention
last_updated: 2026-12-02
---

# Data Retention & Deletion

<p class="last-updated">Last Updated: {{ page.last_updated | date: "%B %-d, %Y" }}</p>

## 1. Overview

This page sets out how long Logi AI keeps data, how to export and delete it, and what backups hold. We keep data only as long as the service needs it. LogicNodes' duties as processor, including deletion and return of data when the service ends, are in the [Data Processing Agreement](/en/data-processing-agreement/#deletion); where data is processed is on the [Sub-processors](/en/subprocessors/#where-processing-happens) page.

---

## 2. Retention Periods {#periods}

### 2.1 Conversations

| Data | How long it is kept |
|---|---|
| Conversations (messages, files, tool results, run history) | The organization's retention period: **1 to 365 days, default 90**, from when the conversation finished (section 3). |
| Kept conversations (**Keep**) | Until un-kept or deleted; **no maximum**. |
| Transcriptions and recordings | The organization's retention period, from when the transcription finished, **also when the conversation is kept**. |
| Deleted conversations | Restorable for **7 days**, then removed. |
| E-mails and webhook calls that start a conversation (content, headers, sender) | **30 days** after the delivery settles or was last seen; pending ones until they settle. Counts of refused deliveries: 30 days. |
| Browser automation (websites, in preview) | Step inputs, errors and masked screenshots: the organization's retention period. Step status and result: **400 days**. Closed browser sessions: **90 days**. Screenshot of terms Logi accepted on a website: while that website sign-in exists. |
| App jobs and script runs | **30 days**. |
| Background jobs | Platform jobs **7 days**; failed or cancelled jobs **90 days**; jobs shown to a person **13 months**. |

### 2.2 What you build and keep

| Data | How long it is kept |
|---|---|
| Agents, apps (with their data and files) and packages | Until deleted, then **30 days** in the archive (restorable). |
| Unpublished saved versions of an agent or app | **90 days**, except the 50 newest. |
| Logi's memory, agents' memory and organization knowledge | Until deleted. Deleted organization documents: **30 days** in the trash. You can read, change and delete what Logi remembers about you in **What Logi remembers about me**. |
| Former shared memory (copied 29 October 2026, when Logi's memory became personal) | Deleted 90 days after copying; deleted copies kept 30 more days. |
| Integrations and connections | Until removed, then **30 days** (restorable), then deleted with their connections. Secrets of a disconnected connection: **30 days**. |
| Your own AI accounts (connected by a workspace admin) | Until disconnected, then **30 days**. |
| Connection setup links sent to someone else (with the recipient's e-mail address) | **30 days** after revoked, used or expired. |

### 2.3 Bank Connect

| Data | How long it is kept |
|---|---|
| Statements, account reports and notifications from the bank, and the bank's raw (encrypted) replies | **Until the organization is deleted**, also after Bank Connect is disconnected. Deletion on request: kontakt@logicnodes.ai. |
| Bank transactions looked up in a conversation | The organization's conversation retention period. |
| The organization's bank key and certificate | **30 days** after Bank Connect is disconnected. |

Disconnecting does not cancel the certificate at the bank: ask your bank to block the agreement.

**Payments.** Payment records (payment files sent to the bank, the payment log, approvals and the bank's answers) are kept **while the organization exists**, also after Bank Connect is disconnected, and returned or deleted when the service ends ([DPA B.17](/en/data-processing-agreement/#deletion)). The audit log keeps a record of each payment instruction ([section 6.1](#audit-log)). Keeping the Customer's accounting records is the Customer's duty (bogføringsloven § 12).

### 2.4 People, accounts and support

| Data | How long it is kept |
|---|---|
| Your account and profile (e-mail, name, picture, preferences) | Until your account is deleted (section 5). |
| A workspace LogicNodes reasonably believes is abandoned | Closed after an e-mail to its workspace admins; deleted 30 days later ([Terms §11.1](/en/terms/)). |
| Invitations | **7 days** after accepted or expired. |
| Inbox items | **90 days** after resolved. |
| Phones signed in to the app | **270 days** unseen. |
| People outside the organization who sign in to an app with an e-mail code | Deleted by a weekly clean-up after **30 days** without sign-in (so within 37 days), unless an app or open invitation still names them. |
| Your data export (ZIP file) | **7 days**; the download link works 24 hours. |
| Support requests | **3 years** after closing. If the requester deletes their account, the request is closed and their e-mail address removed from it. |
| Package issues (sent to a package's creator) | **24 months** after closing. |
| Outside AI connections (not generally available) | Unused authorisations revoked after 90 days, deleted 90 days later. Call and read records: 30 days; reads marked as evidence of disclosure: 400 days. |

A resolved support request closes 14 days after its last message, which ends staff access to its conversations. A package issue closes 14 days after its fix is installed.

### 2.5 Billing, usage and records

| Data | How long it is kept |
|---|---|
| Record of a closed workspace (name and billing IDs, tying the final invoice to it) | **5 years** from the end of the financial year (bogføringsloven § 12(1)), then deleted. |
| Billing periods and daily usage | **5 years** from the end of the financial year (bogføringsloven § 12(1)). |
| Invoices, Stripe payment records and the billing records behind them | **5 years** from the end of the financial year they were created in (bogføringsloven § 12(1)). Legal basis: Art. 6(1)(c) GDPR. |
| Sanctions screening record ([Terms §3.5](/en/terms/#sanctions)) | The customer relationship, then **5 years**. |

### 2.6 Operations and backups

| Data | How long it is kept |
|---|---|
| Short-lived technical records | App notification sends 24 hours; who is viewing a conversation 1 day; unused Marketplace images 30 days. |
| Incoming e-mail to customers' own mail domains, at Mailgun | Up to **3 days**. |
| Copies held by AI providers and web search | AI providers: see [Sub-processors](/en/subprocessors/). Web search queries (Brave Software, Inc., USA, under standard processing): kept up to **90 days** for billing, troubleshooting and abuse prevention ([where processing happens](/en/subprocessors/#where-processing-happens)). |

Logs are in [section 6](#logs) and backups in [section 7](#backups).

---

## 3. Automatic Deletion

A clean-up runs every night at **02:00 UTC** and removes data that has reached the end of its period in section 2. When an unusually large amount falls due at once, it may take several nights.

**Setting the retention period.** Workspace admins set **Conversation retention** for each organization, or ask Logi to change it. Logi asks for confirmation before shortening it. A changed period applies to stored conversations from the next nightly clean-up: a shorter period deletes those older than it, which cannot be undone; a longer one keeps those not yet deleted for longer. Anyone who can steer a conversation can **Keep** it (section 2.1).

---

## 4. How to Export Your Data

**Your own data.** **Download everything about me** in your settings creates one ZIP file with your data from every organization you belong to: your profile, preferences and what Logi remembers about you; sign-in identities and phones; organizations and access; conversations you started (JSON and Markdown, with files); your transcriptions and recordings; your own connections (without secrets); invitations you sent; your support requests; and apps you created. We tell you in your Inbox and by e-mail when it is ready (periods in section 2.4). Up to 10 exports a day; Logi can also make one.

**An organization's or workspace's data.** There is no self-service export of a whole organization or workspace; a workspace admin can request one at kontakt@logicnodes.ai. We deliver it in a structured, commonly used, machine-readable format (such as JSON or CSV) within 10 business days.

---

## 5. How to Delete Your Data {#deletion}

Deleted items can be restored within the windows in section 2; after that they are permanently removed from the live database, and from backups within 30 days (section 7). Anyone who can steer a conversation can delete it. You can delete single notes of Logi's memory, or everything, in **What Logi remembers about me**.

**Your account.** **Delete your account** in your settings (or a request to kontakt@logicnodes.ai) erases your account and personal data at once. Two exceptions:

- If you are the only person in your workspace, your account is disabled at once and the workspace starts its 30-day close; your account is erased when the close completes. Restoring the workspace before then cancels the deletion.
- If you are the only workspace admin of a workspace others use, first make someone else a workspace admin.

A person a workspace admin removes from their last workspace is erased the same way.

**An organization.** A workspace admin can delete an organization (**Delete organization…**). It is permanently deleted with everything in it **30 days** later, and can be cancelled until then. A workspace's only organization cannot be deleted.

**A workspace.** A closed workspace's organizations are inactive for **30 days**, during which the close can be cancelled. Then the organizations and the workspace are deleted and the subscription is cancelled.

For written confirmation of a deletion, contact kontakt@logicnodes.ai.

---

## 6. Logs and What Is Kept After Deletion {#logs}

Logs record what happened in Logi AI. We keep them as controller for a fixed period, also after a deletion request, on our legitimate interest in security, preventing fraud and establishing or defending legal claims (Art. 6(1)(f) GDPR); the nightly clean-up (section 3) deletes each record at the end of its period. Where Art. 17(3)(e) GDPR applies, they are not deleted on request. Audit records about your organization are available on request at kontakt@logicnodes.ai; your organization's support visits are listed in **Settings → Support**.

### 6.1 The audit log {#audit-log}

**What a record holds.** The event; who did it (user ID, or the staff member and the person they acted for); the workspace, organization, app or item it concerns, with the organization's name; old and new values of changed settings; IP address, browser (user agent) and sign-in session; and the time. Content, e-mail addresses and code are referred to, not copied, except in changed setting values (such as a billing contact); the records of a deleted account and of a person removed from a workspace, which hold that person's e-mail address and name; and staff records of a removed staff seat or a restored workspace admin, which hold that person's e-mail address. Audit records cannot be changed or deleted before their period ends, and stay when what they concern is deleted.

**Kept 5 years** from the event:

- everything a LogicNodes staff member does, including in the staff tools;
- everything done in a support visit, including which conversations staff opened;
- billing, reseller and discount-code events, and staff billing actions;
- plan, reseller, commission and customer-segment changes, and enterprise set-up of a workspace;
- the record, in each workspace, that a person's seat was removed because their account was deleted (no e-mail address or name);
- the record that a workspace was deleted.

**Kept 1 year** from the event: every other record, including changes to organizations, workspaces, access and settings; writes of secrets; deletions of organizations; the record of someone deleting their own account; and the record of a workspace admin removing a person, also when the removal erases them (both with the person's e-mail address and name). An account deletion carried out by staff is a staff action and kept 5 years.

**Why these periods.**

- *Staff actions and support visits (5 years):* misuse can surface long after, and a claim is time-barred only 3 years after the claimant learned of it (forældelsesloven § 3(1) and (2)).
- *Billing, reseller, discount-code and plan events (5 years):* accounting material (bogføringsloven § 12(1)) and evidence in billing disputes.
- *A deleted person's seat and a deleted workspace (5 years):* proof that and when the deletion was carried out (GDPR Art. 5(2)), and the tie to final billing.
- *Everything else (1 year):* incidents, errors and abuse normally surface within months.

### 6.2 Other logs and records

| Log | What it holds | How long it is kept |
|---|---|---|
| Support visit records (Settings → Support) | Staff member, who or what was visited, reason, conversations opened, changes made | Audit record: **5 years** (section 6.1). Visit list: **3 years** from the visit. |
| Staff opening a person's or organization's data in the staff tools | Which staff member opened what, and when | **1 year**. |
| Sign-in log (Supabase) | Sign-in and account events, IP address | With the person's account; **3 years** at most. |
| AI model call records | Model, amounts, cost, organization and conversation; no content or user ID | **13 months**. |
| Credit ledger and refused-credit records | Credit changes, who made them, a note | **13 months**. |
| Payment events from Stripe | Workspace and Stripe references | **13 months** after receipt. |
| Server logs | User IDs; e-mail addresses in some entries (account deletions, organization changes, invitations); IP addresses and status of refused or failed requests; for browser sessions, the session, organization and websites reached | **3 years** at most; a size limit can push out the oldest entries sooner. |

**When a person, organization or workspace is deleted,** the person's sign-in log goes with their account (section 5). Audit records stay for their period (section 6.1), with the person's user ID, IP address and browser and the organization's name. Support visit records stay, without the references to the person or organization.

---

## 7. Data in Backups {#backups}

The database is backed up nightly, encrypted, to a Hetzner Storage Box in Helsinki, Finland; each backup is kept **30 days**. Stored files (such as recordings, attachments and exports) are copied, encrypted, to the same Storage Box, where replaced or deleted files are kept 30 days. Supabase, our database provider, also keeps daily backups for **7 days**.

Data deleted from the live database therefore leaves the backups within **30 days**. Backups cannot be reached through the platform; we use them to recover from failures and to test recovery. Protection: [Security Architecture](/en/security-architecture/#encryption).

---

## 8. Contact

Questions about retention, export or deletion: **kontakt@logicnodes.ai**. Response times and other contacts: [Support](/en/support/#contact).

---
