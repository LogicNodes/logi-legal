---
layout: legal
title: Underdatabehandlere
lang: da
lang_equivalent: /en/subprocessors
last_updated: 2026-12-07
description: "Komplet liste over tredjepartsunderdatabehandlere, som LogicNodes ApS anvender til at levere Logi AI. GDPR-notifikationsside."
---

# Logi AI – godkendte underdatabehandlere

<p class="last-updated">Senest opdateret: {{ page.last_updated | date: "%B %-d, %Y" }}</p>

Dette er den aktuelle liste over de underdatabehandlere, som **LogicNodes ApS** (CVR: DK45318362) anvender til at levere Logi AI, og som bilag IV til [databehandleraftalen](/da/databehandleraftale/#annex-iv) henviser til. Den aftalte liste er bilag IV, som opdateret ved varsel efter [Ændringer](#changes); er denne side og databehandleraftalen ikke enige, går databehandleraftalen forud.

Alle underdatabehandlere er bundet af databehandlingsvilkår med GDPR-garantier; navnet linker til dem, og kopier kan udleveres på anmodning. Reglerne for overførsler står i [databehandleraftalen B.13](/da/databehandleraftale/#transfer-terms).

Kun de tjenester, der står her, er LogicNodes' underdatabehandlere. Tjenester, som Kunden forbinder (integrationer, banker, workspacets egne AI-konti, eksterne AI-assistenter), er det ikke; de behandler data under Kundens egen aftale med dem ([databehandleraftalen B.8](/da/databehandleraftale/#integrations)).

---

## Hvor behandlingen sker {#where-processing-happens}

**Som standard (standardbehandling) går samtaleindhold til Claude via Anthropics API (anden tabel), og Logi AI's data opbevares i EU**, hos underdatabehandlerne i den første tabel. Nogle af dem er amerikanskejede eller yder support fra USA; hver række nævner sit overførselsgrundlag. Push-beskeder til telefonappen går gennem Apple og Google i USA under begge indstillinger og indeholder kun et push-token, en fast tekst og tilfældige id'er for elementet og dets organisation, som kun Logi AI kan koble til dem.

**Standardbehandling bruger også tjenesterne i den anden tabel:** websøgning (Brave) og stemmefunktionerne (ElevenLabs), som er slået til og kun er slået fra under EU-behandling, Claude via Anthropics API som standard-AI-model og enhver anden AI-udbyder uden for EU, som Kunden vælger (OpenAI, Gemini API, xAI). Brugen af dem er Kundens dokumenterede instruks om at bruge disse underdatabehandlere og om at overføre data til dem, hvor de kan blive behandlet i USA efter EU-US Data Privacy Framework eller SCC. Kunden må ikke sende data, som den valgte udbyders vilkår ikke tillader ([databehandleraftalen B.5](/da/databehandleraftale/#processing-modes)).

**EU-behandling.** En workspace-admin kan slå **EU-behandling** til for workspacet eller for én organisation i platformens indstillinger eller ved at bede Logi om det. Den gælder for en organisation, når enten workspacet eller organisationen selv er sat til det, så et workspace med standardbehandling kan holde enkelte organisationer på EU-behandling, men aldrig omvendt. Under EU-behandling:

- bruges kun AI-udbyderne i EU i den første tabel: Claude via Google Cloud Vertex AI (standard) og Mistral via Mistral AI<!-- Azure OpenAI (EU), når i brug: "; og OpenAI's GPT-modeller via Azure OpenAI Service (EU-region)" -->; et modelkald uden EU-rute afvises, det flyttes aldrig uden for EU, og en samtale, der læser indhold fra en organisation under EU-behandling, kører på en EU-rute;
- bruges workspacets egne AI-konti ([databehandleraftalen B.12](/da/databehandleraftale/#sub-processor-terms)) kun, hvor de er sat til en EU-region;
- afvises eksterne AI-assistenter (f.eks. Claude.ai eller ChatGPT);
- er websøgning og stemmefunktionerne slået fra.

**Særlige kategorier af personoplysninger og oplysninger om strafbare forhold (GDPR art. 9 og 10) hører kun hjemme i organisationer med EU-behandling** ([databehandleraftalen B.6](/da/databehandleraftale/#sensitive-data)). Send dem aldrig gennem tjenesterne i den anden tabel eller med e-mail gennem Logi AI (Mailgun yder support fra USA). **ElevenLabs' vilkår tillader ikke sådanne data.** Hold følsomme oplysninger ude af søgeforespørgsler. LogicNodes kontrollerer ikke indholdet, så det er Kundens ansvar at overholde reglerne.

### Bruges under begge indstillinger (EU/EØS, undtagen push-beskeder) {#eu-processing}

| Underdatabehandler (enhed) | Formål | Personoplysninger | Placering | Overførselsgrundlag |
|---|---|---|---|---|
| [**Supabase Inc.**](https://supabase.com/security) | Database, login og fillagring | Alle personoplysninger på platformen | EU (Frankfurt, Tyskland); selskabet har hjemsted uden for EØS | SCC (EU 2021/914) |
| [**Vercel Inc.**](https://vercel.com/legal/dpa) | Hosting af webappen og webanalyse | IP-adresse, forespørgselsdata, sidevisninger | EU (Frankfurt, Tyskland); globalt edge-netværk | EU-US Data Privacy Framework |
| [**Hetzner Online GmbH**](https://www.hetzner.com/AV/DPA_en.pdf) | Servere og sikkerhedskopier | Alle personoplysninger på platformen | Nürnberg, Tyskland; Helsinki, Finland | EU-enhed, ingen overførsel |
| [**Mailgun Technologies, Inc.**](https://sinch.com/legal/terms-and-conditions/other-sinch-terms-conditions/data-protection-agreement/) (del af Sinch AB) | Afsendelse og modtagelse af e-mail | E-mailadresser, navne, beskedindhold og vedhæftede filer; e-mail til kunders egne domæner opbevares i op til 3 dage | EU (Belgien); support fra USA | EU-US Data Privacy Framework |
| [**Google Cloud EMEA Limited**](https://cloud.google.com/privacy) (Vertex AI) | AI-modeller (Claude) | Samtaleindhold | EU-multiregion | Ingen overførsel; efter Googles vilkår modtager Anthropic ikke data; en eventuel videreoverførsel er Googles (Google LLC er DPF-certificeret) |
| [**Mistral AI SAS**](https://mistral.ai/terms/#privacy-policy) | AI-modeller (Mistral) | Samtaleindhold | Frankrig | EU-enhed, ingen overførsel |
| [**Apple Inc.**](https://developer.apple.com/support/terms/) (Apple Push Notification service) | Push-beskeder (iPhone-appen) | Kun push-token, en fast tekst og tilfældige id'er for elementet og dets organisation, som kun Logi AI kan koble til dem; en ikke-leveret besked opbevares højst 24 timer | USA | Intet: ikke DPF-certificeret, og der tilbydes ikke SCC for denne tjeneste |
| [**Google LLC**](https://firebase.google.com/terms/data-processing-terms) (Firebase Cloud Messaging) | Push-beskeder (Android-appen) | Kun push-token, en fast tekst og tilfældige id'er for elementet og dets organisation, som kun Logi AI kan koble til dem | USA | EU-US Data Privacy Framework |

<!-- Azure OpenAI (EU): move this row back into the table above when it is in use.
| [**Microsoft Ireland Operations Limited**](https://www.microsoft.com/licensing/docs/view/Microsoft-Products-and-Services-Data-Protection-Addendum-DPA) (Azure OpenAI Service, EU-region) | AI-modeller (OpenAIs modeller) via en EU-rute | Samtaleindhold (prompter og svar) | EU-region | Microsofts databeskyttelsesvilkår; ingen ved normal brug (EU-region); ved fjernadgang EU-US Data Privacy Framework (Microsoft Corporation er certificeret) |
-->

Logi AI's lagrede data og hosting bliver i EU, uanset hvad der vælges, i én produktionsdatabase i Frankfurt. Opbevaring af sikkerhedskopier fremgår af siden om [dataopbevaring](/da/data-retention/#backups).

Medarbejderne bruger kun Claude Code via Anthropic til arbejde på platformen, aldrig med kundedata eller produktionslogge, så Anthropic er ikke underdatabehandler for det. Support, der kræver kundedata, bruger Claude Code via Google Cloud Vertex AI i EU ([databehandleraftalen B.11](/da/databehandleraftale/#staff-access)).

### Kun tilgængelige under standardbehandling {#global-processing}

Aldrig til art. 9- eller art. 10-oplysninger. Hvor aftalen er med en udbyders enhed i Irland, foretager den enhed videreoverførslen efter det viste grundlag.

| Formål | Personoplysninger | Underdatabehandler (enhed) | Placering | Overførselsgrundlag |
|---|---|---|---|---|
| AI-modeller (Claude, Anthropics API) | Samtaleindhold | [**Anthropic Ireland, Limited**](https://www.anthropic.com/legal/data-processing-addendum), med Anthropic, PBC (USA) som modtager | USA / globalt | SCC. Ikke DPF-certificeret. |
| AI-modeller (OpenAI) | Samtaleindhold | [**OpenAI Ireland Ltd**](https://openai.com/policies/data-processing-addendum/), med OpenAI OpCo, LLC (USA) som modtager | USA | SCC (EU 2021/914). Ikke DPF-certificeret. |
| AI-modeller (Gemini API) | Samtaleindhold | [**Google Cloud EMEA Limited**](https://cloud.google.com/privacy) (Gemini API), med Google LLC (USA) som modtager | USA og andre lande, hvor Google har faciliteter | EU-US Data Privacy Framework |
| AI-modeller (xAIs Grok) | Samtaleindhold | [**SpaceX Super Intelligence LLC**](https://x.ai/legal/data-processing-addendum) (xAI; tidligere X.AI LLC) | USA (ingen garanti for region) | SCC (EU 2021/914), modul 3. Ikke DPF-certificeret. |
| Websøgning | Søgeforespørgsler, som kan indeholde personoplysninger | [**Brave Software, Inc.**](https://trust.brave.app/resources) | USA | SCC (EU 2021/914), som efter Braves oplysninger ikke omfatter søgeforespørgsler. Ikke DPF-certificeret. |
| Stemme: transskription, diktering og oplæsning | Lyd (optagelser og livediktering), transskriptioner, beskedtekst | [**Eleven Labs Inc.**](https://compliance.elevenlabs.io/) | USA | EU-US Data Privacy Framework |

---

## AI-træning

LogicNodes bruger ikke Kundeindhold til at træne AI-modeller. Den enkelte udbyders håndtering af trafik på LogicNodes' konti:

| Udbyder | Træning | Opbevaring |
|---|---|---|
| OpenAI | Bruges ikke til træning | Nul-datalagring |
| Anthropic (API) | Bruges ikke til træning | Slettes inden for 30 dage |
| Google (Gemini API) | Bruges ikke til at forbedre Googles produkter (betalt plan) | Opbevares i op til 55 dage til misbrugsovervågning |
| Google Cloud (Vertex AI, Claude) | Bruges ikke til træning | Logning af forespørgsler og svar slået fra; prompt-cache i EU, højst én time |
| Brave (websøgning) | Bruges kun til fakturering, fejlfinding og forebyggelse af misbrug | Forespørgsler opbevares i op til 90 dage |
| xAI | Bruges ikke til træning | Nul-datalagring: slettes inden for en time |
| Mistral AI | Bruges ikke til træning (fravalg sat) | Opbevares i 30 dage til misbrugsovervågning |
| ElevenLabs | Bruges ikke til at forbedre ElevenLabs' tjenester (fravalg sat) | Nul-datalagring ikke valgt |

<!-- Azure OpenAI (EU): move this row back into the table above when it is in use.
| Microsoft (Azure OpenAI, EU) | Bruges ikke til træning (Microsofts produktvilkår) | Misbrugsovervågning som beskrevet i Microsofts vilkår |
-->

---

## Underdatabehandleres underdatabehandlere

Kendte infrastrukturudbydere hos vores underdatabehandlere:

| Underdatabehandler | Infrastruktur | Formål |
|---|---|---|
| Supabase | AWS (Frankfurt) | Database og fillagring |
| Vercel | AWS, Google Cloud | Edge-netværk |
| Hetzner | Egne datacentre i Tyskland og Finland | Servere og lagring af sikkerhedskopier |
| Mailgun | Google Cloud (Belgien); Mailgun Technologies, Inc. (USA, support); Atlassian, Zendesk, Stripe | Hosting, support og fakturering |

Den enkelte underdatabehandlers databehandleraftale med LogicNodes ApS dækker dennes egne underdatabehandlere, som hver leverandør oplyser på de sider, dens navn ovenfor linker til.

---

## Gennemgang og verificering

LogicNodes gennemgår hver underdatabehandlers databehandleraftale og sikkerhed mindst én gang årligt, og når dens vilkår ændres, efter kravene i [databehandleraftalen B.12](/da/databehandleraftale/#sub-processor-terms). **Seneste fulde gennemgang:** december 2026.

---

## Ændringer {#changes}

Mindst **14 dage før** en underdatabehandler tilføjes eller ændres væsentligt, eller det ændres, hvor data behandles, opdaterer LogicNodes ApS denne side med ændringen og ikrafttrædelsesdatoen og sender e-mail til workspace-admins og faktureringskontakten i hvert workspace. Accept, og lukning af workspacet, er beskrevet i [databehandleraftalen B.12](/da/databehandleraftale/#sub-processor-terms). Den fulde versionshistorik findes i denne sides offentlige GitHub-repository.

| Dato | Ændring |
|---|---|
| 2026-12-07 | Fuld omskrivning; omstruktureret. |

---

## Kontakt

Spørgsmål om listen: legal@logicnodes.ai. Alle kontakter og svartider står på siden [Support](/da/support/#contact).
