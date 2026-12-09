---
layout: legal
title: Sub-Processor List
last_updated: 2026-12-09
lang: en
lang_equivalent: /da/underbehandlere
description: "Complete list of third-party sub-processors engaged by LogicNodes ApS to deliver Logi AI. GDPR notification page."
---

# Logi AI – Authorized Sub-Processors

<p class="last-updated">Last Updated: {{ page.last_updated | date: "%B %-d, %Y" }}</p>

This is the live list of the sub-processors that **LogicNodes ApS** (CVR: DK45318362) engages to provide Logi AI, referred to in Annex IV of the [Data Processing Agreement](/en/data-processing-agreement/#annex-iv). The agreed list is Annex IV as updated by notice under [Changes](#changes); if this page and the DPA differ, the DPA prevails.

Each sub-processor is bound by data processing terms with GDPR safeguards; its name links to them, and copies are available on request. The transfer rules are in [DPA B.13](/en/data-processing-agreement/#transfer-terms).

Only the services listed here are LogicNodes' sub-processors. Services the Customer connects (integrations, banks, the workspace's own AI accounts, outside AI assistants) are not; they process data under the Customer's own agreement with them ([DPA B.8](/en/data-processing-agreement/#integrations)).

---

## Where processing happens {#where-processing-happens}

**Logi AI runs in the EU.** Its data is stored in the EU, and Claude in the EU (through Google Cloud Vertex AI) is the default AI for new workspaces, by the sub-processors in the first table. Some of them are US-owned or give support from the USA; each row names its transfer mechanism. Push notifications to the phone app pass through Apple and Google in the USA whatever the switches below say and carry only a push token, a fixed text and random identifiers of the item and its organization that only Logi AI can link.

**Services outside the EU.** The services in the second table run outside the EU. A Workspace Admin decides for each workspace which of them may be used, under Workspace → AI → **Services outside the EU** in the platform or by asking Logi. Each switch is on until a Workspace Admin turns it off, and applies to every organization in the workspace:

- **AI outside the EU**: Claude global (Anthropic's API), Gemini global (Google Cloud), OpenAI and xAI process conversations outside the EU. Off: only AI in the EU can be chosen (Claude and Gemini in the EU through Google Cloud Vertex AI, and Mistral), a choice outside the EU moves to its EU twin, and a model call with no EU route is refused, never moved outside the EU.
- **Transcription and reading aloud**: what people say into the microphone, and text read aloud to them, is processed by ElevenLabs in the USA. Off: no dictation, no transcription of recordings, no reading aloud.
- **Web search**: when an agent searches the internet, only its search words go to Brave or Google in the USA, nothing else from conversations. Off: agents cannot search the web.

While a switch is on, each use of its services is the Customer's documented instruction to use these sub-processors and to transfer the data to them, where it may be processed in the USA under the EU-US Data Privacy Framework or the SCCs. The Customer must not send data that the chosen provider's terms do not allow ([DPA B.5](/en/data-processing-agreement/#processing-modes)). With all three off, none of the services in the second table is used.

The switches do not limit the workspace's own AI accounts ([DPA B.12](/en/data-processing-agreement/#sub-processor-terms)) or outside AI assistants (such as Claude.ai or ChatGPT) that the Customer's people connect: they run where the Customer set them up, and while AI outside the EU is off, Logi AI warns when one is connected. A conversation follows the switches of its own workspace, also when it reads content from another workspace.

**Special category and criminal-offence data (Art. 9 and 10 GDPR) belong only in workspaces with AI outside the EU and Transcription and reading aloud switched off** ([DPA B.6](/en/data-processing-agreement/#sensitive-data)). Never send them through the services in the second table or by e-mail through Logi AI (Mailgun gives support from the USA). **ElevenLabs' terms do not allow such data.** Keep sensitive data out of web search queries. LogicNodes does not inspect content, so keeping these rules is the Customer's responsibility.

### Always used (EU/EEA, except push notifications) {#eu-processing}

| Sub-processor (entity) | Purpose | Personal data | Location | Transfer mechanism |
|---|---|---|---|---|
| [**Supabase Inc.**](https://supabase.com/security) | Database, sign-in and file storage | All personal data in the platform | EU (Frankfurt, Germany); company domiciled outside the EEA | SCC (EU 2021/914) |
| [**Vercel Inc.**](https://vercel.com/legal/dpa) | Web app hosting and web analytics | IP address, request data, page views | EU (Frankfurt, Germany); global edge network | EU-US Data Privacy Framework |
| [**Hetzner Online GmbH**](https://www.hetzner.com/AV/DPA_en.pdf) | Servers and backups | All personal data in the platform | Nuremberg, Germany; Helsinki, Finland | EU entity, no transfer |
| [**Mailgun Technologies, Inc.**](https://sinch.com/legal/terms-and-conditions/other-sinch-terms-conditions/data-protection-agreement/) (part of Sinch AB) | Sending and receiving e-mail | E-mail addresses, names, message content and attachments; mail to customers' own domains kept up to 3 days | EU (Belgium); support from the USA | EU-US Data Privacy Framework |
| [**Google Cloud EMEA Limited**](https://cloud.google.com/privacy) (Vertex AI) | AI models in the EU (Claude and Gemini) | Conversation content | EU multi-region | No transfer; for Claude, under Google's terms, Anthropic does not receive the data; any onward transfer is Google's (Google LLC is DPF-certified) |
| [**Mistral AI SAS**](https://mistral.ai/terms/#privacy-policy) | AI models (Mistral) | Conversation content | France | EU entity, no transfer |
| [**Apple Inc.**](https://developer.apple.com/support/terms/) (Apple Push Notification service) | Push notifications (iPhone app) | Push token, a fixed text and random identifiers of the item and its organization that only Logi AI can link; an undelivered notification is kept at most 24 hours | USA | None: not DPF-certified, and no SCCs offered for this service |
| [**Google LLC**](https://firebase.google.com/terms/data-processing-terms) (Firebase Cloud Messaging) | Push notifications (Android app) | Push token, a fixed text and random identifiers of the item and its organization that only Logi AI can link | USA | EU-US Data Privacy Framework |

Logi AI's stored data and hosting stay in the EU whatever is chosen, in one production database in Frankfurt. Backup retention is on the [Data Retention](/en/data-retention/#backups) page.

Staff use Claude Code through Anthropic only for platform work, never with customer data or production logs, so Anthropic is not a sub-processor for it. Support that needs customer data uses Claude Code through Google Cloud Vertex AI in the EU ([DPA B.11](/en/data-processing-agreement/#staff-access)).

### Used only while its switch is on (Services outside the EU) {#global-processing}

Never for Art. 9 or 10 data. Where the contract is with a provider's entity in Ireland, that entity makes the onward transfer under the mechanism shown.

| Purpose | Personal data | Sub-processor (entity) | Location | Transfer mechanism |
|---|---|---|---|---|
| AI models (Claude global, Anthropic's API); switch: AI outside the EU | Conversation content | [**Anthropic Ireland, Limited**](https://www.anthropic.com/legal/data-processing-addendum), with Anthropic, PBC (USA) as recipient | USA / global | SCC. Not DPF-certified. |
| AI models (OpenAI); switch: AI outside the EU | Conversation content | [**OpenAI Ireland Ltd**](https://openai.com/policies/data-processing-addendum/), with OpenAI OpCo, LLC (USA) as recipient | USA | SCC (EU 2021/914). Not DPF-certified. |
| AI models (Gemini global, Google Cloud); switch: AI outside the EU | Conversation content | [**Google Cloud EMEA Limited**](https://cloud.google.com/privacy) (Vertex AI, global endpoint), with Google LLC (USA) as recipient | USA and other countries where Google has facilities | EU-US Data Privacy Framework |
| AI models (xAI's Grok); switch: AI outside the EU | Conversation content | [**SpaceX Super Intelligence LLC**](https://x.ai/legal/data-processing-addendum) (xAI; formerly X.AI LLC) | USA (no region guarantee) | SCC (EU 2021/914), Module 3. Not DPF-certified. |
| Web search (Brave); switch: Web search | Search words only, which can contain personal data; nothing else from conversations | [**Brave Software, Inc.**](https://trust.brave.app/resources) | USA | SCC (EU 2021/914), which Brave states do not cover search queries. Not DPF-certified. |
| Web search (Google); switch: Web search | Search words only, which can contain personal data; nothing else from conversations | [**Google Cloud EMEA Limited**](https://developers.google.com/custom-search/terms) (Programmable Search Engine, Custom Search JSON API), with Google LLC (USA) as recipient | USA | EU-US Data Privacy Framework |
| Voice: transcription, dictation and read-aloud; switch: Transcription and reading aloud | Audio (recordings and live dictation), transcripts, message text | [**Eleven Labs Inc.**](https://compliance.elevenlabs.io/) | USA | EU-US Data Privacy Framework |

---

## AI Training

LogicNodes does not use Customer Content to train AI models. Each provider's handling of traffic on LogicNodes' accounts:

| Provider | Training | Retention |
|---|---|---|
| OpenAI | Not used for training | Zero data retention |
| Anthropic (API) | Not used for training | Deleted within 30 days |
| Google Cloud (Vertex AI, Gemini global) | Not used for training | Request-response logging off; cached for up to 24 hours, in any region; prompts that Google's abuse checks flag kept up to 90 days |
| Google Cloud (Vertex AI, Claude in the EU) | Not used for training | Request-response logging off; prompt cache in the EU, at most one hour |
| Google Cloud (Vertex AI, Gemini in the EU) | Not used for training | Request-response logging off; cached in the EU for up to 24 hours; prompts that Google's abuse checks flag kept in the EU up to 90 days |
| Brave (web search) | Used only for billing, troubleshooting and abuse prevention | Queries kept up to 90 days |
| Google (web search) | Google may use search words under its own privacy policy | Google's terms do not state a period |
| xAI | Not used for training | Zero data retention: deleted within an hour |
| Mistral AI | Not used for training (opt-out set) | Kept for 30 days for abuse monitoring |
| ElevenLabs | Not used to improve ElevenLabs' services (opt-out set) | Zero data retention not set |

---

## Sub-Processors of Sub-Processors

Known infrastructure providers of our sub-processors:

| Sub-Processor | Infrastructure | Purpose |
|---|---|---|
| Supabase | AWS (Frankfurt) | Database and file storage |
| Vercel | AWS, Google Cloud | Edge network |
| Hetzner | Own data centres in Germany and Finland | Servers and backup storage |
| Mailgun | Google Cloud (Belgium); Mailgun Technologies, Inc. (USA, support); Atlassian, Zendesk, Stripe | Hosting, support and billing |

Each sub-processor's DPA with LogicNodes ApS covers its own sub-processors, which each vendor lists on the pages linked from its name above.

---

## Review & Verification

LogicNodes reviews each sub-processor's DPA and security at least annually and whenever its terms change, against the requirements in [DPA B.12](/en/data-processing-agreement/#sub-processor-terms). **Last full review:** December 2026.

---

## Changes {#changes}

At least **14 days before** adding a sub-processor, materially changing one or changing where data is processed, LogicNodes ApS updates this page with the change and its effective date and e-mails the workspace admins and billing contact of every workspace. Acceptance, and closing the workspace, are set out in [DPA B.12](/en/data-processing-agreement/#sub-processor-terms). The full version history is in the public GitHub repository of this site.

| Date | Change |
|---|---|
| 2026-12-07 | Full rewrite; restructured. |
| 2026-12-09 | The single EU setting replaced by three workspace switches under Services outside the EU (AI outside the EU, Transcription and reading aloud, Web search); Claude in the EU the default for new workspaces; Gemini in the EU added on Google Cloud Vertex AI; Gemini global moved from the Gemini API to Google Cloud Vertex AI; Google (web search) added. |

---

## Contact

Questions about this list: legal@logicnodes.ai. All contacts and response times are on the [Support](/en/support/#contact) page.
