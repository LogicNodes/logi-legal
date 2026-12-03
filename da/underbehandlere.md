---
layout: legal
title: Underdatabehandlere
lang: da
lang_equivalent: /en/subprocessors
last_updated: 2026-12-02
description: "Komplet liste over tredjepartsunderdatabehandlere, som LogicNodes ApS anvender til at levere Logi AI. GDPR-notifikationsside."
---

# Logi AI – godkendte underdatabehandlere

<p class="last-updated">Senest opdateret: {{ page.last_updated | date: "%B %-d, %Y" }}</p>

Dette er den aktuelle liste over de underdatabehandlere, som **LogicNodes ApS** (CVR: DK45318362) anvender til at levere Logi AI, og som bilag IV til [databehandleraftalen](/da/databehandleraftale/#annex-iv) henviser til. Den aftalte liste er bilag IV, som opdateret ved varsel efter [Ændringer](#changes); er denne side og databehandleraftalen ikke enige, går databehandleraftalen forud.

Alle underdatabehandlere er bundet af databehandlingsvilkår med GDPR-garantier; navnet linker til dem, og kopier kan udleveres på anmodning. Reglerne for overførsler står i [databehandleraftalen B.13](/da/databehandleraftale/#transfer-terms).

Kun de tjenester, der står her, er LogicNodes' underdatabehandlere. Tjenester, som Kunden forbinder (integrationer, banker, workspacets egne AI-konti, eksterne AI-assistenter), behandler data under Kundens egen aftale med dem og er ikke LogicNodes' underdatabehandlere ([databehandleraftalen B.8](/da/databehandleraftale/#integrations)).

---

## Hvor behandlingen sker {#where-processing-happens}

**Som standard (standardbehandling) går samtaleindhold til Claude via Google Cloud Vertex AI i EU**, og Logi AI's data opbevares i EU, hos underdatabehandlerne i den første tabel. Nogle udbydere, der hoster i EU, er amerikanskejede eller yder support fra USA; hver række nævner sit overførselsgrundlag. Push-beskeder til telefonappen går gennem Apple og Google i USA, som under begge indstillinger kun modtager push-tokenet og en fast tekst, aldrig navne, organisationens navn, titler på godkendelser eller indhold.

**Under standardbehandling er valgene i den anden tabel også tilgængelige:** websøgning (Brave, USA) og stemmefunktionerne (ElevenLabs: transskription, livediktering og oplæsning) er slået til som standard, og en workspace-admin kan slå dem fra i workspacets indstillinger; og Kunden kan vælge en AI-udbyder uden for EU (Anthropics eget API, OpenAI, Gemini API, xAI). Brugen af disse valg er Kundens dokumenterede instruks om at bruge disse underdatabehandlere, hver gang nogen i workspacet bruger en af dem, og om at overføre data til dem. Kunden har ansvaret for at holde særlige kategorier af personoplysninger og oplysninger om strafbare forhold ude af dem (se nedenfor) og for ikke at sende dokumenter eller personoplysninger, som den valgte udbyders vilkår ikke tillader, og Kunden accepterer, at data kan blive behandlet i USA efter EU-US Data Privacy Framework eller SCC ([databehandleraftalen B.5](/da/databehandleraftale/#processing-modes)).

**EU-behandling.** En workspace-admin kan slå **EU-behandling** til for workspacet eller for én organisation i platformens indstillinger eller ved at skrive til kontakt@logicnodes.ai fra sin egen adresse (som kan slå den til, men aldrig fra). Den gælder for en organisation, når enten workspacet eller organisationen selv er sat til det, så et workspace med standardbehandling kan holde enkelte organisationer på EU-behandling, men aldrig omvendt. Under EU-behandling:

- bruges kun AI-udbyderne i EU i den første tabel: EU-modellerne er Claude Haiku, Sonnet og Opus via Google Cloud Vertex AI (EU-multiregion) samt Mistral Small og Mistral Medium via Mistral AI (Frankrig)<!-- Azure OpenAI (EU), når i brug: "; og OpenAI's GPT-modeller via Azure OpenAI Service (EU-region)" -->; et modelkald uden EU-rute afvises, det flyttes aldrig uden for EU; en samtale, der læser en anden organisations indhold under EU-behandling, kører på en EU-rute;
- bruges workspacets egne AI-konti ([databehandleraftalen B.12](/da/databehandleraftale/#sub-processor-terms)) kun, hvor kontoen er sat til en EU-region;
- afvises eksterne AI-assistenter, der forbinder sig til Logi AI (f.eks. Claude.ai eller ChatGPT);
- er websøgning og stemmefunktionerne slået fra.

**Særlige kategorier af personoplysninger og oplysninger om strafbare forhold (GDPR art. 9 og 10) hører kun hjemme i organisationer med EU-behandling og aldrig i e-mail gennem Logi AI** ([databehandleraftalen B.6](/da/databehandleraftale/#sensitive-data)): send dem aldrig gennem valgene i den anden tabel. E-mail går gennem Mailgun, som yder support fra USA, så den er ikke omfattet af løftet om EU-behandling for sådanne data. Især **tillader ElevenLabs' vilkår ikke sådanne data**: optag, dikter eller få ikke indhold med sådanne data læst op. Som ved enhver websøgning skal de personer, der bruger websøgning, holde følsomme oplysninger og særlige kategorier af personoplysninger ude af søgeforespørgsler; det er Kundens ansvar. LogicNodes kontrollerer ikke indholdet, så det er Kunden, der skal overholde reglerne.

### Bruges under begge indstillinger (EU/EØS, undtagen push-beskeder) {#eu-processing}

| Underdatabehandler (enhed) | Formål | Personoplysninger | Placering | Overførselsgrundlag |
|---|---|---|---|---|
| [**Supabase Inc.**](https://supabase.com/security) | Database, login og fillagring (optagelser, vedhæftede filer, eksporter) | Alle personoplysninger på platformen | EU (AWS eu-central-1, Frankfurt, Tyskland); selskabet har hjemsted uden for EØS | GDPR DPA, SCC (EU 2021/914) |
| [**Vercel Inc.**](https://vercel.com/legal/dpa) | Hosting og edge-levering af webappen (app.logicnodes.ai) og de apps, kunderne bygger; Vercel Web Analytics og Speed Insights (sidevisninger og sidehastighed) | Tekniske data og sessionsdata: IP-adresse, forespørgselsdata, sidevisninger | EU (funktioner i Frankfurt, Tyskland); globalt edge-netværk | Vercels databehandleraftale (LogicNodes er på Vercels Pro-plan, som den dækker); EU-US Data Privacy Framework (Vercel Inc. er certificeret) |
| [**Hetzner Online GmbH**](https://www.hetzner.com/AV/DPA_en.pdf) | Backend-servere; backupserver og Storage Box (natlige krypterede sikkerhedskopier af databasen); byggeservere | Alle personoplysninger på platformen | Nürnberg, Tyskland (produktion); Helsinki, Finland (backup); Tyskland eller Finland (byggeservere) | GDPR DPA (EU-enhed, ingen overførsel til tredjelande) |
| [**Mailgun Technologies, Inc.**](https://sinch.com/legal/terms-and-conditions/other-sinch-terms-conditions/data-protection-agreement/) (del af Sinch AB) | Al e-mail til og fra platformen: platformsmails (login-mails, meddelelser fra Indbakken, invitationer, fakturering); agenters udgående e-mail; indgående e-mail til agentadresser og kunders egne maildomæner, som sendes videre til platformen (e-mail til kunders egne domæner opbevares desuden hos Mailgun i op til 3 dage); login-koder til apps; leveringshændelser (leveret, fejlet, klage, afmeldt) | E-mailadresser, navne, beskedindhold og vedhæftede filer | EU-region (hostet på Google Cloud i Belgien); support og drift fra USA | Sinchs databehandleraftale (version 8, 29. oktober 2025), som er en del af Mailguns vilkår; EU-US Data Privacy Framework (Mailgun Technologies, Inc. er certificeret) |
| [**Google Cloud EMEA Limited**](https://cloud.google.com/privacy) (Vertex AI) | AI-modeller (Anthropics Claude), leveret og drevet af Google: EU-ruten for Claude. Efter Googles vilkår modtager Anthropic ikke data | Samtaleindhold (prompter og svar) | Google Clouds EU-multiregion | Google Clouds databehandlingsvilkår. Behandles og opbevares i Google Clouds EU-multiregion; en eventuel videreoverførsel (f.eks. til support) er Googles under Googles eget grundlag (Google LLC er DPF-certificeret) |
| [**Mistral AI SAS**](https://mistral.ai/terms/#privacy-policy) | AI-modeller (Mistral) | Samtaleindhold (prompter og svar) | Frankrig (EU) | GDPR DPA (EU-enhed, ingen overførsel til tredjelande) |
| [**Apple Inc.**](https://developer.apple.com/support/terms/) (Apple Push Notification service) | Push-beskeder til iPhone-appen, når en person slår dem til | Push-token og en fast tekst under begge indstillinger. Aldrig navne, organisationens navn, titler på godkendelser eller indhold | USA | Ingen overførselsaftale: Apple Inc. er ikke DPF-certificeret og tilbyder hverken databehandlingsvilkår eller SCC for APNs. En ikke-leveret besked opbevares højst 24 timer. Reguleret af Apple Developer Program License Agreement |
| [**Google LLC**](https://firebase.google.com/terms/data-processing-terms) (Firebase Cloud Messaging) | Push-beskeder til Android-appen, når en person slår dem til | Som for Apple | USA | Firebases databehandlingsvilkår; EU-US Data Privacy Framework (Google LLC er certificeret) |

<!-- Azure OpenAI (EU): move this row back into the table above when it is in use.
| [**Microsoft Ireland Operations Limited**](https://www.microsoft.com/licensing/docs/view/Microsoft-Products-and-Services-Data-Protection-Addendum-DPA) (Azure OpenAI Service, EU-region) | AI-modeller (OpenAIs modeller) via en EU-rute | Samtaleindhold (prompter og svar) | EU-region | Microsofts databeskyttelsesvilkår; ingen ved normal brug (EU-region); ved fjernadgang EU-US Data Privacy Framework (Microsoft Corporation er certificeret) |
-->

Logi AI's egne lagrede data og hosting bliver i EU, uanset hvad der vælges; platformen har én produktionsdatabase, i Frankfurt. Flere af disse udbydere er amerikanskejede virksomheder. Opbevaring af sikkerhedskopier fremgår af siden om [dataopbevaring](/da/data-retention/#backups).

Medarbejderne bruger kun Claude Code via Anthropic til arbejde på platformen, aldrig med kundedata eller produktionslogge, så Anthropic er ikke underdatabehandler for det; hvor support kræver kundedata, bruger medarbejderne Claude Code via Google Cloud Vertex AI i EU, som står ovenfor ([databehandleraftalen B.11](/da/databehandleraftale/#staff-access)).

### Kun tilgængelige under standardbehandling {#global-processing}

Aldrig til art. 9- eller art. 10-oplysninger (se ovenfor). Hvor LogicNodes har aftale med en udbyders enhed i Irland, foretager LogicNodes ikke selv en overførsel; den enhed videreoverfører efter det viste grundlag.

| Valg | Underdatabehandler (enhed) | Hvor | Overførselsgrundlag |
|---|---|---|---|
| Claude via Anthropics eget API (samtaleindhold) | [**Anthropic Ireland, Limited**](https://www.anthropic.com/legal/data-processing-addendum), med Anthropic, PBC (USA) som modtager | USA / globalt | Anthropics kommercielle vilkår og databehandleraftale; videreoverførsel efter SCC i den aftale. Ikke DPF-certificeret. |
| OpenAI (samtaleindhold) | [**OpenAI Ireland Ltd**](https://openai.com/policies/data-processing-addendum/), med OpenAI OpCo, LLC (USA) som modtager | USA | OpenAIs databehandlertillæg, som er en del af OpenAI Services Agreement; videreoverførsel efter SCC (EU 2021/914). Ikke DPF-certificeret. |
| Google Gemini via Gemini API (samtaleindhold) | [**Google Cloud EMEA Limited**](https://cloud.google.com/privacy) (Gemini API), med Google LLC (USA) som modtager | USA og andre lande, hvor Google har faciliteter | Gemini API Additional Terms og Googles databehandlingsvilkår; EU-US Data Privacy Framework (Google LLC er certificeret). |
| xAIs Grok (samtaleindhold) | [**SpaceX Super Intelligence LLC**](https://x.ai/legal/data-processing-addendum) (xAI; tidligere X.AI LLC) | USA (ingen garanti for behandlingsregion) | xAIs databehandlertillæg (gældende fra 22. september 2026), som er en del af xAIs Enterprise-vilkår; SCC (EU 2021/914), modul 3. Ikke DPF-certificeret. Tillægget tillader kun personoplysninger via xAIs API med nul-datalagring, som LogicNodes bruger. |
| Websøgning for Logi og agenter (en agent med værktøjet til websøgning, eller en person, der beder Logi søge på nettet). Personoplysninger: søgeforespørgsler, som AI'en skriver ud fra samtalen, og som kan indeholde personoplysninger; Brave opbevarer en registrering af dem i op til 90 dage (fakturering, fejlfinding og forebyggelse af misbrug) | [**Brave Software, Inc.**](https://trust.brave.app/resources) | USA | Brave Search API's databehandlertillæg (senest opdateret 21. april 2026), som indgår i Search API's brugsvilkår (1. september 2026); SCC (EU 2021/914) i Braves databehandlertillæg for Search API, som efter Braves oplysninger ikke omfatter søgeforespørgsler. Ikke DPF-certificeret. |
| Stemmefunktioner: transskription af optagelser (hentes via et tidsbegrænset signeret link og returneres med talersegmenter), livediktering fra browseren og oplæsning af beskeder (kun beskedteksten sendes). Bruges ikke i almindelige samtaler. ElevenLabs indtaler også platformens egne vejledninger, som ikke indeholder kundedata. Personoplysninger: lydoptagelser og live mikrofonlyd; transskriptioner med talersegmenter; beskedtekst til oplæsning | [**Eleven Labs Inc.**](https://compliance.elevenlabs.io/) | USA | ElevenLabs' databehandlertillæg (8. april 2026); EU-US Data Privacy Framework (Eleven Labs Inc. er certificeret). ElevenLabs' vilkår tillader ikke særlige kategorier af personoplysninger eller oplysninger om strafbare forhold (GDPR art. 9 og 10) ([databehandleraftalen B.6](/da/databehandleraftale/#sensitive-data)). |

---

## AI-træning

LogicNodes bruger ikke Kundeindhold til at træne AI-modeller. Tabellen viser den enkelte udbyders håndtering af trafik på LogicNodes' konti.

| Udbyder | Forebyggelse af træning | Nul-datalagring (ZDR) |
|---|---|---|
| OpenAI | Bruges ikke til træning (OpenAI Services Agreement) | Slået til for LogicNodes: prompter og svar opbevares ikke til misbrugsovervågning |
| Anthropic (API) | Bruges ikke til træning (Anthropics kommercielle vilkår) | Slettes som standard inden for 30 dage; nul-datalagring kun efter aftale |
| Google (Gemini API) | Bruges ikke til at forbedre Googles produkter på den betalte plan, som LogicNodes bruger | Prompter og svar opbevares i op til 55 dage til misbrugsovervågning |
| Google Cloud (Vertex AI, Claude) | Ingen træning på kundedata (Google Clouds vilkår) | Logning af forespørgsler og svar slået fra; prompter holdes i Googles prompt-cache, i EU, i højst én time |
| Brave (websøgning) | Forespørgsler bruges kun til fakturering, fejlfinding og forebyggelse af misbrug (Brave Search API's privatlivserklæring) | Ikke valgt: forespørgsler opbevares i op til 90 dage; nul-datalagring er en mulighed på Enterprise-planen |
| xAI | Bruges ikke til træning (xAIs Enterprise-vilkår) | Slået til for LogicNodes (kræves af xAIs databehandleraftale for personoplysninger): indhold slettes inden for en time |
| Mistral AI | Bruges ikke til træning (fravalg sat i LogicNodes' konto) | Input og output opbevares i 30 løbende dage til misbrugsovervågning, medmindre nul-datalagring er slået til (Mistrals privatlivspolitik) |
| ElevenLabs | Bruges ikke til at forbedre ElevenLabs' tjenester (fravalg sat i LogicNodes' konti) | Ikke valgt: der er ikke valgt nul-datalagring på vores forespørgsler |

<!-- Azure OpenAI (EU): move this row back into the table above when it is in use.
| Microsoft (Azure OpenAI, EU) | Bruges ikke til træning (Microsofts produktvilkår) | Misbrugsovervågning som beskrevet i Microsofts vilkår |
-->

---

## Underdatabehandleres underdatabehandlere

Kendte infrastrukturudbydere hos vores underdatabehandlere:

| Underdatabehandler | Infrastruktur | Formål |
|---|---|---|
| Supabase | AWS (eu-central-1, Frankfurt) | Administreret database og objektlagring |
| Vercel | AWS, Google Cloud | Edge-netværk og CDN-levering |
| Hetzner | Egne datacentre i Nürnberg (Tyskland) og Helsinki (Finland) | Dedikerede servere og lagring af sikkerhedskopier |
| Mailgun | Google Cloud (hosting i EU, Belgien); Mailgun Technologies, Inc. (USA: support og drift); Atlassian, Zendesk, Stripe | Hosting, support og fakturering for e-mailrouting og -levering |

Databehandleraftalen mellem LogicNodes ApS og den enkelte underdatabehandler dækker dennes brug af egne underdatabehandlere, som hver leverandør dokumenterer på de sider, dens navn ovenfor linker til.

---

## Gennemgang og verificering

LogicNodes gennemgår hver underdatabehandlers databehandleraftale og sikkerhed mindst én gang årligt, og når dens vilkår ændres, efter kravene i [databehandleraftalen B.12](/da/databehandleraftale/#sub-processor-terms). **Seneste fulde gennemgang:** december 2026.

---

## Ændringer {#changes}

Mindst **14 dage før** en underdatabehandler tilføjes eller ændres væsentligt, eller det ændres, hvor data behandles, opdaterer LogicNodes ApS denne side med ændringen og ikrafttrædelsesdatoen og sender e-mail til workspace-admins og faktureringskontakten i hvert workspace. Accept, og lukning af workspacet, er beskrevet i [databehandleraftalen B.12](/da/databehandleraftale/#sub-processor-terms). Den fulde versionshistorik findes i denne sides offentlige GitHub-repository.

| Dato | Ændring |
|---|---|
| 2026-12-03 | Fuld omskrivning; omstruktureret. |

---

## Kontakt

Spørgsmål om listen: legal@logicnodes.ai. Alle kontakter og svartider står på siden [Support](/da/support/#contact).

