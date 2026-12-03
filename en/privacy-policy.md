---
layout: legal
title: Privacy Policy
last_updated: 2026-12-02
lang: en
lang_equivalent: /da/privatlivspolitik/
---

# Privacy Policy

<p class="last-updated">Last Updated: {{ page.last_updated | date: "%B %-d, %Y" }}</p>

## 1. Who we are {#controller}

LogicNodes ApS ("LogicNodes," "we," "us") provides **Logi AI**, a platform in which businesses work with Logi, the AI assistant, and with their own agents, apps and integrations. This policy explains how we collect, use and share personal data when you use Logi AI: the web app at app.logicnodes.ai, the phone app, and the apps that Customers build on it. It gives the information required by Articles 13 and 14 of the GDPR.

**Controller:** LogicNodes ApS, Sletvej 2D, 8310 Tranbjerg, Denmark, CVR DK45318362, legal@logicnodes.ai. **Data Protection Officer:** dpo@logicnodes.ai.

We are established in Denmark and subject to the GDPR directly; our lead supervisory authority is Datatilsynet ([Section 11](#complaint)). For people in the UK, "GDPR" here means the UK GDPR, read with the Data Protection Act 2018; for people in Switzerland, the Swiss Federal Act on Data Protection (FADP) as revised from 1 September 2023.

**Who is responsible for what.** LogicNodes is the **controller** for the data we need to run your account and our business, and this policy is mainly about that data. For the content that a **Customer** (the business that holds a workspace and accepts our [Terms](/en/terms/)) puts into Logi AI, the Customer is the controller and we are its processor ([Section 6](#customer-data)).

## 2. What we collect

The table in [Section 3](#legal-bases) lists the data we hold as controller, why, on what basis and for how long. A password, if you use one, is hashed and stored by Supabase Auth, and we never see it in plain text. Your profile photo is one you upload or that we copy from your Google or Microsoft sign-in. With Sign in with Apple we keep a token in our encrypted vault so that we can revoke it with Apple when you delete your account. Two-step sign-in uses an authenticator-app (TOTP) factor. Cards are entered directly with Stripe; we do not store card numbers.

### 2.1 The phone app

- **Sign-in** - as in the web app, plus Sign in with Apple.
- **Biometric unlock** - if you turn it on, the app keeps your e-mail and password on your phone, readable only after your fingerprint or face is recognised (no passcode fallback), and uses them only to sign you in.
- **Recording** - the app can record in the background and upload recordings as background tasks. Recordings are Customer content ([Section 6](#customer-data)).
- **Your phone** - a push token, the phone model, operating system and app version, registered when the phone allows notifications from the app.
- **Push notifications** - go through Apple (APNs) or Google (Firebase Cloud Messaging) in the USA, which receive only the push token and a fixed text, never names, the organization's name, approval titles or content ([sub-processor list](/en/subprocessors/#eu-processing)).
- **Fonts** - bundled; the app does not download fonts from Google.

### 2.2 Cookies, and what we do not collect

Logi AI sets only first-party cookies: Supabase sign-in session cookies (`sb-*`) and a few preference cookies (language, theme, reduced motion, time zone and recent organizations). Each one, and what the app keeps in your browser's storage, is in our [Cookie Notice](/en/cookie-notice/).

We collect no advertising or cross-site tracking data, no analytics for marketing, no third-party cookies or tracking pixels, no device fingerprints and no precise location (such as GPS). We do keep your time zone, and IP addresses in our logs.

## 3. Purposes and legal bases {#legal-bases}

We use this data to sign you in, run Logi AI, tailor Logi's answers, bill the workspace, protect accounts and prevent abuse, support Customers, send essential messages (service updates, security alerts, replies; never marketing), and meet legal duties.

| What we do | Data | Legal basis | Kept |
|---|---|---|---|
| Account, preferences, access and phone | E-mail, name, photo, hashed password, identity from Google, Microsoft or Apple, two-step factor, session tokens; preferences (language, time zone, theme, reduced motion, notifications); seats, access to organizations and things in them (Can use / Can edit), teams, usage tier, invitations; guides seen, reward tasks and credits; push token, phone model, operating system, app version | Contract, Art. 6(1)(b), or legitimate interests, Art. 6(1)(f) (see below the table) | Until the account is deleted; a session ends after 30 days without use; access ends when you leave the workspace; pending invitations 7 days after acceptance or expiry; phone details 270 days after the phone was last seen |
| Billing, through Stripe | Billing contact, workspace and business name, address, VAT number, plan, usage, invoices; card details entered with Stripe | Contract, Art. 6(1)(b), or legitimate interests, Art. 6(1)(f) (see below the table); legal obligation, Art. 6(1)(c) (bogføringsloven § 12(1)) | Billing periods and usage 5 years from the end of the financial year; credit ledger and Stripe events 13 months. Stripe keeps payment data under its own terms ([Section 5](#recipients)) |
| Sanctions screening ([Terms §3.5](/en/terms/#sanctions)) | Names of the workspace and its organizations; the name, country and tax ID in the billing details | Legal obligation, Art. 6(1)(c) (Regulations (EU) No 269/2014 and 833/2014). Recipients: the competent authorities where the law requires a report | For the customer relationship, then 5 years |
| Support visits and staff access | Staff identity, organization or person visited, reason, conversations opened, changes made, IP address | Legitimate interests, Art. 6(1)(f) (support, platform integrity) | 5 years (audit records); the list in Settings → Support 3 years; staff views of a customer 1 year |
| Audit logs | User ID, IP address, browser, event type, what it concerns; the record of a deleted account also holds its e-mail and name | Legitimate interests, Art. 6(1)(f) (security, legal claims; erasure limited by Art. 17(3)(e)) | 1 or 5 years by class ([data retention §6.1](/en/data-retention/#audit-log)) |
| Record of a deleted account | E-mail, name, how and by whom it was deleted | Legitimate interests, Art. 6(1)(f) (fraud, legal claims; erasure limited by Art. 17(3)(e)) | 1 year |
| Sign-in log | Sign-in and account events, IP address | Legitimate interests, Art. 6(1)(f) (security) | Deleted with your account, and after 3 years at the latest |
| Server logs | User IDs, and e-mail addresses in some entries (account deletions, organization changes, invitations); IP addresses of refused or failed requests | Legitimate interests, Art. 6(1)(f) (operating and securing the service) | At most 3 years; a size limit can overwrite the oldest entries sooner |
| Support requests and enquiries | Contact details, the request and its messages, correspondence | Legitimate interests, Art. 6(1)(f) (answering you, documenting what was agreed) | Support requests: 3 years after the request closes ([Data Retention](/en/data-retention/#periods)); other correspondence: the correspondence plus a reasonable period |
| Aggregate usage statistics | Platform metadata (such as AI model call records, without conversation content) and Vercel Analytics | Legitimate interests, Art. 6(1)(f) (deciding what to build); made only from platform records of feature and functionality use, never from conversation or Customer content; only totals are reported, never shared with third parties | AI model call records 13 months |

**Visitors to Customers' apps.** On a Customer's own domain, Vercel Web Analytics counts page views without cookies; we do this for the Customer, as its processor under the [DPA](/en/data-processing-agreement/).

We use no data for advertising or for purposes not listed here, and we do not use your personal data to train, fine-tune or evaluate AI models.

**Legitimate interests.** Where we rely on Art. 6(1)(f), we have weighed our interest against yours: the nature of the data, how little the processing intrudes, and what users of a business platform reasonably expect, including staff support. Our interests are not overridden by your rights and freedoms. You may object at any time ([Section 10](#your-rights)).

**Contract or legitimate interests.** Contract (Art. 6(1)(b)) is our basis where you are our contracting party yourself, for example when you hold the workspace as a sole trader. Where you use Logi AI as an employee or other person at a Customer, the contract is with the Customer, and we rely instead on our and the Customer's legitimate interest in providing the service the Customer has ordered for its people (Art. 6(1)(f)).

**Consent.** We do not base the processing in the table on consent. Where we ask for your consent to something else, you can withdraw it at any time, as easily as you gave it, without affecting the lawfulness of what we did before.

**Do you have to give us the data?** Your e-mail address is needed to create an account and sign in; without it you cannot use Logi AI. The billing data is needed for the Customer's contract, and the Bookkeeping Act requires us to keep it. Beyond that, no law or contract requires you to give us data: the rest you choose to give, or it arises as you use Logi AI.

**Where the data comes from.** Mostly from you. Some comes from others: your identity from Google, Microsoft or Apple when you sign in with them; your name, e-mail address, seat and access from the Customer's workspace admins and the people who invite you or share things with you; billing data from the Customer's billing contact and from Stripe; and log entries from our systems as you, others in your workspace or LogicNodes staff act in your account.

## 4. How long we keep data

The table above gives the periods for the data we control; content, deleted items and backups are on our [Data Retention](/en/data-retention/#periods) page.

## 5. Who we share data with {#recipients}

We do not sell, rent or trade personal data, and we share none with advertising networks or data brokers. We share it only:

- **With service providers (sub-processors)**, bound by contract to use the data only for their service to us, protect it, and delete or return it when the service ends: for our own data, hosting, database, e-mail and billing providers. Billing runs through Stripe Payments Europe, Limited (Ireland) and Stripe, LLC (USA); Stripe is also an independent controller for fraud prevention, anti-money-laundering checks and its regulated payment services. Stripe is named here; the [sub-processor list](/en/subprocessors/) names the others, with purpose and location.
- **Where the law requires it**, or where we believe in good faith it is needed to comply with the law, protect our rights, property or safety, investigate fraud or security issues, or guard against legal liability.
- **At your request or on your instruction**, for example when you ask us to pass data to someone.
- **Within Logi AI.** People in your organization see what is shared with them ("Who can use it": Only me / Everyone at ‹organization› / Chosen people), and workspace admins reach every organization of their workspace. Creator profiles in the Marketplace are public. A problem reported with an installed package reaches its **creator**'s organization as a masked issue report that never names who wrote the messages ([DPA](/en/data-processing-agreement/#package-issues)).

### 5.1 Integrations and connections

When a Customer's people connect an integration (for example Google Workspace, Microsoft 365, Shopify or an accounting system), data flows between Logi AI and that service at the Customer's direction. That service's own terms and privacy policy govern its processing, and LogicNodes is not responsible for it. When a workspace connects its own AI account, that provider works for the Customer, not for us.

Which connection Logi uses is set out in the [Terms](/en/terms/#integrations). **If you connect your own account** (for example your mailbox), its data comes into the organization's conversations, visible to the people with access to them, and follows the organization's retention period.

**Google user data.** Logi AI's use and transfer of information received from Google APIs to any other app will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Data from Google Workspace APIs (such as Gmail, Drive, Calendar and Contacts) is used only to provide the features you use it for, and passed to our sub-processors (such as the AI model provider) only for those features. It is not sold, not used for advertising, and not transferred or used to create, train or improve any machine learning or artificial intelligence model, generalised or non-personalised. People at LogicNodes read it only in support you agreed to when you signed up (by accepting the Terms), which your organization can switch off; in emergency access for security, abuse or legal reasons; or where the law requires ([Section 7](#staff-access)).

### 5.2 Bank Connect

With **Bank Connect**, Logi AI fetches the organization's statements from its own bank and, when payments are used, sends payment files (each payee's name, account number, amount, reference and date) to that bank under the organization's approval settings and limits ([Terms](/en/terms/#bank-connect)). Statements hold counterparties' names, account numbers, amounts and texts, and transactions Logi looks up enter the conversation and so reach the AI provider in use; how long statements and payment records are kept is on our [Data Retention](/en/data-retention/#periods) page. The bank is an independent controller, not our sub-processor; the Customer is the controller for the people in its bank data.

## 6. Content in a Customer's workspace {#customer-data}

Conversations, files, recordings and transcriptions, organization knowledge and memory (including what Logi remembers about you), data that integrations bring in, and e-mails and webhook calls sent to agents (with the sender's details) belong to the Customer. For this content the **Customer is the controller**, and LogicNodes is its **processor** under our [Data Processing Agreement](/en/data-processing-agreement/), acting on the Customer's documented instructions; we do not use it for our own purposes. **Questions and requests about this content go to the Customer**, for example your employer. If you send us a request about this content, we pass it to the Customer and tell you that we have.

The content can hold any personal data, including special categories (Art. 9 GDPR) and CPR numbers; we do not inspect it, and the Customer needs its own legal basis and informs the people concerned ([DPA: special categories](/en/data-processing-agreement/#sensitive-data)). Where it is processed, and the rules for special category data, are in [Where processing happens](/en/subprocessors/#where-processing-happens).

**People who use a Customer's apps** get the Customer's own privacy notice. How long we keep outsiders' sign-in accounts is on our [Data Retention](/en/data-retention/#periods) page; what a visitor's browser keeps is in our [Cookie Notice](/en/cookie-notice/).

## 7. Security and staff access {#staff-access}

Data is encrypted in transit (TLS) and at rest, including our nightly database backups, and row-level security separates organizations. No internet transmission is completely secure. Details: [Security Architecture](/en/security-architecture/).

A limited number of authorised staff, under an NDA and trained in handling customer data, read customer content only in support the user agreed to at sign-up (by accepting the Terms), which the organization can switch off; in emergency access for security, abuse or legal reasons; or where the law requires. In support they use, store or handle customer data only where strictly necessary. Every action is tied to a named staff member, audit-logged and listed in Settings → Support, where the organization can switch off "Logi AI support may come in when it helps you". Emergency access (break-glass) can be opened for 1 to 24 hours with a written reason, also when support access is off, and is notified by e-mail. Staff use Claude Code through Anthropic only for platform work, never with customer data or production logs; where support needs customer data, they use Claude Code through Google Cloud Vertex AI in the EU. The [DPA on staff access](/en/data-processing-agreement/#staff-access) sets out the full terms, which the Customer agrees to by accepting the Terms.

## 8. International transfers {#transfers}

We store personal data in the EU and do not transfer it outside the EEA for storage; each provider's location is on the [sub-processor list](/en/subprocessors/). Some of our providers are US companies or owned by them. Remote access from outside the EEA (for example for support) and US law can mean a transfer, which their agreements cover with the mechanisms below.

Where a provider processes data we control outside the EEA, the transfer relies on the **EU-US Data Privacy Framework** (adequacy decision of 10 July 2023) where the provider is certified, and otherwise on the **Standard Contractual Clauses** (Decision (EU) 2021/914), Module 2. Billing data that Stripe, LLC processes in the USA relies on the Data Privacy Framework, under which Stripe, LLC is certified. Customer content that a Customer's choice under standard processing sends outside the EEA (for example web search queries to Brave Software, Inc. in the USA) goes under the mechanism listed for that choice in [Where processing happens](/en/subprocessors/#where-processing-happens), as set out in the [DPA on transfers](/en/data-processing-agreement/#transfers). Copies of the clauses are available on request.

**Two exceptions.** Push notifications through Apple (APNs) in the USA have no transfer mechanism, as Apple offers none; push carries only the push token and a fixed text, never content. Web search queries go to Brave Software, Inc. in the USA under the SCC in Brave's addendum, which Brave says does not cover the queries; keep sensitive data out of searches.

Under UK law we use the UK International Data Transfer Agreement or the UK Addendum to the EU clauses; under the Swiss FADP, the clauses apply with references to the GDPR read as the FADP and Swiss law.

## 9. Automated decisions {#automated-decisions}

LogicNodes makes no decisions about you by automated means that have legal or similarly significant effects (Art. 22 GDPR).

Automations in Logi AI are set up by the Customer and act only within its set-up and approval settings ([Terms](/en/terms/#ai-outputs)); payments through Bank Connect follow the Customer's approval settings and limits ([Terms §9.3](/en/terms/#bank-connect)).

Where a Customer's automations may significantly affect people, the Customer, as controller, is responsible for Art. 22, including human review, explanations and a way to contest. The approval settings are tools it can use; LogicNodes does not provide these safeguards for it ([DPA](/en/data-processing-agreement/#sensitive-data)).

## 10. Your rights {#your-rights}

Under the GDPR, subject to its conditions and exemptions, you have the right to:

- **Access (Art. 15)** - a copy of your data and how we process it.
- **Rectification (Art. 16)** - correct or complete your data.
- **Erasure (Art. 17)** - except where we must keep data by law (such as billing records under the Bookkeeping Act) or for legal claims.
- **Restriction (Art. 18)** - have us store but not use your data while its accuracy or your objection is checked, or where you need it for a legal claim.
- **Portability (Art. 20)** - receive data you gave us under contract in a structured, machine-readable format, and pass it to another controller.
- **Object (Art. 21)** - to processing based on legitimate interests; we then stop unless we have compelling grounds or need it for legal claims. You can always object to direct marketing; we send none.
- **Not be subject to automated decisions (Art. 22)** - see [Section 9](#automated-decisions).
- **Complain** to a supervisory authority ([Section 11](#complaint)).

**In your settings** you can:

- **"Download everything about me"**: one ZIP file with your profile, your conversations and the other data about you; what it holds and how long the link works are in section 4 of our [Data Retention](/en/data-retention/) page. A Customer can ask us for an export of an organization's data (such as JSON or CSV).
- Change your name, photo, language and time zone; for anything else, contact us.
- **"What Logi remembers about me"**: see and delete Logi's notes about you, or "Forget everything…" in every organization.
- **"Delete your account"** (or ask kontakt@logicnodes.ai); how and when it is erased is in section 5 of our [Data Retention](/en/data-retention/#deletion) page. We keep only the audit and billing records and server logs in [Section 3](#legal-bases). Content in an organization belongs to the Customer: ask the Customer to delete it.

You can opt out of non-essential messages; we may still send those your account's security needs.

**Asking us.** E-mail legal@logicnodes.ai, subject "GDPR Rights Request", saying which right you want to use and enough to identify you. We may verify your identity, and use that information for nothing else. We answer without undue delay and within **30 calendar days** (Art. 12(3)); for complex or numerous requests we may extend this by two months, telling you why within the first 30 days. It is free, but we may charge a reasonable fee for, or refuse, manifestly unfounded or excessive requests.

## 11. Complaints {#complaint}

You can complain to a supervisory authority, in particular where you live or work or where the alleged breach took place. Our lead authority is Datatilsynet (Danish Data Protection Agency), Carl Jacobsens Vej 35, 2500 Valby, Denmark; [datatilsynet.dk](https://www.datatilsynet.dk), dt@datatilsynet.dk. In the UK: the Information Commissioner's Office (ICO), Wycliffe House, Water Lane, Wilmslow, Cheshire SK9 5AF; ico.org.uk. In Switzerland: the Federal Data Protection and Information Commissioner (FDPIC); edoeb.admin.ch.

## 12. Children

Logi AI is for business users. Organizations make sure their users meet any age requirement. We do not knowingly collect data from people under 16, and if we learn that we have, we take steps to delete it.

## 13. Changes to this policy

We tell you about material changes at least **14 days** before they take effect, by e-mail to each workspace's admins and billing contact and with a notice on our website, and update the date at the top. Changes that do not affect your rights, such as typo fixes, may be made without notice. Using Logi AI after a change takes effect means you accept it.

## 14. Contact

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
| 2026-12-03 | Full rewrite; restructured. |
