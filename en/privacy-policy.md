---
layout: legal
title: Privacy Policy
last_updated: 2027-01-02
lang: en
lang_equivalent: /da/privatlivspolitik/
---

# Privacy Policy

<p class="last-updated">Last Updated: {{ page.last_updated | date: "%B %-d, %Y" }}</p>

## 1. Who we are {#controller}

LogicNodes ApS ("LogicNodes," "we," "us") provides **Logi AI**, a platform where businesses work with Logi, the AI assistant, and with their own agents, apps and integrations. This policy explains how we collect, use and share personal data when you use Logi AI: the web app at app.logicnodes.ai, the phone app and the apps Customers build on it. It gives the information required by Articles 13 and 14 GDPR.

**Controller:** LogicNodes ApS, Sletvej 2D, 8310 Tranbjerg, Denmark, CVR DK45318362, legal@logicnodes.ai. **Data Protection Officer:** dpo@logicnodes.ai.

We are established in Denmark and subject to the GDPR; our lead supervisory authority is Datatilsynet ([Section 11](#complaint)). For people in the UK, "GDPR" means the UK GDPR with the Data Protection Act 2018; in Switzerland, the revised Federal Act on Data Protection (FADP) in force from 1 September 2023.

**Who is responsible for what.** LogicNodes is the **controller** for the data we need to run your account and our business; this policy is mainly about that data. For content that a **Customer** (the business that holds a workspace and accepts our [Terms](/en/terms/)) puts into Logi AI, the Customer is the controller and we are its processor ([Section 6](#customer-data)).

## 2. What we collect

[Section 3](#legal-bases) lists the data we hold as controller, why, on what basis and for how long. Passwords are stored hashed by Supabase Auth; we never see them in plain text. Your profile photo is one you upload or one copied from your Google or Microsoft sign-in. With Sign in with Apple we keep a token in our encrypted vault, to revoke it with Apple when you delete your account. Two-step sign-in uses an authenticator app (TOTP). Cards are entered with Stripe; we do not store card numbers.

### 2.1 The phone app

- **Sign-in** - as in the web app, plus Sign in with Apple.
- **Biometric unlock** - a convenience alongside e-mail and password: if you turn it on, your e-mail and password are kept on your phone, readable only after your fingerprint or face is recognised, and used only to sign you in. If the biometric check fails or you are signed out, you sign in with e-mail and password.
- **Recording** - the app can record and upload in the background. Recordings are Customer content ([Section 6](#customer-data)).
- **Your phone** - push token, phone model, operating system and app version, registered when you allow notifications.
- **Push notifications** - sent through Apple (APNs) or Google (Firebase Cloud Messaging) in the USA, which receive only the push token, a fixed text and random identifiers of the item and its organization that only Logi AI can link ([sub-processor list](/en/subprocessors/#eu-processing)).
- **Fonts** - bundled in the app, not downloaded from Google.

### 2.2 Cookies, and what we do not collect

Logi AI sets only first-party cookies: Supabase sign-in cookies (`sb-*`) and a few of its own (language, theme, time zone, recent organizations and Microsoft administrator consent). Each one, and what the app keeps in your browser's storage, is in our [Cookie Notice](/en/cookie-notice/).

We collect no advertising or tracking data, no marketing analytics, no third-party cookies or pixels, no device fingerprints and no precise location. Your browser's time zone is kept only in a cookie on your device; we do keep IP addresses in our logs.

### 2.3 The Chrome extension {#chrome-extension}

Logi AI for Chrome lets Logi AI work on websites for your organizations, in a window of its own in your Chrome. It is optional, and works only while you are signed in to it.

- **What it reads** - the address, text and pictures of the pages open in Logi's own window, and the answers those websites give, when Logi AI has been asked to work there. Password and code fields are painted over in the pictures. Your own tabs are never read.
- **Website sign-ins** - a user name, password and code you have saved in Logi AI are sent encrypted to your Chrome and typed only on that website's own sign-in pages. They are never stored in Chrome. For e-conomic, the extension also reads the session token its own page uses, and sends it to Logi AI only for the request it was asked to make.
- **What stays in your Chrome** - your Logi AI session, which tab is Logi's, and a key that belongs to that installation. Signing out removes the session and the key.
- **Where it goes** - to Logi AI, as Customer content ([Section 6](#customer-data)). We do not sell it, and we do not use it for advertising or credit checks.

The use of information the extension receives follows the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements.

## 3. Purposes and legal bases {#legal-bases}

We use this data to sign you in, run Logi AI, tailor Logi's answers, bill the workspace, protect accounts and prevent abuse, support Customers, send essential messages (service updates, security alerts, replies; never marketing) and meet legal duties.

| What we do | Data | Legal basis | Kept |
|---|---|---|---|
| Account, preferences, access and phone | E-mail, name, photo, hashed password, sign-in identity (Google, Microsoft, Apple), two-step factor, session tokens; preferences (language, theme, notifications); seats, access, teams, usage tier, invitations; guides seen, reward tasks, credits; push token, phone model, operating system, app version | Contract, Art. 6(1)(b), or legitimate interests, Art. 6(1)(f) (below) | Until the account is deleted. Sessions: 30 days unused. Access: until you leave the workspace. Invitations: 7 days after acceptance or expiry. Phone details: 270 days after last seen |
| Billing, through Stripe | Billing contact, workspace and business name, address, VAT number, plan, usage, invoices; card details (entered with Stripe) | Contract, Art. 6(1)(b), or legitimate interests, Art. 6(1)(f) (below); legal obligation, Art. 6(1)(c) (bogføringsloven § 12(1)) | Billing periods and usage: 5 years from end of financial year. Credit ledger and Stripe events: 13 months. Stripe: its own terms ([Section 5](#recipients)) |
| Sanctions screening ([Terms §3.5](/en/terms/#sanctions)) | Names of the workspace and its organizations; name, country and tax ID in the billing details | Legal obligation, Art. 6(1)(c) (Regulations (EU) No 269/2014 and 833/2014) | The customer relationship, then 5 years |
| Support visits and staff access | Staff identity, who or what was visited, reason, conversations opened, changes made, IP address | Legitimate interests, Art. 6(1)(f) (support, platform integrity) | Audit records 5 years; list in Settings → Support 3 years; staff views 1 year |
| Audit logs | User ID, IP address, browser, event, what it concerns; for a deleted account or a removed person, their e-mail and name | Legitimate interests, Art. 6(1)(f) (security, legal claims); erasure limited by Art. 17(3)(e) | 1 or 5 years ([data retention §6.1](/en/data-retention/#audit-log)) |
| Record of a deleted account | E-mail, name, how and by whom it was deleted | Legitimate interests, Art. 6(1)(f) (fraud, legal claims); erasure limited by Art. 17(3)(e) | 1 year |
| Sign-in log | Sign-in and account events, IP address | Legitimate interests, Art. 6(1)(f) (security) | With your account; 3 years at most |
| Server logs | User IDs; e-mail addresses in some entries (account deletions, organization changes, invitations); IP addresses of refused or failed requests | Legitimate interests, Art. 6(1)(f) (operating and securing the service) | 3 years at most; a size limit can overwrite the oldest entries sooner |
| Support requests and enquiries | Contact details, the request, messages, correspondence | Legitimate interests, Art. 6(1)(f) (answering you, documenting what was agreed) | Support requests: 3 years after closing ([Data Retention](/en/data-retention/#periods)); other correspondence: its duration plus a reasonable period |
| Aggregate usage statistics | Platform metadata (such as AI model call records, without content) and Vercel Analytics | Legitimate interests, Art. 6(1)(f) (deciding what to build) | AI model call records 13 months |

Sanctions screening data goes to the competent authorities where the law requires a report. Usage statistics are made only from records of feature use, never from conversation or Customer content; only totals are reported, and they are never shared with third parties.

**Visitors to Customers' apps.** On a Customer's own domain, Vercel Web Analytics counts page views without cookies; we do this as the Customer's processor under the [DPA](/en/data-processing-agreement/).

We use no data for advertising or for purposes not listed here, and we do not use your personal data to train, fine-tune or evaluate AI models.

**Legitimate interests.** Where we rely on Art. 6(1)(f), we have weighed our interests against yours (the nature of the data, how little the processing intrudes, and what users of a business platform reasonably expect, including staff support), and your rights and freedoms do not override them. You may object at any time ([Section 10](#your-rights)).

**Contract or legitimate interests.** We rely on contract (Art. 6(1)(b)) where you are our contracting party yourself, for example as a sole trader holding the workspace. Where you use Logi AI as an employee or other person at a Customer, the contract is with the Customer, and we rely on our and the Customer's legitimate interest in providing the service it ordered for its people (Art. 6(1)(f)).

**Consent.** The processing in the table is not based on consent. Where we ask for your consent to something else, you can withdraw it at any time, as easily as you gave it, without affecting earlier processing.

**Do you have to give us the data?** Your e-mail address is needed to create an account and sign in; without it you cannot use Logi AI. Billing data is needed for the Customer's contract, and the Bookkeeping Act requires us to keep it. No law or contract requires the rest: you choose to give it, or it arises as you use Logi AI.

**Where the data comes from.** Mostly from you. Also: your identity from Google, Microsoft or Apple when you sign in with them; your name, e-mail, seat and access from the Customer's workspace admins and people who invite you or share with you; billing data from the Customer's billing contact and Stripe; and log entries from our systems as you, others in your workspace or LogicNodes staff act in your account.

## 4. How long we keep data

Periods for the data we control are in the table above; content, deleted items and backups are on our [Data Retention](/en/data-retention/#periods) page.

## 5. Who we share data with {#recipients}

We do not sell, rent or trade personal data, and share none with advertising networks or data brokers. We share it only:

- **With service providers (sub-processors)**, bound by contract to use the data only for their service to us, protect it, and delete or return it when the service ends: hosting, database, e-mail and billing. Billing runs through Stripe Payments Europe, Limited (Ireland) and Stripe, LLC (USA); Stripe is also an independent controller for fraud prevention, anti-money-laundering and its regulated payment services. The [sub-processor list](/en/subprocessors/) names the others, with purpose and location.
- **Where the law requires it**, or where we believe in good faith it is needed to comply with the law, protect our rights, property or safety, investigate fraud or security issues, or guard against legal liability.
- **At your request or on your instruction.**
- **Within Logi AI.** People in your organization see what is shared with them ("Who can use it": Only me / Everyone at ‹organization› / Chosen people); workspace admins reach every organization of their workspace. Creator profiles in the Marketplace are public. A problem reported with an installed package reaches its **creator**'s organization as a masked issue report that never names who wrote the messages ([DPA](/en/data-processing-agreement/#package-issues)).

### 5.1 Integrations and connections

When a Customer's people connect an integration, data flows between Logi AI and that service at the Customer's direction. That service's own terms and privacy policy govern its processing, and LogicNodes is not responsible for it. An AI account a workspace connects works for the Customer, not for us.

**If you connect your own account** (for example your mailbox), its data comes into the organization's conversations, visible to the people with access to them, and follows the organization's retention period ([Terms](/en/terms/#integrations)).

**Google user data.** Logi AI's use and transfer of information received from Google APIs to any other app will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Data from Google Workspace APIs is used only to provide the features you use it for, and passed to our sub-processors (such as the AI model provider) only for those features. It is not sold, not used for advertising, and not transferred or used to create, train or improve any machine learning or artificial intelligence model, generalised or non-personalised. LogicNodes staff read it only in support you agreed to by accepting the Terms, which your organization can switch off; in emergency access for security, abuse or legal reasons; or where the law requires ([Section 7](#staff-access)).

### 5.2 Bank Connect

With **Bank Connect**, Logi AI fetches the organization's statements from its own bank and, when payments are used, sends payment files (payee's name, account number, amount, reference and date) to that bank within the organization's approval settings and limits ([Terms](/en/terms/#bank-connect)). Statements hold counterparties' names, account numbers, amounts and texts; transactions Logi looks up enter the conversation and so reach the AI provider in use. Retention: [Data Retention](/en/data-retention/#periods). The bank is an independent controller, not our sub-processor; the Customer is the controller for the people in its bank data.

## 6. Content in a Customer's workspace {#customer-data}

Conversations, files, recordings and transcriptions, organization knowledge and memory (including what Logi remembers about you), data that integrations bring in, and e-mails and webhook calls sent to agents (with the sender's details) belong to the Customer. For this content the **Customer is the controller** and LogicNodes is its **processor** under our [Data Processing Agreement](/en/data-processing-agreement/), acting on the Customer's documented instructions and not for our own purposes. **Questions and requests about this content go to the Customer**, for example your employer. If you send one to us, we pass it to the Customer and tell you so.

The content can hold any personal data, including special categories (Art. 9 GDPR) and CPR numbers. We do not inspect it; the Customer needs its own legal basis and informs the people concerned ([DPA: special categories](/en/data-processing-agreement/#sensitive-data)). Where it is processed, and the rules for special category data: [Where processing happens](/en/subprocessors/#where-processing-happens).

**People who use a Customer's apps** get the Customer's own privacy notice. How long we keep outsiders' sign-in accounts: [Data Retention](/en/data-retention/#periods); what a visitor's browser keeps: [Cookie Notice](/en/cookie-notice/).

## 7. Security and staff access {#staff-access}

Data is encrypted in transit (TLS) and at rest, including nightly database backups, and row-level security separates organizations. No internet transmission is completely secure. Details: [Security Architecture](/en/security-architecture/).

A limited number of authorised staff, under NDA and trained in handling customer data, read customer content only:

- in support the user agreed to by accepting the Terms, which the organization can switch off ("Logi AI support may come in when it helps you" in Settings → Support), and then only where strictly necessary;
- in emergency access (break-glass) for security, abuse or legal reasons: 1 to 24 hours, with a written reason, notified by e-mail, also when support access is off;
- where the law requires.

Every action is tied to a named staff member, audit-logged and listed in Settings → Support. Staff use Claude Code through Anthropic only for platform work, never with customer data or production logs; where support needs customer data, they use Claude Code through Google Cloud Vertex AI in the EU. Full terms, which the Customer agrees to by accepting the Terms: [DPA on staff access](/en/data-processing-agreement/#staff-access).

## 8. International transfers {#transfers}

We store personal data in the EU and do not transfer it outside the EEA for storage; each provider's location is on the [sub-processor list](/en/subprocessors/). Some providers are US companies or US-owned, so remote access from outside the EEA (for example support) and US law can mean a transfer, covered by the mechanisms below.

Where a provider processes data we control outside the EEA, the transfer relies on the **EU-US Data Privacy Framework** (adequacy decision of 10 July 2023) where the provider is certified, and otherwise on the **Standard Contractual Clauses** (Decision (EU) 2021/914), Module 2. Billing data Stripe, LLC processes in the USA relies on the Data Privacy Framework, under which it is certified. Customer content that a workspace's switches for services outside the EU send outside the EEA uses the mechanism listed for that choice in [Where processing happens](/en/subprocessors/#where-processing-happens) and the [DPA on transfers](/en/data-processing-agreement/#transfers). Copies of the clauses are available on request.

**Two exceptions.** Push notifications through Apple (APNs) in the USA have no transfer mechanism, as Apple offers none; they carry only the push token, a fixed text and random identifiers of the item and its organization that only Logi AI can link, never content. Web search queries go to Brave Software, Inc. in the USA under the SCC in Brave's addendum, which Brave says does not cover the queries; keep sensitive data out of searches.

Under UK law we use the UK International Data Transfer Agreement or the UK Addendum to the EU clauses; under the Swiss FADP, the clauses apply with references to the GDPR read as the FADP and Swiss law.

## 9. Automated decisions {#automated-decisions}

LogicNodes makes no decisions about you by automated means that have legal or similarly significant effects (Art. 22 GDPR).

Automations in Logi AI are set up by the Customer and act only within its set-up and approval settings ([Terms](/en/terms/#ai-outputs)); Bank Connect payments follow the Customer's approval settings and limits ([Terms §9.3](/en/terms/#bank-connect)). Where a Customer's automations may significantly affect people, the Customer, as controller, is responsible for Art. 22, including human review, explanations and a way to contest; LogicNodes does not provide these safeguards for it ([DPA](/en/data-processing-agreement/#sensitive-data)).

## 10. Your rights {#your-rights}

Under the GDPR, subject to its conditions and exemptions, you have the right to:

- **Access (Art. 15)** - a copy of your data and how we process it.
- **Rectification (Art. 16)** - correct or complete your data.
- **Erasure (Art. 17)** - except where the law requires us to keep data (such as billing records under the Bookkeeping Act) or for legal claims.
- **Restriction (Art. 18)** - have us store but not use your data while its accuracy or your objection is checked, or where you need it for a legal claim.
- **Portability (Art. 20)** - receive data you gave us under contract in a structured, machine-readable format, and pass it to another controller.
- **Object (Art. 21)** - to processing based on legitimate interests; we then stop unless we have compelling grounds or need it for legal claims. You can always object to direct marketing; we send none.
- **Not be subject to automated decisions (Art. 22)** - see [Section 9](#automated-decisions).
- **Complain** to a supervisory authority ([Section 11](#complaint)).

**In your settings** you can:

- **"Download everything about me"**: one ZIP file with your profile, conversations and other data about you ([Data Retention](/en/data-retention/), section 4). A Customer can ask us to export an organization's data (such as JSON or CSV).
- Change your name, photo and language; times are shown in your browser's time zone. For anything else, contact us.
- **"What Logi remembers about me"**: see and delete Logi's notes about you, or "Forget everything…" in every organization.
- **"Delete your account"** (or ask kontakt@logicnodes.ai); how and when: [Data Retention](/en/data-retention/#deletion), section 5. We keep only the audit and billing records, support requests and server logs in [Section 3](#legal-bases). Content in an organization belongs to the Customer: ask the Customer to delete it.

You can opt out of non-essential messages; we may still send those your account's security needs.

**Asking us.** E-mail legal@logicnodes.ai, subject "GDPR Rights Request", with the right you want to use and enough to identify you. We may verify your identity and use that information for nothing else. We answer without undue delay and within **30 calendar days** (Art. 12(3)); for complex or numerous requests we may extend by two months, telling you why within the first 30 days. It is free, but we may charge a reasonable fee for, or refuse, manifestly unfounded or excessive requests.

## 11. Complaints {#complaint}

You can complain to a supervisory authority, in particular where you live or work or where the alleged breach took place. Our lead authority is Datatilsynet (Danish Data Protection Agency), Carl Jacobsens Vej 35, 2500 Valby, Denmark; [datatilsynet.dk](https://www.datatilsynet.dk), dt@datatilsynet.dk. UK: Information Commissioner's Office (ICO), Wycliffe House, Water Lane, Wilmslow, Cheshire SK9 5AF; ico.org.uk. Switzerland: Federal Data Protection and Information Commissioner (FDPIC); edoeb.admin.ch.

## 12. Changes to this policy

We tell you about material changes at least **14 days** before they take effect, by e-mail to each workspace's admins and billing contact and with a notice on our website, and update the date at the top. Changes that do not affect your rights, such as typo fixes, may be made without notice. Using Logi AI after a change takes effect means you accept it.

## 13. Contact

**legal@logicnodes.ai**; DPO: dpo@logicnodes.ai. We aim to answer privacy questions within 5 business days (rights requests: [Section 10](#your-rights)).

LogicNodes ApS  
Sletvej 2D  
8310 Tranbjerg  
Denmark  
CVR: DK45318362

---

## Change Log

| Date | Section |
|---|---|
| 2026-12-07 | Full rewrite; restructured. |
| 2026-12-09 | §8: services outside the EU are now three workspace switches. |
