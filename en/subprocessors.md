---
layout: legal
title: Sub-Processor List
last_updated: 2026-12-02
lang: en
lang_equivalent: /da/underbehandlere
description: "Complete list of third-party sub-processors engaged by LogicNodes ApS to deliver Logi AI. GDPR notification page."
---

# Logi AI – Authorized Sub-Processors

<p class="last-updated">Last Updated: {{ page.last_updated | date: "%B %-d, %Y" }}</p>

This is the live list of the sub-processors that **LogicNodes ApS** (CVR: DK45318362) engages to provide Logi AI, referred to in Annex IV of the [Data Processing Agreement](/en/data-processing-agreement/#annex-iv). The agreed list is Annex IV as updated by notice under [Changes](#changes); if this page and the DPA differ, the DPA prevails.

Each sub-processor is bound by data processing terms with GDPR safeguards; its name links to them, and copies are available on request. The transfer rules are in [DPA B.13](/en/data-processing-agreement/#transfer-terms).

Only the services listed here are LogicNodes' sub-processors. Services the Customer connects (integrations, banks, the workspace's own AI accounts, outside AI assistants) process data under the Customer's own agreement with them and are not LogicNodes' sub-processors ([DPA B.8](/en/data-processing-agreement/#integrations)).

---

## Where processing happens {#where-processing-happens}

**By default (standard processing), conversation content goes to Claude through Google Cloud Vertex AI in the EU**, and Logi AI's data is stored in the EU, by the sub-processors in the first table. Some EU-hosted providers are US-owned or give support from the USA; each row names its transfer mechanism. Push notifications to the phone app pass through Apple and Google in the USA, which receive only the push token and a fixed text under either setting, never names, the organization's name, approval titles or content.

**Under standard processing, the choices in the second table are also available:** web search (Brave, USA) and the voice features (ElevenLabs: transcription, live dictation and read-aloud) are on by default, and a Workspace Admin can turn them off in the workspace settings; and the Customer can choose an AI provider outside the EU (Anthropic's own API, OpenAI, Gemini API, xAI). Using these choices is the Customer's documented instruction to use these sub-processors whenever someone in the workspace uses one, and to transfer the data to them. The Customer is responsible for keeping special category and criminal-offence data out of them (below), for not sending documents or personal data that the chosen provider's terms do not allow, and it accepts that the data may be processed in the USA under the EU-US Data Privacy Framework or the SCCs ([DPA B.5](/en/data-processing-agreement/#processing-modes)).

**EU processing.** A Workspace Admin can switch on **EU processing** for the workspace or for one organization, in the platform's settings, or by writing to kontakt@logicnodes.ai from their own address (which can turn it on, but never off). It applies to an organization when either its workspace or the organization itself is set to it, so a workspace on standard processing can keep single organizations on EU processing, but never the other way round. Under EU processing:

- only the EU AI providers in the first table are used: the EU models are Claude Haiku, Sonnet and Opus through Google Cloud Vertex AI (EU multi-region), and Mistral Small and Mistral Medium through Mistral AI (France)<!-- Azure OpenAI (EU), when in use: "; and OpenAI's GPT models through Azure OpenAI Service (EU region)" -->; a model call with no EU route is refused, never moved outside the EU; a conversation that reads another organization's content kept under EU processing runs on an EU route;
- the workspace's own AI accounts ([DPA B.12](/en/data-processing-agreement/#sub-processor-terms)) are used only where the account is set to an EU region;
- outside AI assistants that connect into Logi AI (such as Claude.ai or ChatGPT) are refused;
- web search and the voice features are off.

**Special category and criminal-offence data (Art. 9 and 10 GDPR) belong only in organizations under EU processing, and never in e-mail through Logi AI** ([DPA B.6](/en/data-processing-agreement/#sensitive-data)): never send them through the choices in the second table. E-mail runs through Mailgun, which gives support from the USA, so it is not covered by the EU processing promise for such data. In particular, **ElevenLabs' terms do not allow such data**: do not record, dictate or have read aloud content containing it. As with any web search, the people using web search must keep sensitive and special category data out of search queries; this is the Customer's responsibility. LogicNodes does not inspect content, so these rules are the Customer's to keep.

### Used under either setting (EU/EEA, except push notifications) {#eu-processing}

| Sub-processor (entity) | Purpose | Personal data | Location | Transfer mechanism |
|---|---|---|---|---|
| [**Supabase Inc.**](https://supabase.com/security) | Database, sign-in, file storage (recordings, attachments, exports) | All personal data in the platform | EU (AWS eu-central-1, Frankfurt, Germany); company domiciled outside the EEA | GDPR DPA, SCC (EU 2021/914) |
| [**Vercel Inc.**](https://vercel.com/legal/dpa) | Hosting and edge delivery of the web app (app.logicnodes.ai) and the apps customers build; Vercel Web Analytics and Speed Insights (page views and page speed) | Technical and session data: IP address, request data, page views | EU (functions in Frankfurt, Germany); global edge network | Vercel DPA (LogicNodes is on Vercel's Pro plan, which it covers); EU-US Data Privacy Framework (Vercel Inc. is certified) |
| [**Hetzner Online GmbH**](https://www.hetzner.com/AV/DPA_en.pdf) | Backend servers; backup host and Storage Box (nightly encrypted database backups); build servers | All personal data in the platform | Nuremberg, Germany (production); Helsinki, Finland (backups); Germany or Finland (build servers) | GDPR DPA (EU entity, no transfer to third countries) |
| [**Mailgun Technologies, Inc.**](https://sinch.com/legal/terms-and-conditions/other-sinch-terms-conditions/data-protection-agreement/) (part of Sinch AB) | All e-mail to and from the platform: platform mail (sign-in e-mails, Inbox notices, invitations, billing); agents' outgoing e-mail; incoming e-mail to agent addresses and customers' own mail domains, passed on to the platform (mail to customers' own domains is also kept at Mailgun for up to 3 days); app sign-in codes; delivery events (delivered, failed, complaint, unsubscribe) | E-mail addresses, names, message content and attachments | EU region (hosted on Google Cloud in Belgium); support and operations from the USA | Sinch Data Processing Agreement (version 8, 29 October 2025), part of the Mailgun Terms; EU-US Data Privacy Framework (Mailgun Technologies, Inc. is certified) |
| [**Google Cloud EMEA Limited**](https://cloud.google.com/privacy) (Vertex AI) | AI models (Anthropic's Claude), provided and run by Google: the EU route for Claude. Under Google's terms, Anthropic does not receive the data | Conversation content (prompts and responses) | Google Cloud's EU multi-region | Google Cloud's data processing terms. Processed and stored in Google Cloud's EU multi-region; any onward transfer (for example for support) is Google's under its own mechanism (Google LLC is DPF-certified) |
| [**Mistral AI SAS**](https://mistral.ai/terms/#privacy-policy) | AI models (Mistral) | Conversation content (prompts and responses) | France (EU) | GDPR DPA (EU entity, no transfer to third countries) |
| [**Apple Inc.**](https://developer.apple.com/support/terms/) (Apple Push Notification service) | Push notifications to the iPhone app, when a person switches them on | Push token and a fixed text, under either setting. Never names, the organization's name, approval titles or content | USA | No transfer agreement: Apple Inc. is not DPF-certified and offers no data processing terms or SCCs for APNs. An undelivered notification is kept for at most 24 hours. Governed by the Apple Developer Program License Agreement |
| [**Google LLC**](https://firebase.google.com/terms/data-processing-terms) (Firebase Cloud Messaging) | Push notifications to the Android app, when a person switches them on | As for Apple | USA | Firebase data processing terms; EU-US Data Privacy Framework (Google LLC is certified) |

<!-- Azure OpenAI (EU): move this row back into the table above when it is in use.
| [**Microsoft Ireland Operations Limited**](https://www.microsoft.com/licensing/docs/view/Microsoft-Products-and-Services-Data-Protection-Addendum-DPA) (Azure OpenAI Service, EU region) | AI models (OpenAI's models) on an EU route | Conversation content (prompts and responses) | EU region | Microsoft's data protection terms; none in normal use (EU region); for remote access, EU-US Data Privacy Framework (Microsoft Corporation is certified) |
-->

Logi AI's own stored data and hosting stay in the EU whatever is chosen; the platform has one production database, in Frankfurt. Several of these providers are US-owned companies. Backup retention is on the [Data Retention](/en/data-retention/#backups) page.

Staff use Claude Code through Anthropic only for platform work, never with customer data or production logs, so Anthropic is not a sub-processor for it; where support needs customer data, staff use Claude Code through Google Cloud Vertex AI in the EU, listed above ([DPA B.11](/en/data-processing-agreement/#staff-access)).

### Available only under standard processing {#global-processing}

Never for Art. 9 or 10 data (see above). Where LogicNodes contracts with a provider's entity in Ireland, LogicNodes makes no transfer itself; that entity transfers onward under the mechanism shown.

| Choice | Sub-processor (entity) | Where | Transfer mechanism |
|---|---|---|---|
| Claude through Anthropic's own API (conversation content) | [**Anthropic Ireland, Limited**](https://www.anthropic.com/legal/data-processing-addendum), with Anthropic, PBC (USA) as recipient | USA / global | Anthropic Commercial Terms and Data Processing Addendum; onward transfer under SCC in that addendum. Not DPF-certified. |
| OpenAI (conversation content) | [**OpenAI Ireland Ltd**](https://openai.com/policies/data-processing-addendum/), with OpenAI OpCo, LLC (USA) as recipient | USA | OpenAI Data Processing Addendum, part of the OpenAI Services Agreement; onward transfer under SCC (EU 2021/914). Not DPF-certified. |
| Google Gemini through the Gemini API (conversation content) | [**Google Cloud EMEA Limited**](https://cloud.google.com/privacy) (Gemini API), with Google LLC (USA) as recipient | USA and other countries where Google has facilities | Gemini API Additional Terms and Google's data processing terms; EU-US Data Privacy Framework (Google LLC is certified). |
| xAI's Grok (conversation content) | [**SpaceX Super Intelligence LLC**](https://x.ai/legal/data-processing-addendum) (xAI; formerly X.AI LLC) | USA (no processing-region guarantee) | xAI Data Processing Addendum (effective 22 September 2026), part of xAI's Enterprise Terms; SCC (EU 2021/914), Module 3. Not DPF-certified. The addendum allows personal data only through xAI's zero-data-retention API, which LogicNodes uses. |
| Web search for Logi and agents (an agent with the web search tool, or a person asking Logi to search the web). Personal data: search queries, which the AI writes from the conversation and which can contain personal data; Brave keeps a record of them for up to 90 days (billing, troubleshooting and abuse prevention) | [**Brave Software, Inc.**](https://trust.brave.app/resources) | USA | Brave Search API Data Processing Addendum (last updated 21 April 2026), incorporated by the Search API Terms of Use (1 September 2026); SCC (EU 2021/914) in Brave's Search API data processing addendum, which Brave states does not cover search queries. Not DPF-certified. |
| Voice features: transcription of recordings (fetched through a time-limited signed link, returned with speaker segments), live dictation from the browser, and read-aloud of messages (only the message text is sent). Not used in ordinary conversations. ElevenLabs also narrates the platform's own guides, which hold no customer data. Personal data: audio recordings and live microphone audio; transcripts with speaker segments; message text for read-aloud | [**Eleven Labs Inc.**](https://compliance.elevenlabs.io/) | USA | ElevenLabs Data Processing Addendum (8 April 2026); EU-US Data Privacy Framework (Eleven Labs Inc. is certified). ElevenLabs' terms do not allow special category or criminal-offence data (Art. 9 and 10 GDPR) ([DPA B.6](/en/data-processing-agreement/#sensitive-data)). |

---

## AI Training

LogicNodes does not use Customer Content to train AI models. The table shows each provider's handling of traffic on LogicNodes' accounts.

| Provider | Training prevention | Zero data retention |
|---|---|---|
| OpenAI | Not used for training (OpenAI Services Agreement) | Enabled for LogicNodes: prompts and responses are not kept for abuse monitoring |
| Anthropic (API) | Not used for training (Anthropic Commercial Terms) | Deleted within 30 days by default; zero data retention only by agreement |
| Google (Gemini API) | Not used to improve Google's products on the paid tier, which LogicNodes uses | Prompts and responses kept up to 55 days for abuse monitoring |
| Google Cloud (Vertex AI, Claude) | No training on customer data (Google Cloud terms) | Request-response logging off; prompts held in Google's prompt cache, in the EU, for at most one hour |
| Brave (web search) | Queries used only for billing, troubleshooting and abuse prevention (Brave Search API privacy notice) | Not set: queries are kept up to 90 days; zero data retention is an Enterprise-plan option |
| xAI | Not used for training (xAI Enterprise Terms) | Enabled for LogicNodes (required by xAI's DPA for personal data): content deleted within an hour |
| Mistral AI | Not used for training (opt-out set in LogicNodes' account) | Inputs and outputs kept for 30 rolling days for abuse monitoring, unless zero data retention is activated (Mistral's privacy policy) |
| ElevenLabs | Not used to improve ElevenLabs' services (opt-out set in LogicNodes' accounts) | Not set: no zero-retention option is set on our requests |

<!-- Azure OpenAI (EU): move this row back into the table above when it is in use.
| Microsoft (Azure OpenAI, EU) | Not used for training (Microsoft's product terms) | Abuse monitoring as set out in Microsoft's terms |
-->

---

## Sub-Processors of Sub-Processors

Known infrastructure providers of our sub-processors:

| Sub-Processor | Infrastructure | Purpose |
|---|---|---|
| Supabase | AWS (eu-central-1, Frankfurt) | Managed database and object storage |
| Vercel | AWS, Google Cloud | Edge network and CDN delivery |
| Hetzner | Own data centres in Nuremberg (Germany) and Helsinki (Finland) | Dedicated servers and backup storage |
| Mailgun | Google Cloud (EU hosting, Belgium); Mailgun Technologies, Inc. (USA: support and operations); Atlassian, Zendesk, Stripe | Hosting, support and billing for e-mail routing and delivery |

The DPA between LogicNodes ApS and each sub-processor covers that sub-processor's use of its own sub-processors, which each vendor documents on the pages linked from its name above.

---

## Review & Verification

LogicNodes reviews each sub-processor's DPA and security at least annually and whenever its terms change, against the requirements in [DPA B.12](/en/data-processing-agreement/#sub-processor-terms). **Last full review:** December 2026.

---

## Changes {#changes}

At least **14 days before** adding a sub-processor, materially changing one or changing where data is processed, LogicNodes ApS updates this page with the change and its effective date and e-mails the workspace admins and billing contact of every workspace. Acceptance, and closing the workspace, are set out in [DPA B.12](/en/data-processing-agreement/#sub-processor-terms). The full version history is in the public GitHub repository of this site.

| Date | Change |
|---|---|
| 2026-12-03 | Full rewrite; restructured. |

---

## Contact

Questions about this list: legal@logicnodes.ai. All contacts and response times are on the [Support](/en/support/#contact) page.

