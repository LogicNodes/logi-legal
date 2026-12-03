---
layout: legal
title: Sikkerhedsarkitektur
description: "Logi AI – sikkerhedsarkitektur, databeskyttelse og compliance-forpligtelser fra LogicNodes ApS."
last_updated: 2026-12-02
lang: da
lang_equivalent: /en/security-architecture/
---

# Logi AI - Sikkerhedsarkitektur

<p class="last-updated">Senest opdateret: {{ page.last_updated | date: "%-d. %B %Y" }}</p>
**Målgruppe:** Potentielle kunder, sikkerhedsteams, compliance-ansvarlige

**Distribution:** Dette er en overordnet sikkerhedsoversigt til offentlig evaluering. Den detaljerede sikkerhedsarkitektur (implementeringsdetaljer, API-endpoints, autentificeringsflows, håndtering af hemmeligheder, revisionslog-skemaer og operationelle parametre) er tilgængelig for kvalificerede kunder under NDA via [kontakt@logicnodes.ai](mailto:kontakt@logicnodes.ai).

## Resumé

Denne side beskriver, hvordan Logi AI (webappen på app.logicnodes.ai, telefonappen og de apps, kunderne bygger på platformen) beskytter data. De bindende foranstaltninger står i [databehandleraftalens bilag III](/da/databehandleraftale/#annex-iii); denne side uddyber dem. Vi anvender **ikke** kundedata til træning eller finjustering af AI-modeller.

## Autentificering & adgangskontrol

### Login og adgang

Loginmetoder, totrinslogin, sessioner, besøgende i apps og adgangsmodellen (pladser i workspacet, **Kan bruge** og **Kan redigere**) står i [bilag III, afsnit 5](/da/databehandleraftale/#annex-iii). Desuden:

- Adgangskoder administreres af Supabase Auth (SOC 2 Type II), som hasher og salter dem; LogicNodes gemmer ikke selv adgangskoder, og personer, der logger ind med Google, Microsoft eller Apple, giver den ingen.
- Med biometrisk oplåsning slået til gemmer telefonappen personens e-mail og adgangskode på enheden, så de kun kan læses efter enhedens biometriske kontrol.
- En apps besøgsbeviser kan ugyldiggøres for alle besøgende på én gang.
- Adgangsniveauer læses på ny ved hver ændring, så en person, hvis adgang er sænket, ikke kan skrive med et token, vedkommende stadig har. Tilladelser håndhæves i databasen (row-level security) og i applikationen. Hvilken forbindelse en samtale bruger, fremgår af [Vilkårene](/da/vilkaar/#integrations).

## Datasikkerhed

### Multi-tenant-isolering

Organisationer er logisk isoleret med row-level security i databasen, baseret på hver forespørgsels signerede token; al dataadgang i applikationen kræver en eksplicit organisationskontekst, og isoleringen er dækket af tests. Hvor data krydser organisationer efter Kundens valg, står i [bilag III, afsnit 2](/da/databehandleraftale/#annex-iii).

### Miljøadskillelse

- Produktion og ikke-produktion kører i separate Supabase-projekter med adskilte databaser, nøgler, API-endpoints og secret stores.
- Produktionsdata kopieres ikke til udviklings- eller testmiljøer. Gendannelsesøvelser med sikkerhedskopier af produktionsdata køres regelmæssigt og før hvert uigenkaldeligt trin i en platformsmigrering, kun på backupserveren i Helsinki, i en midlertidig databasecontainer, der slettes, når øvelsen er slut.
- Backend-adgang til produktion er begrænset, MFA-beskyttet og revisionslogget.

### Kryptering {#encryption}

- **Lagrede data:** database og fillager krypteres af hostingudbyderne. Hemmeligheder (adgangskoder, nøgler og tokens til forbindelser) gemmes i Supabase Vault; værdier, som platformen modtager, når en integration aktiveres, f.eks. en Bank Connect-nøgle, krypteres yderligere. Skrivninger af hemmeligheder revisionslogges.
- **Sikkerhedskopier:** den natlige databasedump krypteres, før den forlader serveren.
- **Under transport:** TLS 1.2 eller højere, med HTTPS håndhævet.

### Integrationer, der handler med Kundens egen identitet

LogicNodes opbevarer disse nøgler og adgangskoder alene for at handle på Kundens vegne.

**Bank Connect** henter Kundens kontoudtog (camt.053), kontorapporter i løbet af dagen (camt.052) og, hvor banken tilbyder dem, debet- og kreditadviseringer (camt.054) fra Kundens egen bank og sender betalinger fra Kundens konti dér. Tidsplan, godkendelser, grænser, lagring og afbrydelse står i [Vilkårene](/da/vilkaar/#bank-connect); perioderne på siden om [dataopbevaring](/da/data-retention/#periods).

- **Signeringsnøgle:** ved aktivering genererer platformen en RSA-2048-nøgle til Kundens Bank Connect-aftale, og banken udsteder et certifikat til den. Nøgle og certifikat krypteres yderligere i Supabase Vault som ovenfor. Nøglen dekrypteres kun i hukommelsen ved hver forespørgsel, signerer hver forespørgsel og betalingsfil, og intet værktøj returnerer den. Bankens aktiveringskode bruges én gang og slettes i samme trin; den passerer aldrig gennem en samtale.
- **Fornyelse:** certifikatet fornyer sig selv cirka 60 dage før udløb med en ny nøgle; banken tilbagekalder det gamle certifikat 48 timer senere.
- **Beskedsikkerhed:** hver forespørgsel signeres (WS-Security, RSA-SHA256), og bankens svar krypteres til Kundens certifikat (AES-256, nøglen pakket med RSA-OAEP). Platformen verificerer bankens signaturer mod fastlåste rodcertifikater og afviser alt, der ikke er signeret.

**Websites (browserintegration, i preview):** adgangskoden og totrinskoden til et websitelogin er hemmeligheder i Vault, der kun kan udfyldes og aldrig læses tilbage, og kun på det logins egne websites. MitID, NemLog-in og personlige banklogins gemmes aldrig. Browsertrafik er begrænset til det offentlige internet og logges.

**SQL Query:** en privat database nås kun via en site-to-site IPsec-tunnel ind i Kundens netværk, én pr. organisation og destination, firewall-begrænset til platformens serviceadresser. Dens forhåndsdelte nøgle opbevares i Supabase Vault.

### Medarbejder- og administratoradgang {#staff-access}

Medarbejdere når kun en organisations data gennem supportbesøg. Supportadgang er **slået til som standard**; redaktører og workspace-admins kan slå den fra under **Indstillinger → Support**, hvor hvert besøg vises. Medarbejdere med adgang har underskrevet en NDA og gennemført uddannelse i sikkerhed og GDPR, bruger totrinslogin med en frisk anden faktor til følsomme handlinger, og hver handling i medarbejderværktøjerne er knyttet til dem og revisionslogges. Typerne af besøg, meddelelser, registreringer og reglerne for AI-værktøjer som Claude Code står i [databehandleraftalen B.11](/da/databehandleraftale/#staff-access).

### Logge og overvågning

Hvilke logge der findes, hvad de indeholder, og hvor længe hver opbevares, står på siden om [dataopbevaring](/da/data-retention/#logs) og i [bilag III, afsnit 9](/da/databehandleraftale/#annex-iii). Revisionsregistreringer er skrivebeskyttede, skrives kun af platformens egen service og bevares, når en organisation slettes. En alarm om en fejlet samtale indeholder samtalens id og fejlkode, ikke dens indhold.

## Opbevaring og sletning

Opbevaringsperioder, den natlige oprydning, sletning med frister for gendannelse, eksport og sikkerhedskopier er beskrevet på siden om [dataopbevaring](/da/data-retention/) ([perioder](/da/data-retention/#periods), [sletning](/da/data-retention/#deletion), [sikkerhedskopier](/da/data-retention/#backups)).

## Compliance & certificeringer

### Roller og aftaler

Kunden er dataansvarlig for det indhold, dens organisationer behandler via Logi AI, og LogicNodes er Kundens databehandler efter [databehandleraftalen](/da/databehandleraftale/#roles). LogicNodes er dataansvarlig for kontodata, som det fremgår af [privatlivspolitikken](/da/privatlivspolitik/#controller), der også beskriver de registreredes rettigheder ([dine rettigheder](/da/privatlivspolitik/#your-rights)).

### Datalokalisering

Data gemmes og hostes i EU. Hvor de behandles, som standard og efter de valg, der flytter behandlingen uden for EU, står under [Hvor behandlingen sker](/da/underbehandlere/#where-processing-happens); reglerne for overførsel står i [databehandleraftalen B.13](/da/databehandleraftale/#transfer-terms). Udbyderne med formål, placering og overførselsgrundlag står på [underdatabehandlerlisten](/da/underbehandlere/). Supabase (SOC 2 Type II, ISO 27001) kører på AWS i Frankfurt; den fysiske sikkerhed varetages af hostingudbyderne ([bilag III, afsnit 8](/da/databehandleraftale/#annex-iii)).

### LogicNodes' certificeringer

- **SOC 2 Type II:** planlagt; platformen er designet til at opfylde Trust Service Criteria. LogicNodes er endnu ikke certificeret.
- **Penetrationstest:** første test planlagt til Q1 2027, herefter årligt.
- **ISO 27001:** planlagt.
- **Bug bounty-program:** planlagt ([ansvarlig offentliggørelse](/da/ansvarlig-offentliggorelse/)).
- Sikkerhedsdokumentation er tilgængelig for kvalificerede kunder under NDA, og tilpassede sikkerhedsspørgeskemaer besvares ([svartider](/da/support/#contact)).

## Håndtering af hændelser

### Rapportering af sikkerhedsproblemer

Rapportér sårbarheder som beskrevet i [politikken for ansvarlig offentliggørelse](/da/ansvarlig-offentliggorelse/) til kontakt@logicnodes.ai ([PGP-nøgle](/da/pgp/)). Kontakter og svartider står på siden [Support](/da/support/#contact).

### Håndtering af brud på datasikkerheden {#breach}

Vi underretter Kunden om et brud på persondatasikkerheden uden unødig forsinkelse og senest inden for 48 timer; tidsplanen, og hvad hver rapport indeholder, står i [databehandleraftalen B.15](/da/databehandleraftale/#breach-timetable). Inddæmningen omfatter rotation af adgangstokens og API-nøgler, som hændelsen kræver.

---

Denne side er informativ og kan ændres.
