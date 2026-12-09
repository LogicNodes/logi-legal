---
layout: legal
title: Underdatabehandlere
lang: da
lang_equivalent: /en/subprocessors
last_updated: 2026-12-09
description: "Komplet liste over tredjepartsunderdatabehandlere, som LogicNodes ApS anvender til at levere Logi AI. GDPR-notifikationsside."
---

# Logi AI – godkendte underdatabehandlere

<p class="last-updated">Senest opdateret: {{ page.last_updated | date: "%B %-d, %Y" }}</p>

Dette er den aktuelle liste over de underdatabehandlere, som **LogicNodes ApS** (CVR: DK45318362) anvender til at levere Logi AI, og som bilag IV til [databehandleraftalen](/da/databehandleraftale/#annex-iv) henviser til. Den aftalte liste er bilag IV, som opdateret ved varsel efter [Ændringer](#changes); er denne side og databehandleraftalen ikke enige, går databehandleraftalen forud.

Alle underdatabehandlere er bundet af databehandlingsvilkår med GDPR-garantier; navnet linker til dem, og kopier kan udleveres på anmodning. Reglerne for overførsler står i [databehandleraftalen B.13](/da/databehandleraftale/#transfer-terms).

Kun de tjenester, der står her, er LogicNodes' underdatabehandlere. Tjenester, som Kunden forbinder (integrationer, banker, workspacets egne AI-konti, eksterne AI-assistenter), er det ikke; de behandler data under Kundens egen aftale med dem ([databehandleraftalen B.8](/da/databehandleraftale/#integrations)).

---

## Hvor behandlingen sker {#where-processing-happens}

**Logi AI kører i EU.** Data opbevares i EU, og Claude i EU (via Google Cloud Vertex AI) er standard-AI'en for nye workspaces, hos underdatabehandlerne i den første tabel. Nogle af dem er amerikanskejede eller yder support fra USA; hver række nævner sit overførselsgrundlag. Push-beskeder til telefonappen går gennem Apple og Google i USA, uanset hvordan kontakterne nedenfor står, og indeholder kun et push-token, en fast tekst og tilfældige id'er for elementet og dets organisation, som kun Logi AI kan koble til dem.

**Tjenester uden for EU.** Tjenesterne i den anden tabel kører uden for EU. En workspace-admin bestemmer for hvert workspace, hvilke af dem der må bruges, under Workspace → AI → **Tjenester uden for EU** i platformen eller ved at bede Logi om det. Hver kontakt er slået til, indtil en workspace-admin slår den fra, og gælder for alle organisationer i workspacet:

- **AI uden for EU**: Claude global (Anthropics API), Gemini global (Google Cloud), OpenAI og xAI behandler samtaler uden for EU. Fra: kun AI i EU kan vælges (Claude og Gemini i EU via Google Cloud Vertex AI samt Mistral), et valg uden for EU skifter til sin EU-udgave, og et modelkald uden en EU-rute afvises og flyttes aldrig ud af EU.
- **Transskription og oplæsning**: det, der siges i mikrofonen, og tekst, der læses højt, behandles af ElevenLabs i USA. Fra: ingen diktering, ingen transskription af optagelser og ingen oplæsning.
- **Websøgning**: når en agent søger på internettet, sendes kun dens søgeord til Brave eller Google i USA, intet andet fra samtalerne. Fra: agenter kan ikke søge på nettet.

Mens en kontakt er slået til, er hver brug af dens tjenester Kundens dokumenterede instruks om at bruge disse underdatabehandlere og om at overføre data til dem, hvor de kan blive behandlet i USA efter EU-US Data Privacy Framework eller SCC. Kunden må ikke sende data, som den valgte udbyders vilkår ikke tillader ([databehandleraftalen B.5](/da/databehandleraftale/#processing-modes)). Er alle tre slået fra, bruges ingen af tjenesterne i den anden tabel.

Kontakterne begrænser ikke workspacets egne AI-konti ([databehandleraftalen B.12](/da/databehandleraftale/#sub-processor-terms)) eller eksterne AI-assistenter (f.eks. Claude.ai eller ChatGPT), som Kundens personer forbinder: de kører der, hvor Kunden har sat dem op, og mens AI uden for EU er slået fra, advarer Logi AI, når en sådan forbindes. En samtale følger kontakterne i sit eget workspace, også når den læser indhold fra et andet workspace.

**Særlige kategorier af personoplysninger og oplysninger om strafbare forhold (GDPR art. 9 og 10) hører kun hjemme i workspaces, hvor AI uden for EU og Transskription og oplæsning er slået fra** ([databehandleraftalen B.6](/da/databehandleraftale/#sensitive-data)). Send dem aldrig gennem tjenesterne i den anden tabel eller med e-mail gennem Logi AI (Mailgun yder support fra USA). **ElevenLabs' vilkår tillader ikke sådanne data.** Hold følsomme oplysninger ude af søgeforespørgsler. LogicNodes kontrollerer ikke indholdet, så det er Kundens ansvar at overholde reglerne.

### Bruges altid (EU/EØS, undtagen push-beskeder) {#eu-processing}

| Underdatabehandler (enhed) | Formål | Personoplysninger | Placering | Overførselsgrundlag |
|---|---|---|---|---|
| [**Supabase Inc.**](https://supabase.com/security) | Database, login og fillagring | Alle personoplysninger på platformen | EU (Frankfurt, Tyskland); selskabet har hjemsted uden for EØS | SCC (EU 2021/914) |
| [**Vercel Inc.**](https://vercel.com/legal/dpa) | Hosting af webappen og webanalyse | IP-adresse, forespørgselsdata, sidevisninger | EU (Frankfurt, Tyskland); globalt edge-netværk | EU-US Data Privacy Framework |
| [**Hetzner Online GmbH**](https://www.hetzner.com/AV/DPA_en.pdf) | Servere og sikkerhedskopier | Alle personoplysninger på platformen | Nürnberg, Tyskland; Helsinki, Finland | EU-enhed, ingen overførsel |
| [**Mailgun Technologies, Inc.**](https://sinch.com/legal/terms-and-conditions/other-sinch-terms-conditions/data-protection-agreement/) (del af Sinch AB) | Afsendelse og modtagelse af e-mail | E-mailadresser, navne, beskedindhold og vedhæftede filer; e-mail til kunders egne domæner opbevares i op til 3 dage | EU (Belgien); support fra USA | EU-US Data Privacy Framework |
| [**Google Cloud EMEA Limited**](https://cloud.google.com/privacy) (Vertex AI) | AI-modeller i EU (Claude og Gemini) | Samtaleindhold | EU-multiregion | Ingen overførsel; for Claude modtager Anthropic efter Googles vilkår ikke data; en eventuel videreoverførsel er Googles (Google LLC er DPF-certificeret) |
| [**Mistral AI SAS**](https://mistral.ai/terms/#privacy-policy) | AI-modeller (Mistral) | Samtaleindhold | Frankrig | EU-enhed, ingen overførsel |
| [**Apple Inc.**](https://developer.apple.com/support/terms/) (Apple Push Notification service) | Push-beskeder (iPhone-appen) | Kun push-token, en fast tekst og tilfældige id'er for elementet og dets organisation, som kun Logi AI kan koble til dem; en ikke-leveret besked opbevares højst 24 timer | USA | Intet: ikke DPF-certificeret, og der tilbydes ikke SCC for denne tjeneste |
| [**Google LLC**](https://firebase.google.com/terms/data-processing-terms) (Firebase Cloud Messaging) | Push-beskeder (Android-appen) | Kun push-token, en fast tekst og tilfældige id'er for elementet og dets organisation, som kun Logi AI kan koble til dem | USA | EU-US Data Privacy Framework |

Logi AI's lagrede data og hosting bliver i EU, uanset hvad der vælges, i én produktionsdatabase i Frankfurt. Opbevaring af sikkerhedskopier fremgår af siden om [dataopbevaring](/da/data-retention/#backups).

Medarbejderne bruger kun Claude Code via Anthropic til arbejde på platformen, aldrig med kundedata eller produktionslogge, så Anthropic er ikke underdatabehandler for det. Support, der kræver kundedata, bruger Claude Code via Google Cloud Vertex AI i EU ([databehandleraftalen B.11](/da/databehandleraftale/#staff-access)).

### Bruges kun, mens kontakten er slået til (Tjenester uden for EU) {#global-processing}

Aldrig til art. 9- eller art. 10-oplysninger. Hvor aftalen er med en udbyders enhed i Irland, foretager den enhed videreoverførslen efter det viste grundlag.

| Formål | Personoplysninger | Underdatabehandler (enhed) | Placering | Overførselsgrundlag |
|---|---|---|---|---|
| AI-modeller (Claude global, Anthropics API); kontakt: AI uden for EU | Samtaleindhold | [**Anthropic Ireland, Limited**](https://www.anthropic.com/legal/data-processing-addendum), med Anthropic, PBC (USA) som modtager | USA / globalt | SCC. Ikke DPF-certificeret. |
| AI-modeller (OpenAI); kontakt: AI uden for EU | Samtaleindhold | [**OpenAI Ireland Ltd**](https://openai.com/policies/data-processing-addendum/), med OpenAI OpCo, LLC (USA) som modtager | USA | SCC (EU 2021/914). Ikke DPF-certificeret. |
| AI-modeller (Gemini global, Google Cloud); kontakt: AI uden for EU | Samtaleindhold | [**Google Cloud EMEA Limited**](https://cloud.google.com/privacy) (Vertex AI, globalt endpoint), med Google LLC (USA) som modtager | USA og andre lande, hvor Google har faciliteter | EU-US Data Privacy Framework |
| AI-modeller (xAIs Grok); kontakt: AI uden for EU | Samtaleindhold | [**SpaceX Super Intelligence LLC**](https://x.ai/legal/data-processing-addendum) (xAI; tidligere X.AI LLC) | USA (ingen garanti for region) | SCC (EU 2021/914), modul 3. Ikke DPF-certificeret. |
| Websøgning (Brave); kontakt: Websøgning | Kun søgeord, som kan indeholde personoplysninger; intet andet fra samtaler | [**Brave Software, Inc.**](https://trust.brave.app/resources) | USA | SCC (EU 2021/914), som efter Braves oplysninger ikke omfatter søgeforespørgsler. Ikke DPF-certificeret. |
| Websøgning (Google); kontakt: Websøgning | Kun søgeord, som kan indeholde personoplysninger; intet andet fra samtaler | [**Google Cloud EMEA Limited**](https://developers.google.com/custom-search/terms) (Programmable Search Engine, Custom Search JSON API), med Google LLC (USA) som modtager | USA | EU-US Data Privacy Framework |
| Stemme: transskription, diktering og oplæsning; kontakt: Transskription og oplæsning | Lyd (optagelser og livediktering), transskriptioner, beskedtekst | [**Eleven Labs Inc.**](https://compliance.elevenlabs.io/) | USA | EU-US Data Privacy Framework |

---

## AI-træning

LogicNodes bruger ikke Kundeindhold til at træne AI-modeller. Den enkelte udbyders håndtering af trafik på LogicNodes' konti:

| Udbyder | Træning | Opbevaring |
|---|---|---|
| OpenAI | Bruges ikke til træning | Nul-datalagring |
| Anthropic (API) | Bruges ikke til træning | Slettes inden for 30 dage |
| Google Cloud (Vertex AI, Gemini global) | Bruges ikke til træning | Logning af forespørgsler og svar slået fra; caches i op til 24 timer, i en hvilken som helst region; prompts, som Googles misbrugskontrol markerer, opbevares i op til 90 dage |
| Google Cloud (Vertex AI, Claude i EU) | Bruges ikke til træning | Logning af forespørgsler og svar slået fra; prompt-cache i EU, højst én time |
| Google Cloud (Vertex AI, Gemini i EU) | Bruges ikke til træning | Logning af forespørgsler og svar slået fra; caches i EU i op til 24 timer; prompts, som Googles misbrugskontrol markerer, opbevares i EU i op til 90 dage |
| Brave (websøgning) | Bruges kun til fakturering, fejlfinding og forebyggelse af misbrug | Forespørgsler opbevares i op til 90 dage |
| Google (websøgning) | Google må bruge søgeord efter sin egen privatlivspolitik | Googles vilkår angiver ingen periode |
| xAI | Bruges ikke til træning | Nul-datalagring: slettes inden for en time |
| Mistral AI | Bruges ikke til træning (fravalg sat) | Opbevares i 30 dage til misbrugsovervågning |
| ElevenLabs | Bruges ikke til at forbedre ElevenLabs' tjenester (fravalg sat) | Nul-datalagring ikke valgt |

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
| 2026-12-09 | Den ene EU-indstilling erstattet af tre kontakter i workspacet under Tjenester uden for EU (AI uden for EU, Transskription og oplæsning, Websøgning); Claude i EU er standard for nye workspaces; Gemini i EU tilføjet via Google Cloud Vertex AI; Gemini global flyttet fra Gemini API til Google Cloud Vertex AI; Google (websøgning) tilføjet. |

---

## Kontakt

Spørgsmål om listen: legal@logicnodes.ai. Alle kontakter og svartider står på siden [Support](/da/support/#contact).
