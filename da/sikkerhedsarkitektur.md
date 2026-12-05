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

**Distribution:** Dette er en overordnet sikkerhedsoversigt. Den detaljerede sikkerhedsarkitektur er tilgængelig for kvalificerede kunder under NDA via [kontakt@logicnodes.ai](mailto:kontakt@logicnodes.ai).

## Resumé

Denne side beskriver, hvordan Logi AI (webappen, telefonappen og de apps, kunderne bygger på platformen) beskytter data. De bindende foranstaltninger står i [databehandleraftalens bilag III](/da/databehandleraftale/#annex-iii). Vi anvender **ikke** kundedata til træning eller finjustering af AI-modeller.

## Autentificering & adgangskontrol

### Login og adgang

Login, totrinslogin, sessioner, besøgende i apps og adgangsmodellen står i [bilag III, afsnit 5](/da/databehandleraftale/#annex-iii). Desuden:

- Adgangskoder hashes og saltes af vores autentificeringsudbyder (SOC 2 Type II); LogicNodes gemmer ikke selv adgangskoder.
- Biometrisk oplåsning i telefonappen er en genvej ved siden af e-mail og adgangskode: når den er slået til, gemmer appen personens e-mail og adgangskode på enheden, så de kun kan læses efter enhedens biometriske kontrol. Fejler kontrollen, eller er personen logget ud, logger vedkommende ind med e-mail og adgangskode.
- En apps besøgsbeviser kan ugyldiggøres for alle besøgende på én gang.
- Adgangsniveauer læses på ny ved hver ændring, så en person, hvis adgang er sænket, ikke kan skrive med et token, vedkommende stadig har. Tilladelser håndhæves i databasen (row-level security) og i applikationen.

## Datasikkerhed

### Multi-tenant-isolering

Organisationer er logisk isoleret med row-level security i databasen, baseret på hver forespørgsels signerede token; al dataadgang kræver en eksplicit organisationskontekst, og isoleringen er dækket af tests. Hvor data krydser organisationer efter Kundens valg, står i [bilag III, afsnit 2](/da/databehandleraftale/#annex-iii).

### Miljøadskillelse

- Produktion og ikke-produktion kører i separate Supabase-projekter med separate databaser, nøgler og secret stores.
- Produktionsdata kopieres ikke til udviklings- eller testmiljøer. Gendannelsesøvelser med sikkerhedskopier af produktionsdata køres regelmæssigt og før hvert uigenkaldeligt migreringstrin, kun på backupserveren i Helsinki, i en midlertidig database, der slettes bagefter.
- Backend-adgang til produktion er begrænset, MFA-beskyttet og revisionslogget.

### Kryptering {#encryption}

- **Lagrede data:** database og fillager krypteres af hostingudbyderne. Hemmeligheder til forbindelser (adgangskoder, nøgler og tokens) opbevares i et krypteret lager til hemmeligheder, og hemmeligheder, der modtages, når en integration aktiveres, f.eks. en Bank Connect-nøgle, krypteres yderligere. Skrivninger af hemmeligheder revisionslogges.
- **Sikkerhedskopier:** databasens sikkerhedskopier krypteres, før de forlader serveren.
- **Under transport:** TLS 1.2 eller højere, med HTTPS håndhævet.

### Integrationer, der handler med Kundens egen identitet

LogicNodes opbevarer disse nøgler og adgangskoder alene for at handle på Kundens vegne.

- **Bank Connect:** signeringsnøglen (RSA-2048) dannes af platformen ved aktivering, banken udsteder et certifikat til den, og nøglen opbevares krypteret, bruges kun i hukommelsen til at signere Kundens forespørgsler og betalinger og returneres aldrig. Bankens aktiveringskode bruges én gang og slettes i samme trin og passerer aldrig gennem en samtale. Hver forespørgsel til banken signeres (WS-Security, RSA-SHA256), bankens svar krypteres til Kundens certifikat (AES-256, nøglen pakket med RSA-OAEP), og bankens signaturer verificeres mod fastlåste rodcertifikater, så alt usigneret afvises. Certifikatet fornyer sig selv cirka 60 dage før udløb med en ny nøgle; banken tilbagekalder det gamle certifikat 48 timer senere. Brug og godkendelser er reguleret af [Vilkårene](/da/vilkaar/#bank-connect).
- **Websites (i preview):** adgangskoder og totrinskoder til websites kan kun udfyldes, aldrig læses tilbage, og kun på det pågældende logins egne websites. MitID, NemLog-in og personlige banklogins gemmes aldrig. Browsertrafik er begrænset til det offentlige internet og logges.
- **Private databaser (SQL Query):** nås kun via en site-to-site IPsec-tunnel ind i Kundens netværk, én pr. organisation og destination, firewall-begrænset til platformens adresser, med nøglen i det krypterede lager til hemmeligheder.

### Medarbejder- og administratoradgang {#staff-access}

Medarbejdere når kun en organisations data gennem supportbesøg. Supportadgang er **slået til som standard**; redaktører og workspace-admins kan slå den fra under **Indstillinger → Support**, hvor hvert besøg vises. Medarbejdere med adgang har underskrevet en NDA, gennemført uddannelse i sikkerhed og GDPR og bruger totrinslogin med en frisk anden faktor til følsomme handlinger, og hver handling i medarbejderværktøjerne er knyttet til dem og revisionslogges. Reglerne står i [databehandleraftalen B.11](/da/databehandleraftale/#staff-access).

### Logge og overvågning

Logge og deres opbevaring står på siden om [dataopbevaring](/da/data-retention/#logs) og i [bilag III, afsnit 9](/da/databehandleraftale/#annex-iii). Revisionsregistreringer er skrivebeskyttede, skrives kun af platformen og bevares, når en organisation slettes. En alarm om en fejlet samtale indeholder samtalens id og fejlkode, ikke dens indhold.

## Opbevaring og sletning

Opbevaring, sletning, eksport og sikkerhedskopier står på siden om [dataopbevaring](/da/data-retention/) ([perioder](/da/data-retention/#periods), [sletning](/da/data-retention/#deletion), [sikkerhedskopier](/da/data-retention/#backups)).

## Compliance & certificeringer

### Roller og aftaler

Kunden er dataansvarlig for det indhold, dens organisationer behandler via Logi AI, og LogicNodes er Kundens databehandler efter [databehandleraftalen](/da/databehandleraftale/#roles). LogicNodes er dataansvarlig for kontodata, som det fremgår af [privatlivspolitikken](/da/privatlivspolitik/#controller), der også beskriver [dine rettigheder](/da/privatlivspolitik/#your-rights).

### Datalokalisering

Data gemmes og hostes i EU. Hvor de behandles, står under [Hvor behandlingen sker](/da/underbehandlere/#where-processing-happens), og reglerne for overførsel i [databehandleraftalen B.13](/da/databehandleraftale/#transfer-terms). Udbyderne står på [underdatabehandlerlisten](/da/underbehandlere/). Databasen kører på AWS i Frankfurt (Supabase, SOC 2 Type II, ISO 27001). Den fysiske sikkerhed varetages af hostingudbyderne ([bilag III, afsnit 8](/da/databehandleraftale/#annex-iii)).

### LogicNodes' certificeringer

- **SOC 2 Type II:** planlagt. LogicNodes er endnu ikke certificeret.
- **Penetrationstest:** første test planlagt til Q1 2027, herefter årligt.
- **ISO 27001:** planlagt.
- **Bug bounty-program:** planlagt ([ansvarlig offentliggørelse](/da/ansvarlig-offentliggorelse/)).
- Sikkerhedsdokumentation er tilgængelig for kvalificerede kunder under NDA, og sikkerhedsspørgeskemaer besvares ([svartider](/da/support/#contact)).

## Håndtering af hændelser

### Rapportering af sikkerhedsproblemer

Rapportér sårbarheder som beskrevet i [politikken for ansvarlig offentliggørelse](/da/ansvarlig-offentliggorelse/) til kontakt@logicnodes.ai ([PGP-nøgle](/da/pgp/)).

### Håndtering af brud på datasikkerheden {#breach}

Vi underretter Kunden om et brud på persondatasikkerheden uden unødig forsinkelse og senest inden for 48 timer; tidsplanen og indholdet står i [databehandleraftalen B.15](/da/databehandleraftale/#breach-timetable). Inddæmningen omfatter rotation af adgangstokens og API-nøgler, som hændelsen kræver.

---

Denne side er informativ og kan ændres.
