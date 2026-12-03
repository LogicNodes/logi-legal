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

This page sets out how long Logi AI keeps data, how to export and delete it, and what backups hold. We keep data only as long as the service needs it. LogicNodes' duties as processor, including deletion and return of data at the end of the service, are in the [Data Processing Agreement](/en/data-processing-agreement/#deletion); where data is processed is on the [Sub-processors](/en/subprocessors/#where-processing-happens) page.

---

## 2. Retention Periods {#periods}

### 2.1 Conversations

| Data | How long it is kept |
|---|---|
| Conversations (messages, files, tool results and run history) | The organization's retention period: **1 to 365 days, default 90**, counted from when the conversation finished. Set by workspace admins for each organization (section 3). |
| Kept conversations (**Keep**) | Until someone un-keeps or deletes the conversation. There is **no maximum**. |
| Transcriptions and recordings | The organization's retention period, counted from when the transcription finished. **This applies even when the conversation is kept:** Keep does not protect transcriptions or recordings. |
| Deleted conversations | Can be restored for **7 days**, then permanently removed. |
| E-mails and webhook calls that start a conversation (trigger deliveries: content, headers and sender) | **30 days** after the delivery settles or was last seen; pending ones until they settle. Hourly counts of refused deliveries: 30 days. |
| Browser automation (websites, in preview) | Step inputs, errors and masked screenshots: the organization's retention period. Step status and result: **400 days**. Closed browser sessions: **90 days**. A screenshot of terms Logi accepted on a website: while that website sign-in exists. |
| App jobs and script runs | **30 days**. |
| Background jobs | Platform jobs **7 days**; failed or cancelled jobs **90 days**; jobs shown to a person **13 months**. |

### 2.2 What you build and keep

| Data | How long it is kept |
|---|---|
| Agents, apps (including their data and files) and packages | Until deleted. A deleted agent, app or package stays in the archive for **30 days**, where it can be restored, and is then removed. |
| Unpublished saved versions of an agent or app | **90 days**, except the 50 newest. |
| Logi's memory, agents' memory and organization knowledge | Until deleted. A deleted organization document stays in the trash for **30 days**. A person can read, change and delete what Logi remembers about them in **What Logi remembers about me**. |
| Former shared memory (copied when Logi's memory became personal on 29 October 2026) | Deleted 90 days after the copy was made; the deleted copies are kept 30 more days. |
| Integrations and connections | Until removed. A removed integration can be undone for **30 days**, then it is deleted with its connections. A disconnected connection's secrets are deleted **30 days** after disconnecting. |
| Your own AI accounts (connected by a workspace admin) | Until disconnected. A disconnected account and its secret are deleted after **30 days**. |
| Connection setup links sent to someone else (including the recipient's e-mail address) | **30 days** after the link is revoked, used or expired. |

### 2.3 Bank Connect

| Data | How long it is kept |
|---|---|
| Bank statements, account reports and notifications fetched from the bank, and the bank's raw (encrypted) replies | **Until the organization is deleted.** Disconnecting Bank Connect does **not** delete them. You can ask us to delete them at kontakt@logicnodes.ai. |
| Bank transactions looked up in a conversation | Follow the organization's conversation retention period. |
| The organization's bank key and certificate | Deleted **30 days** after Bank Connect is disconnected. Disconnecting does not cancel the certificate at the bank: ask your bank to block the agreement. |

**Payments.** Payment records (each payment file sent to the bank, and the log of payments, any approvals and the bank's answers) are kept **while the organization exists**, and returned or deleted when the service ends ([DPA B.17](/en/data-processing-agreement/#deletion)); disconnecting Bank Connect does not delete them. Keeping the Customer's accounting records is the Customer's duty (bogføringsloven § 12). The audit log keeps a record of each payment instruction ([section 6.1](#audit-log)).

### 2.4 People, accounts and support

| Data | How long it is kept |
|---|---|
| Your account and profile (e-mail, name, picture, preferences) | Until your account is deleted (section 5). |
| An account LogicNodes reasonably believes is abandoned | May be deleted after an e-mail notice ([Terms §11.1](/en/terms/)). |
| Invitations | **7 days** after being accepted or expiring. |
| Inbox items | **90 days** after being resolved. Unresolved items are kept until resolved. |
| Phones signed in to the app (for notifications) | Removed after **270 days** unseen. |
| Accounts of people outside the organization who sign in to an app with an e-mail code | Deleted after **30 days** without a sign-in, unless an app or an open invitation still names them. |
| Your data export (ZIP file) | Deleted after **7 days**; the download link works for 24 hours. |
| Support requests | A resolved request closes 14 days after its last message, ending staff access to the conversations attached to it. The request and its messages are deleted **3 years** after closing, or with the account of the person who made it. |
| Package issues (sent to a package's creator) | Closed issues are deleted **24 months** after closing. An issue whose fix is installed closes 14 days later. |
| Outside AI connections (not generally available) | An unused authorisation is revoked after 90 days and deleted 90 days later. Records of its calls and reads: 30 days; reads marked as evidence of what was disclosed: 400 days. |

### 2.5 Billing, usage and records

| Data | How long it is kept |
|---|---|
| Record of a closed workspace (its name and billing IDs, tying the final invoice to it) | **5 years** from the end of the financial year (bogføringsloven § 12(1)), then deleted. |
| Billing periods and daily usage | **5 years** from the end of the financial year (Danish Bookkeeping Act, bogføringsloven § 12(1)). |
| Invoices, Stripe payment records and the billing records behind them | **5 years** from the end of the financial year in which they were created (Danish Bookkeeping Act, bogføringsloven § 12(1)). Legal basis: Art. 6(1)(c) GDPR (legal obligation). |
| Sanctions screening record ([Terms §3.5](/en/terms/#sanctions)) | For the customer relationship, then **5 years**. |

### 2.6 Operations and backups

| Data | How long it is kept |
|---|---|
| Short-lived technical records | App notification sends 24 hours; who is viewing a conversation 1 day; unused Marketplace images 30 days. |
| Incoming e-mail to customers' own mail domains, at Mailgun | Up to **3 days**. |
| Copies held by AI providers and web search | What each AI provider keeps is on the [Sub-processors](/en/subprocessors/) page. Under standard processing, web search queries go to Brave Software, Inc. in the USA, which keeps a record of them for up to **90 days** (billing, troubleshooting and abuse prevention); see [where processing happens](/en/subprocessors/#where-processing-happens). |

Logs are in [section 6](#logs) and backups in [section 7](#backups).

---

## 3. Automatic Deletion

A clean-up runs every night at **02:00 UTC** and removes the data that has reached the end of its period in section 2. Scheduled organization deletions run at 02:15 UTC, and the knowledge trash and removed integrations are emptied later the same night. When an unusually large amount falls due at once, the clean-up may spread it over several nights.

**Setting the retention period.** Workspace admins set **Conversation retention** for each organization, or ask Logi to change it. Logi asks for confirmation on a card before it shortens the period, because what the shorter period deletes cannot be brought back. A changed period applies to conversations already stored from the next nightly clean-up: shortening it deletes those older than the new period; lengthening it keeps those not yet deleted for longer. Anyone who can steer a conversation can **Keep** it (section 2.1).

---

## 4. How to Export Your Data

**Your own data.** In your settings, **Download everything about me** creates one ZIP file with your data from every organization you belong to: your profile, preferences and what Logi remembers about you; your sign-in identities and phones; your organizations and access; the conversations you started (as JSON and Markdown, with their files); your transcriptions and recordings; your own connections (without secrets); invitations you sent; your support requests; and the apps you created. We tell you in your Inbox and by e-mail when it is ready (the link and file periods are in section 2.4). You can make up to 10 exports a day, or ask Logi to make one.

**An organization's or workspace's data.** There is no self-service export of a whole organization or workspace; a workspace admin can request one at kontakt@logicnodes.ai. We deliver it in a structured, commonly used, machine-readable format (such as JSON or CSV) within 10 business days.

---

## 5. How to Delete Your Data {#deletion}

Deletion comes with the restore windows in section 2, so that a mistake can be undone; after them data is permanently removed from the live database, and from backups within 30 days (section 7). Anyone who can steer a conversation can delete it. A deleted agent, app or package goes to the archive with everything in it. You can delete single notes of Logi's memory, or everything, in **What Logi remembers about me**.

**Your account.** **Delete your account** in your settings (or a request to kontakt@logicnodes.ai) erases your account and personal data at once. Two exceptions:

- If you are the only person in your workspace, your account is disabled at once, the workspace starts its 30-day close, and your account is erased when the close completes. Restoring the workspace before then cancels the deletion.
- If you are the only workspace admin of a workspace other people use, make someone else a workspace admin first.

A person whom a workspace admin removes from their last workspace is erased the same way.

**An organization.** A workspace admin can delete an organization (**Delete organization…**). Its deletion is scheduled **30 days** ahead and can be cancelled until then; on that date it is permanently deleted, with everything in it. The workspace's only organization cannot be deleted.

**A workspace.** When a workspace is closed, its organizations are inactive for **30 days**, during which the close can be cancelled. Then the organizations and the workspace are deleted and the subscription is cancelled.

If you need written confirmation of a deletion (for example for a GDPR erasure request), contact kontakt@logicnodes.ai.

---

## 6. Logs and What Is Kept After Deletion {#logs}

Logs record what happened in Logi AI. We keep them as controller, on our legitimate interest in security, preventing fraud and establishing or defending legal claims (Art. 6(1)(f) GDPR), for a fixed time also after a deletion request; the nightly clean-up (section 3) deletes each record at the end of its period. Where Art. 17(3)(e) GDPR applies, they are not deleted on request. Audit records about your organization are available on request at kontakt@logicnodes.ai, and your organization's support visits are listed in **Settings → Support**.

### 6.1 The audit log {#audit-log}

**What a record holds.** The kind of event; who did it (the person's user ID, or the staff member, and the person a staff member acted for); the workspace, organization, app or item it concerns, with the organization's name; for changed settings, the old and new values of the fields involved; the IP address, browser (user agent) and sign-in session; and the time. Content, e-mail addresses and code are named in a record, not copied into it, except in changed setting values (such as a billing contact). Another exception is the record of a deleted account, which holds that person's e-mail address and name. Audit records cannot be changed or deleted, except by the clean-up at the end of their period, and they stay when the person, organization or workspace they concern is deleted.

**Kept 5 years** from the event:

- everything a LogicNodes staff member does, including in the staff tools;
- everything done in a support visit, including which conversations staff opened;
- billing, reseller and discount-code events, and staff billing actions;
- plan changes, reseller and commission changes, customer-segment changes and enterprise set-up of a workspace;
- the record, in each workspace, that a person's seat was removed because their account was deleted (it holds no e-mail address or name);
- the record that a workspace was deleted.

**Kept 1 year** from the event: every other record. These include changes to organizations, workspaces, people's access and settings; writes of secrets; deletions of organizations; and the record written when someone deletes their own account, which holds the deleted person's e-mail address and name. If a staff member carries out an account deletion, that record is a staff action and is kept 5 years.

**Why these periods.**

- *Staff actions and support visits (5 years):* they show who at LogicNodes reached a Customer's data and what they did. Misuse can come to light long after, and a claim is time-barred only 3 years after the claimant learned of it (forældelsesloven § 3(1) and (2)).
- *Billing, reseller, discount-code and plan events (5 years):* they are the record behind invoices, credits and commission, kept like other accounting material (bogføringsloven § 12(1)), and settle disputes over what was charged or paid.
- *A deleted person's seat and a deleted workspace (5 years):* they prove that and when the deletion was carried out (GDPR Art. 5(2)) and tie the final billing to the workspace.
- *Everything else (1 year):* security incidents, errors and abuse normally come to light within months.

### 6.2 Other logs and records

| Log | What it holds | How long it is kept |
|---|---|---|
| Support visit records (the list in Settings → Support) | The staff member, the person or organization visited, the reason, the conversations opened and the changes made | The audit record of each visit: **5 years** (section 6.1). The visit list itself: **3 years** from the visit, also after the person or organization visited is deleted. |
| Records of staff opening a person's or organization's data in the staff tools | Which staff member opened which person or organization, and when | **1 year**. |
| Sign-in log (our sign-in provider, Supabase) | Sign-in and account events, with IP address | Deleted with the person's account, and after **3 years** at the latest. |
| AI model call records | Model, amounts, cost, the organization and conversation; no content and no user ID | **13 months**. |
| Credit ledger and refused-credit records | Credit changes, with the person who made them and a note | **13 months**. |
| Payment events from Stripe | Workspace and Stripe references | **13 months** after processing. |
| Server logs on our production servers | User IDs; e-mail addresses in some entries (account deletions, organization changes, invitations); IP addresses and status of refused or failed requests; for browser sessions, the session, organization and websites reached | At most **3 years**; a size limit can push out the oldest entries sooner. |

**When a person, organization or workspace is deleted,** a person's sign-in log goes with their account (section 5). Audit records stay for their period (section 6.1), with the person's user ID, IP address and browser and the organization's name. Support visit records stay, without the references to the person or organization.

---

## 7. Data in Backups {#backups}

We back up the database every night, encrypted, to a Hetzner Storage Box in Helsinki, Finland, and keep each backup for **30 days**. Stored files (such as recordings, attachments and exports) are copied, encrypted, to the same Storage Box, and files that are replaced or deleted are kept there for 30 days. Our database provider, Supabase, also keeps its own daily backups for **7 days**.

Data deleted from the live database therefore leaves the backups within **30 days**. Backups cannot be reached through the platform; we use them to recover from a failure and to test recovery. How backups are protected is described in the [Security Architecture](/en/security-architecture/#encryption).

---

## 8. Contact

Questions about data retention, export or deletion: **kontakt@logicnodes.ai**. Response times and our other contacts are on the [Support](/en/support/#contact) page.

---
