---
layout: legal
title: Dataopbevaring og sletning
lang: da
lang_equivalent: /en/data-retention
last_updated: 2026-12-02
---

# Dataopbevaring og sletning

<p class="last-updated">Senest opdateret: {{ page.last_updated | date: "%-d. %B %Y" }}</p>

## 1. Oversigt

Denne side beskriver, hvor længe Logi AI opbevarer data, hvordan de eksporteres og slettes, og hvad sikkerhedskopierne indeholder. Vi opbevarer kun data, så længe tjenesten har brug for dem. LogicNodes' forpligtelser som databehandler, herunder sletning og tilbagelevering af data ved tjenestens ophør, står i [databehandleraftalen](/da/databehandleraftale/#deletion); hvor data behandles, står på siden [Underdatabehandlere](/da/underbehandlere/#where-processing-happens).

---

## 2. Opbevaringsperioder {#periods}

### 2.1 Samtaler

| Data | Hvor længe de opbevares |
|---|---|
| Samtaler (beskeder, filer, værktøjsresultater, kørselshistorik) | Organisationens opbevaringsperiode: **1 til 365 dage, som standard 90**, fra samtalen sluttede (afsnit 3). |
| Beholdte samtaler (**Behold**) | Indtil Behold fjernes, eller samtalen slettes; **intet maksimum**. |
| Transskriptioner og optagelser | Organisationens opbevaringsperiode, fra transskriptionen blev færdig, **også når samtalen er beholdt**. |
| Slettede samtaler | Kan gendannes i **7 dage** og fjernes derefter. |
| E-mails og webhook-kald, der starter en samtale (indhold, headere, afsender) | **30 dage** efter at leveringen er afsluttet eller sidst set; ventende leveringer, indtil de er afsluttet. Optællinger af afviste leveringer: 30 dage. |
| Browserautomatisering (websites, i preview) | Trinnenes input, fejl og maskerede skærmbilleder: organisationens opbevaringsperiode. Trinnenes status og resultat: **400 dage**. Lukkede browsersessioner: **90 dage**. Skærmbillede af vilkår, Logi har accepteret på et website: så længe login til det website findes. |
| App-jobs og scriptkørsler | **30 dage**. |
| Baggrundsjobs | Platformens egne jobs **7 dage**; fejlede eller annullerede jobs **90 dage**; jobs, der vises for en person, **13 måneder**. |

### 2.2 Det, du bygger og gemmer

| Data | Hvor længe de opbevares |
|---|---|
| Agenter, apps (med deres data og filer) og pakker | Indtil de slettes, derefter **30 dage** i arkivet (kan gendannes). |
| Ikke-publicerede gemte versioner af en agent eller app | **90 dage**, bortset fra de 50 nyeste. |
| Logis hukommelse, agenters hukommelse og organisationens viden | Indtil de slettes. Slettede organisationsdokumenter: **30 dage** i papirkurven. Du kan læse, ændre og slette det, Logi husker om dig, under **Det, Logi husker om mig**. |
| Tidligere delt hukommelse (kopieret 29. oktober 2026, da Logis hukommelse blev personlig) | Slettes 90 dage efter kopieringen; slettede kopier opbevares 30 dage mere. |
| Integrationer og forbindelser | Indtil de fjernes, derefter **30 dage** (kan fortrydes) og så slettet med deres forbindelser. Hemmeligheder for en afbrudt forbindelse: **30 dage**. |
| Egne AI-konti (forbundet af en workspace-admin) | Indtil de afbrydes, derefter **30 dage**. |
| Links til opsætning af en forbindelse, sendt til en anden (med modtagerens e-mailadresse) | **30 dage** efter at linket er tilbagekaldt, brugt eller udløbet. |

### 2.3 Bank Connect

| Data | Hvor længe de opbevares |
|---|---|
| Kontoudtog, kontorapporter og notifikationer fra banken samt bankens rå (krypterede) svar | **Indtil organisationen slettes**, også efter at Bank Connect er afbrudt. Sletning efter anmodning: kontakt@logicnodes.ai. |
| Banktransaktioner, der slås op i en samtale | Organisationens opbevaringsperiode for samtaler. |
| Organisationens banknøgle og certifikat | **30 dage** efter at Bank Connect er afbrudt. |

Afbrydelsen tilbagekalder ikke certifikatet i banken: bed din bank om at spærre aftalen.

**Betalinger.** Betalingsregistreringer (betalingsfiler sendt til banken, betalingsloggen, godkendelser og bankens svar) opbevares, **så længe organisationen findes**, også efter at Bank Connect er afbrudt, og udleveres eller slettes, når tjenesten ophører ([databehandleraftalen B.17](/da/databehandleraftale/#deletion)). Revisionsloggen gemmer en registrering af hver betalingsinstruks ([afsnit 6.1](#audit-log)). Det er Kundens pligt at opbevare Kundens regnskabsmateriale (bogføringslovens § 12).

### 2.4 Personer, konti og support

| Data | Hvor længe de opbevares |
|---|---|
| Din konto og profil (e-mail, navn, billede, præferencer) | Indtil din konto slettes (afsnit 5). |
| Et workspace, som LogicNodes med rimelighed anser for forladt | Lukkes efter en e-mail til dets workspace-admins; slettes 30 dage senere ([vilkårene §11.1](/da/vilkaar/)). |
| Invitationer | **7 dage** efter accept eller udløb. |
| Punkter i Indbakken | **90 dage** efter at de er løst. |
| Telefoner logget ind i appen | **270 dage** uden at være set. |
| Personer uden for organisationen, der logger ind i en app med en e-mailkode | Slettes ved en ugentlig oprydning efter **30 dage** uden login (altså inden for 37 dage), medmindre en app eller en åben invitation stadig nævner dem. |
| Din dataeksport (ZIP-fil) | **7 dage**; downloadlinket virker i 24 timer. |
| Supportanmodninger | **3 år** efter lukning. Sletter den, der oprettede anmodningen, sin konto, lukkes anmodningen, og personens e-mailadresse fjernes fra den. |
| Sager om pakker (sendt til pakkens skaber) | **24 måneder** efter lukning. |
| Forbindelser til ekstern AI (ikke generelt tilgængeligt) | Ubrugte tilladelser tilbagekaldes efter 90 dage og slettes 90 dage senere. Registreringer af kald og læsninger: 30 dage; læsninger markeret som dokumentation for videregivelse: 400 dage. |

En løst supportanmodning lukkes 14 dage efter den seneste besked, og så ophører medarbejdernes adgang til dens samtaler. En sag om en pakke lukkes 14 dage efter, at rettelsen er installeret.

### 2.5 Fakturering, forbrug og registreringer

| Data | Hvor længe de opbevares |
|---|---|
| Registrering af et lukket workspace (navn og fakturerings-id'er, der knytter den sidste faktura til det) | **5 år** fra udgangen af regnskabsåret (bogføringslovens § 12, stk. 1), derefter slettet. |
| Faktureringsperioder og dagligt forbrug | **5 år** fra udgangen af regnskabsåret (bogføringslovens § 12, stk. 1). |
| Fakturaer, Stripe-betalingsregistreringer og de faktureringsdata, der ligger bag dem | **5 år** fra udgangen af det regnskabsår, de vedrører (bogføringslovens § 12, stk. 1). Retsgrundlag: art. 6, stk. 1, litra c, GDPR. |
| Registrering af sanktionsscreening ([vilkårene §3.5](/da/vilkaar/#sanctions)) | Kundeforholdet og derefter **5 år**. |

### 2.6 Drift og sikkerhedskopier

| Data | Hvor længe de opbevares |
|---|---|
| Kortlivede tekniske registreringer | Udsendelser af app-notifikationer 24 timer; hvem der ser en samtale 1 dag; ubrugte billeder i Marketplace 30 dage. |
| Indgående e-mail til kunders egne maildomæner, hos Mailgun | Op til **3 dage**. |
| Kopier hos AI-udbydere og websøgning | AI-udbydere: se [Underdatabehandlere](/da/underbehandlere/). Søgeforespørgsler ved websøgning (Brave Software, Inc., USA, under standardbehandling): opbevares op til **90 dage** til fakturering, fejlfinding og forebyggelse af misbrug ([hvor behandlingen sker](/da/underbehandlere/#where-processing-happens)). |

Logge står i [afsnit 6](#logs) og sikkerhedskopier i [afsnit 7](#backups).

---

## 3. Automatisk sletning

En oprydning kører hver nat kl. **02:00 UTC** og fjerner data, der har nået slutningen af deres periode i afsnit 2. Forfalder usædvanligt meget på én gang, kan det tage flere nætter.

**Indstilling af opbevaringsperioden.** Workspace-admins indstiller **Opbevaring af samtaler** for hver organisation eller beder Logi om at ændre den. Logi beder om bekræftelse, før perioden forkortes. En ændret periode gælder for gemte samtaler fra den næste natlige oprydning: en kortere periode sletter dem, der er ældre end den, og det kan ikke fortrydes; en længere periode opbevarer dem, der endnu ikke er slettet, længere. Alle, der kan styre en samtale, kan **Beholde** den (afsnit 2.1).

---

## 4. Sådan eksporterer du dine data

**Dine egne data.** **Download alt om mig** i dine indstillinger laver én ZIP-fil med dine data fra alle de organisationer, du er med i: din profil, dine præferencer og det, Logi husker om dig; login-identiteter og telefoner; organisationer og adgang; samtaler, du har startet (JSON og Markdown med filer); dine transskriptioner og optagelser; dine egne forbindelser (uden hemmeligheder); invitationer, du har sendt; dine supportanmodninger; og apps, du har lavet. Vi giver besked i din Indbakke og på e-mail, når filen er klar (frister i afsnit 2.4). Op til 10 eksporter om dagen; Logi kan også lave en.

**En organisations eller et workspaces data.** Der er ingen selvbetjent eksport af en hel organisation eller et helt workspace; en workspace-admin kan anmode om en på kontakt@logicnodes.ai. Vi leverer den i et struktureret, almindeligt anvendt og maskinlæsbart format (f.eks. JSON eller CSV) inden for 10 arbejdsdage.

---

## 5. Sådan sletter du dine data {#deletion}

Slettede elementer kan gendannes inden for fristerne i afsnit 2; derefter fjernes de permanent fra den aktive database og fra sikkerhedskopierne inden for 30 dage (afsnit 7). Alle, der kan styre en samtale, kan slette den. Du kan slette enkelte noter i Logis hukommelse eller det hele under **Det, Logi husker om mig**.

**Din konto.** **Slet din konto** i dine indstillinger (eller en anmodning til kontakt@logicnodes.ai) sletter din konto og dine personoplysninger med det samme. To undtagelser:

- Er du den eneste person i dit workspace, deaktiveres din konto med det samme, og workspacet begynder sin lukning på 30 dage; din konto slettes, når lukningen er gennemført. Gendannes workspacet inden da, annulleres sletningen.
- Er du den eneste workspace-admin i et workspace, som andre bruger, skal du først gøre en anden til workspace-admin.

En person, som en workspace-admin fjerner fra deres sidste workspace, slettes på samme måde.

**En organisation.** En workspace-admin kan slette en organisation (**Slet organisation…**). Den slettes endeligt med alt indhold **30 dage** senere og kan annulleres indtil da. Et workspaces eneste organisation kan ikke slettes.

**Et workspace.** Et lukket workspaces organisationer er inaktive i **30 dage**, hvor lukningen kan annulleres. Derefter slettes organisationerne og workspacet, og abonnementet opsiges.

Skriftlig bekræftelse på en sletning: skriv til kontakt@logicnodes.ai.

---

## 6. Logge, og hvad der opbevares efter sletning {#logs}

Logge registrerer, hvad der er sket i Logi AI. Vi opbevarer dem som dataansvarlig i en fast periode, også efter en anmodning om sletning, på grundlag af vores legitime interesse i sikkerhed, i at forebygge svindel og i at fastlægge eller forsvare retskrav (art. 6, stk. 1, litra f, GDPR); den natlige oprydning (afsnit 3) sletter hver registrering ved udgangen af dens periode. Hvor art. 17, stk. 3, litra e, GDPR finder anvendelse, slettes de ikke efter anmodning. Revisionsregistreringer om din organisation kan fås efter anmodning på kontakt@logicnodes.ai; din organisations supportbesøg vises under **Indstillinger → Support**.

### 6.1 Revisionsloggen {#audit-log}

**Hvad en registrering indeholder.** Hændelsen; hvem der udførte den (bruger-id eller medarbejderen og den person, medarbejderen handlede for); det workspace, den organisation, app eller det element, den vedrører, med organisationens navn; gamle og nye værdier af ændrede indstillinger; IP-adresse, browser (user agent) og loginsession; og tidspunktet. Indhold, e-mailadresser og kode henvises der til, men de kopieres ikke ind, undtagen i ændrede indstillingsværdier (f.eks. en faktureringskontakt); i registreringerne af en slettet konto og af en person, der er fjernet fra et workspace, som indeholder personens e-mailadresse og navn; og i medarbejderregistreringer af en fjernet medarbejderplads eller en genoprettet workspace-admin, som indeholder personens e-mailadresse. Revisionsregistreringer kan ikke ændres eller slettes, før deres periode udløber, og de bevares, når det, de vedrører, slettes.

**Opbevares 5 år** fra hændelsen:

- alt, hvad en medarbejder hos LogicNodes gør, også i medarbejderværktøjerne;
- alt, hvad der gøres under et supportbesøg, herunder hvilke samtaler medarbejderne åbnede;
- hændelser om fakturering, forhandlere og rabatkoder samt medarbejderes handlinger vedrørende fakturering;
- ændringer af plan, forhandler, provision og kundesegment samt enterprise-opsætning af et workspace;
- registreringen i hvert workspace af, at en persons plads er fjernet, fordi personens konto er slettet (uden e-mailadresse eller navn);
- registreringen af, at et workspace er slettet.

**Opbevares 1 år** fra hændelsen: alle andre registreringer, herunder ændringer af organisationer, workspaces, adgang og indstillinger; skrivning af hemmeligheder; sletning af organisationer; registreringen af, at en person sletter sin egen konto; og registreringen af, at en workspace-admin fjerner en person, også når fjernelsen sletter personen (begge med personens e-mailadresse og navn). En kontosletning, som en medarbejder udfører, er en medarbejderhandling og opbevares 5 år.

**Hvorfor disse perioder.**

- *Medarbejderhandlinger og supportbesøg (5 år):* misbrug kan komme frem længe efter, og et krav forældes først 3 år efter, at fordringshaveren fik eller burde have fået kendskab til det (forældelseslovens § 3, stk. 1 og 2).
- *Hændelser om fakturering, forhandlere, rabatkoder og planer (5 år):* regnskabsmateriale (bogføringslovens § 12, stk. 1) og dokumentation i tvister om fakturering.
- *En slettet persons plads og et slettet workspace (5 år):* dokumentation for, at og hvornår sletningen er gennemført (GDPR art. 5, stk. 2), og forbindelsen til den sidste fakturering.
- *Alt andet (1 år):* hændelser, fejl og misbrug kommer normalt frem inden for få måneder.

### 6.2 Andre logge og registreringer

| Log | Hvad den indeholder | Hvor længe den opbevares |
|---|---|---|
| Registreringer af supportbesøg (Indstillinger → Support) | Medarbejderen, hvem eller hvad der blev besøgt, begrundelse, åbnede samtaler, foretagne ændringer | Revisionsregistreringen: **5 år** (afsnit 6.1). Listen over besøg: **3 år** fra besøget. |
| Medarbejderes åbning af en persons eller organisations data i medarbejderværktøjerne | Hvilken medarbejder der åbnede hvad, og hvornår | **1 år**. |
| Loginlog (Supabase) | Login- og kontohændelser, IP-adresse | Med personens konto; højst **3 år**. |
| Registreringer af kald til AI-modeller | Model, mængder, pris, organisation og samtale; intet indhold eller bruger-id | **13 måneder**. |
| Creditposteringer og registreringer af afviste credits | Ændringer af credits, hvem der foretog dem, en note | **13 måneder**. |
| Betalingshændelser fra Stripe | Henvisninger til workspace og Stripe | **13 måneder** efter modtagelse. |
| Serverlogge | Bruger-id'er; e-mailadresser i nogle poster (sletning af konti, ændringer af organisationer, invitationer); IP-adresse og status for afviste eller fejlede forespørgsler; for browsersessioner sessionen, organisationen og de websteder, der blev besøgt | Højst **3 år**; en størrelsesgrænse kan skubbe de ældste poster ud tidligere. |

**Når en person, en organisation eller et workspace slettes,** slettes personens loginlog sammen med kontoen (afsnit 5). Revisionsregistreringer bevares i deres periode (afsnit 6.1) med personens bruger-id, IP-adresse og browser og organisationens navn. Registreringer af supportbesøg bevares, men uden henvisningerne til personen eller organisationen.

---

## 7. Data i sikkerhedskopier {#backups}

Databasen sikkerhedskopieres hver nat, krypteret, til en Hetzner Storage Box i Helsinki, Finland; hver kopi opbevares i **30 dage**. Gemte filer (f.eks. optagelser, vedhæftede filer og eksporter) kopieres krypteret til samme Storage Box, hvor erstattede eller slettede filer opbevares i 30 dage. Vores databaseudbyder, Supabase, opbevarer desuden daglige sikkerhedskopier i **7 dage**.

Data, der slettes fra den aktive database, forsvinder derfor fra sikkerhedskopierne inden for **30 dage**. Sikkerhedskopierne kan ikke tilgås via platformen; vi bruger dem til at genoprette efter nedbrud og til at teste genoprettelsen. Beskyttelse: [sikkerhedsarkitekturen](/da/sikkerhedsarkitektur/#encryption).

---

## 8. Kontakt

Spørgsmål om opbevaring, eksport eller sletning: **kontakt@logicnodes.ai**. Svartider og øvrige kontakter: [Support](/da/support/#contact).

---
