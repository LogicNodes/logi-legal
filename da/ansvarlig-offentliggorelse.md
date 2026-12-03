---
layout: legal
title: Politik for Ansvarlig Offentliggørelse
last_updated: 2026-12-02
lang: da
lang_equivalent: /en/responsible-disclosure/
---

# Logi AI — Politik for ansvarlig offentliggørelse


<p class="last-updated">Senest opdateret: {{ page.last_updated | date: "%-d. %B %Y" }}</p>

---

## 1. Introduktion

LogicNodes ApS, som leverer Logi AI, tager gerne imod rapporter om sikkerhedssårbarheder. Politikken fastlægger, hvad du må teste, hvordan du rapporterer, og hvordan vi reagerer. Ved at indsende en rapport accepterer du den.

---

## 2. Anvendelsesområde

### 2.1 Systemer inden for anvendelsesområdet

Følgende systemer er autoriseret til sikkerhedstest:

| System | Adresse |
|--------|---------|
| Webapplikation | https://app.logicnodes.ai |
| API | https://api.logicnodes.ai |
| Apps bygget på Logi AI | https://&lt;app-id&gt;.logiusercontent.ai (kun apps, du selv har bygget på din egen konto) |
| Telefonapp | Logi AI-appen, logget ind på din egen konto |

En sårbarhed i en tredjeparts-afhængighed er omfattet, hvis den påvirker Logi AI; rapportér den til os og til den pågældende leverandør.

### 2.2 Systemer uden for anvendelsesområdet

Følgende er **ikke autoriseret** til test:

- Tredjepartstjenester (for eksempel Supabase, Vercel, Hetzner, Mailgun, Stripe og AI-udbyderne — rapporter direkte til dem)
- Kunders egne domæner, der er koblet til deres apps eller e-mail
- Bank Connect selv og bankernes systemer (rapportér til din bank eller til Bank Connect). Bank Connect-integrationen i Logi AI er omfattet, men kun på din egen organisation og aftale
- Fysisk sikkerhed (kontorer, datacentre)
- Social engineering (phishing, vishing, pretexting)
- Denial of Service (DoS/DDoS)
- Spam eller massemail-test
- Andre kunders konti eller data

---

## 3. Klassificering af sårbarheder

### 3.1 Sværhedsgrad og mål for afhjælpning

| Sværhedsgrad | Eksempler | Mål for afhjælpning |
|---|---|---|
| Kritisk (P0) | Authentication bypass; adgang til en anden organisations data; remote code execution (RCE); SQL-injektion med dataadgang eller -ændring; eksponering af API-nøgler, signeringssecrets eller vault-secrets | Inden for 24 timer efter bekræftelse |
| Høj (P1) | Cross-site scripting (XSS: reflected, stored eller DOM-based); CSRF på autentificerede handlinger; IDOR, der omgår autorisation; SSRF; XXE | Inden for 7 dage efter bekræftelse |
| Mellem (P2) | Privilege escalation (f.eks. medlem → admin); eksponering af følsomme oplysninger (stack traces, intern konfiguration); svag kryptografi eller korte nøgler; session fixation eller usikker sessionsopbevaring; subdomain takeover med påvist konsekvens | Inden for 30 dage |
| Lav (P3) | Manglende sikkerhedsheadere (HSTS, CSP, X-Frame-Options); clickjacking; åbne omdirigeringer; verbøse fejlmeddelelser, der afslører versioner eller stier; blandet indhold eller usikre cookies | Inden for 90 dage |
| Informativ | Versionsoffentliggørelse | Backlog |

### 3.2 Sårbarheder uden for anvendelsesområdet

Følgende accepteres ikke som gyldige rapporter:

- De aktiviteter, der er udelukket i afsnit 2.2 (DoS, social engineering, fysiske angreb)
- Brute force-angreb
- SPF/DKIM/DMARC-fejlkonfigurationer (medmindre de fører til kontokompromittering)
- Fravær af rate limiting (medmindre det muliggør DoS eller brute force)
- Softwareversion i headers (kun informativt)

---

## 4. Testregler

### 4.1 Du skal

- Teste kun på konti du ejer eller har udtrykkelig tilladelse til at teste
- Bruge test/demo-konti (tilgængelige på anmodning via kontakt@logicnodes.ai)
- Begrænse test til ikke-destruktive metoder
- Overholde rate limits
- Stoppe test øjeblikkeligt hvis du støder på rigtige brugerdata
- Rapportere fund inden for 24 timer efter opdagelse

### 4.2 Du må ikke

- Tilgå, ændre eller slette andre brugeres data
- Udføre DoS/DDoS-angreb eller belastningstest
- Bruge automatiserede scannere uden forudgående godkendelse (spørg på kontakt@logicnodes.ai)
- Udnytte sårbarheder ud over proof-of-concept
- Offentliggøre sårbarheder før 90-dages embargoens udløb
- Kræve betaling eller løsesum for en offentliggørelse

---

## 5. Rapportering af en sårbarhed

### 5.1 Kontakt

Skriv til **kontakt@logicnodes.ai**, gerne krypteret med vores [PGP-nøgle](/da/pgp/); almindelig e-mail er også fint. Svartiderne står i afsnit 6.1 og vores øvrige kontakter på siden [Support](/da/support/#contact).

### 5.2 Rapportformat

**Påkrævet:**

1. Sårbarheds-type (f.eks. XSS, authorization bypass)
2. Berørt system eller endpoint
3. Sværhedsgrads-vurdering (din vurdering: Kritisk / Høj / Mellem / Lav)
4. Trin til reproduktion (nummererede, detaljerede)
5. Proof of concept (screenshots, HTTP-forespørgsler eller eksempelkode)

**Valgfrit:**

6. Konsekvensvurdering
7. Foreslået afhjælpning
8. Dit navn eller handle (hvis du ønsker kredit)
9. Foretrukken offentliggørelsestidslinje

### 5.3 Anonym rapportering

Du kan rapportere fra en anonym postkasse (for eksempel Proton Mail eller Tutanota). Skriver du i rapporten, at du ønsker at forblive anonym, offentliggør vi ikke din identitet.

---

## 6. Responsproces

### 6.1 Tidslinje

| Milepæl | Mål |
|---|---|
| Bekræftelse | Inden for 24 timer |
| Sværhedsgrads-vurdering og validering | Inden for 72 timer |
| Afhjælpning | Efter sværhedsgrad (afsnit 3.1) |
| Offentlig offentliggørelse | Efter afhjælpning, ved gensidig aftale (afsnit 6.2) |

### 6.2 Kommunikation

Under undersøgelse giver vi ugentlige statusopdateringer på Kritiske og Høje fund. Efter afhjælpning underretter vi dig, tilbyder et valgfrit gen-testvindue og koordinerer offentlig offentliggørelse.

**Standard embargo:** 90 dage fra indledende rapport.

- **Tidlig offentliggørelse:** Hvis fix er deployed inden for 30 dage, kan vi aftale tidligere koordineret offentliggørelse.
- **Udvidet embargo:** For komplekse arkitekturændringer kan vi anmode om op til 180 dage (med forskers samtykke).
- **Forsker-initieret offentliggørelse:** Hvis LogicNodes ikke har afhjulpet inden for 90 dage, kan forskeren offentliggøre. Vi anmoder om 7 dages varsel for at advare berørte parter.

---

## 7. Anerkendelse og belønninger

### 7.1 Hall of Fame

Forskere der rapporterer gyldige, in-scope sårbarheder er listet nedenfor (med tilladelse). Vi offentliggør navn eller handle, sværhedsgrad og måned/år — aldrig exploit-detaljer.

Anonyme rapportører listes ikke (afsnit 5.3). En dubleret rapport bekræftes, men giver ikke yderligere kredit.

| Forsker | Handle | Sværhedsgrad | Måned |
|---------|--------|-------------|-------|
| — | — | — | — |

*Der er endnu ikke modtaget rapporter. Bliv den første.*

### 7.2 Bug bounty-program

Der er endnu intet bug bounty-program. Et er planlagt på HackerOne eller Bugcrowd med belønninger på $500–$5.000 afhængigt af sværhedsgrad; det afhænger af indtægtsmilepæle. Indtil da tilbyder vi Hall of Fame, direkte kommunikation med ingeniørteamet og prioriteret håndtering af alvorlige rapporter; ved ekstraordinære fund (0-day, Kritisk) kan du skrive til os for at drøfte anerkendelse.

---

## 8. Safe Harbor

LogicNodes vil ikke indlede retssag mod forskere der:

1. Overholder denne politik, herunder testreglerne (afsnit 4) og embargoen (afsnit 6.2)
2. Gør en god-faith indsats for at undgå skade (ingen datatyveri, DoS, privatlivskrænkelser)

**Hvad safe harbor dækker:**
- Adgang til in-scope systemer til testformål
- Oprettelse af testkonti til sårbarheds-forskning
- Visning af egne data eller offentligt tilgængelige data

Den dækker ikke brud på testreglerne (afsnit 4), overtrædelse af tredjeparters servicevilkår (for eksempel Supabase, Vercel, Stripe) eller udnyttelse af sårbarheder til personlig vinding.

Du er ansvarlig for overholdelse af alle gældende love.

---

## 9. CVE-tildeling

For sårbarheder der opfylder CVE-kriterierne anmoder LogicNodes om en CVE via MITRE eller GitHub Security Advisories. CVE'er krediterer rapportøren (med tilladelse) og ledsages af et offentliggjort advisory.

---

## 10. Ekskluderede parter

Følgende er ikke berettiget til at deltage:

- LogicNodes-medarbejdere, kontraktører eller nærmeste familiemedlemmer
- Personer i lande underlagt EU- eller amerikanske sanktioner
- Mindreårige under 18 år (uden verificeret forældresamtykke)

---

## 11. Politikopdateringer

LogicNodes kan opdatere denne politik. Væsentlige ændringer annonceres på denne side mindst 14 dage, før de træder i kraft, og pr. e-mail til tidligere rapportører. Mindre ændringer træder i kraft ved offentliggørelse og afspejles i datoen "Senest opdateret". Eksisterende rapporter er underlagt den politikversion der var gældende på tidspunktet for indsendelse.

---

LogicNodes ApS · Sletvej 2D, 8310 Tranbjerg, Danmark · CVR: DK45318362
