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
| Samtaler (beskeder, filer, værktøjsresultater og kørselshistorik) | Organisationens opbevaringsperiode: **1 til 365 dage, som standard 90**, regnet fra samtalen sluttede. Fastsættes af workspace-admins for hver organisation (afsnit 3). |
| Beholdte samtaler (**Behold**) | Indtil nogen fjerner Behold eller sletter samtalen. Der er **intet maksimum**. |
| Transskriptioner og optagelser | Organisationens opbevaringsperiode, regnet fra transskriptionen blev færdig. **Det gælder også, når samtalen er beholdt:** Behold beskytter ikke transskriptioner og optagelser. |
| Slettede samtaler | Kan gendannes i **7 dage** og fjernes derefter permanent. |
| E-mails og webhook-kald, der starter en samtale (trigger-leveringer: indhold, headere og afsender) | **30 dage** efter at leveringen er afsluttet eller sidst set; ventende leveringer, indtil de er afsluttet. Optællinger pr. time af afviste leveringer: 30 dage. |
| Browserautomatisering (websites, i preview) | Trinnenes input, fejl og maskerede skærmbilleder: organisationens opbevaringsperiode. Trinnenes status og resultat: **400 dage**. Lukkede browsersessioner: **90 dage**. Et skærmbillede af vilkår, som Logi har accepteret på et website: så længe login til det website findes. |
| App-jobs og scriptkørsler | **30 dage**. |
| Baggrundsjobs | Platformens egne jobs **7 dage**; fejlede eller annullerede jobs **90 dage**; jobs, der vises for en person, **13 måneder**. |

### 2.2 Det, du bygger og gemmer

| Data | Hvor længe de opbevares |
|---|---|
| Agenter, apps (herunder deres data og filer) og pakker | Indtil de slettes. En slettet agent, app eller pakke ligger i arkivet i **30 dage**, hvor den kan gendannes, og fjernes derefter. |
| Ikke-publicerede gemte versioner af en agent eller app | **90 dage**, bortset fra de 50 nyeste. |
| Logis hukommelse, agenters hukommelse og organisationens viden | Indtil de slettes. Et slettet organisationsdokument ligger i papirkurven i **30 dage**. En person kan læse, ændre og slette det, Logi husker om dem, under **Det, Logi husker om mig**. |
| Tidligere delt hukommelse (kopieret, da Logis hukommelse blev personlig den 29. oktober 2026) | Slettes 90 dage efter kopien blev lavet; de slettede kopier opbevares 30 dage mere. |
| Integrationer og forbindelser | Indtil de fjernes. En fjernet integration kan fortrydes i **30 dage** og slettes derefter sammen med sine forbindelser. En afbrudt forbindelses hemmeligheder slettes **30 dage** efter afbrydelsen. |
| Egne AI-konti (forbundet af en workspace-admin) | Indtil de afbrydes. En afbrudt konto og dens hemmelighed slettes efter **30 dage**. |
| Links til opsætning af en forbindelse, sendt til en anden (herunder modtagerens e-mailadresse) | **30 dage** efter at linket er tilbagekaldt, brugt eller udløbet. |

### 2.3 Bank Connect

| Data | Hvor længe de opbevares |
|---|---|
| Kontoudtog, kontorapporter og notifikationer hentet fra banken samt bankens rå (krypterede) svar | **Indtil organisationen slettes.** At afbryde Bank Connect sletter dem **ikke**. Du kan bede os slette dem på kontakt@logicnodes.ai. |
| Banktransaktioner, der slås op i en samtale | Følger organisationens opbevaringsperiode for samtaler. |
| Organisationens banknøgle og certifikat | Slettes **30 dage** efter at Bank Connect er afbrudt. Afbrydelsen tilbagekalder ikke certifikatet i banken: bed din bank om at spærre aftalen. |

**Betalinger.** Betalingsregistreringer (hver betalingsfil sendt til banken samt loggen over betalinger, eventuelle godkendelser og bankens svar) opbevares, **så længe organisationen findes**, og udleveres eller slettes, når tjenesten ophører ([databehandleraftalen B.17](/da/databehandleraftale/#deletion)); at afbryde Bank Connect sletter dem ikke. Det er Kundens pligt at opbevare Kundens regnskabsmateriale (bogføringslovens § 12). Revisionsloggen gemmer en registrering af hver betalingsinstruks ([afsnit 6.1](#audit-log)).

### 2.4 Personer, konti og support

| Data | Hvor længe de opbevares |
|---|---|
| Din konto og profil (e-mail, navn, billede, præferencer) | Indtil din konto slettes (afsnit 5). |
| En konto, som LogicNodes med rimelighed anser for forladt | Kan slettes efter en meddelelse pr. e-mail ([vilkårene §11.1](/da/vilkaar/)). |
| Invitationer | **7 dage** efter at de er accepteret eller udløbet. |
| Punkter i Indbakken | **90 dage** efter at de er løst. Uløste punkter opbevares, indtil de er løst. |
| Telefoner logget ind i appen (til notifikationer) | Fjernes efter **270 dage** uden at være set. |
| Konti for personer uden for organisationen, der logger ind i en app med en e-mailkode | Slettes efter **30 dage** uden login, medmindre en app eller en åben invitation stadig nævner dem. |
| Din dataeksport (ZIP-fil) | Slettes efter **7 dage**; downloadlinket virker i 24 timer. |
| Supportanmodninger | En løst anmodning lukkes 14 dage efter den seneste besked, og så ophører medarbejdernes adgang til de samtaler, der er knyttet til den. Anmodningen og dens beskeder slettes **3 år** efter lukning eller sammen med kontoen for den person, der oprettede den. |
| Sager om pakker (sendt til pakkens skaber) | Lukkede sager slettes **24 måneder** efter lukning. En sag, hvis rettelse er installeret, lukkes 14 dage senere. |
| Forbindelser til ekstern AI (ikke generelt tilgængeligt) | En ubrugt tilladelse tilbagekaldes efter 90 dage og slettes 90 dage senere. Registreringer af kald og læsninger: 30 dage; læsninger, der er markeret som dokumentation for, hvad der blev videregivet: 400 dage. |

### 2.5 Fakturering, forbrug og registreringer

| Data | Hvor længe de opbevares |
|---|---|
| Registrering af et lukket workspace (navn og fakturerings-id'er, der knytter den sidste faktura til det) | **5 år** fra udgangen af regnskabsåret (bogføringslovens § 12, stk. 1), derefter slettet. |
| Faktureringsperioder og dagligt forbrug | **5 år** fra udgangen af regnskabsåret (bogføringslovens § 12, stk. 1). |
| Fakturaer, Stripe-betalingsregistreringer og de faktureringsdata, der ligger bag dem | **5 år** fra udgangen af det regnskabsår, de vedrører (bogføringslovens § 12, stk. 1). Retsgrundlag: art. 6, stk. 1, litra c, GDPR (retlig forpligtelse). |
| Registrering af sanktionsscreening ([vilkårene §3.5](/da/vilkaar/#sanctions)) | I kundeforholdet og derefter **5 år**. |

### 2.6 Drift og sikkerhedskopier

| Data | Hvor længe de opbevares |
|---|---|
| Kortlivede tekniske registreringer | Udsendelser af app-notifikationer 24 timer; hvem der ser en samtale 1 dag; ubrugte billeder i Marketplace 30 dage. |
| Indgående e-mail til kunders egne maildomæner, hos Mailgun | Op til **3 dage**. |
| Kopier hos AI-udbydere og websøgning | Hvad hver AI-udbyder opbevarer, står på siden [Underdatabehandlere](/da/underbehandlere/). Under standardbehandling sendes søgeforespørgsler ved websøgning til Brave Software, Inc. i USA, som opbevarer en registrering af dem i op til **90 dage** (fakturering, fejlfinding og forebyggelse af misbrug); se [hvor behandlingen sker](/da/underbehandlere/#where-processing-happens). |

Logge står i [afsnit 6](#logs) og sikkerhedskopier i [afsnit 7](#backups).

---

## 3. Automatisk sletning

En oprydning kører hver nat kl. **02:00 UTC** og fjerner de data, der har nået slutningen af deres periode i afsnit 2. Planlagte sletninger af organisationer kører kl. 02:15 UTC, og papirkurven for viden og fjernede integrationer tømmes senere samme nat. Hvis usædvanligt meget forfalder på én gang, kan oprydningen fordele det over flere nætter.

**Indstilling af opbevaringsperioden.** Workspace-admins indstiller **Opbevaring af samtaler** for hver organisation eller beder Logi om at ændre den. Logi beder om bekræftelse på et kort, før perioden forkortes, fordi det, den kortere periode sletter, ikke kan hentes tilbage. En ændret periode gælder også samtaler, der allerede er gemt, fra den næste natlige oprydning: en kortere periode sletter dem, der er ældre end den nye periode; en længere periode opbevarer dem, der endnu ikke er slettet, længere. Alle, der kan styre en samtale, kan **Beholde** den (afsnit 2.1).

---

## 4. Sådan eksporterer du dine data

**Dine egne data.** I dine indstillinger laver **Download alt om mig** én ZIP-fil med dine data fra alle de organisationer, du er med i: din profil, dine præferencer og det, Logi husker om dig; dine login-identiteter og telefoner; dine organisationer og din adgang; de samtaler, du har startet (som JSON og Markdown med deres filer); dine transskriptioner og optagelser; dine egne forbindelser (uden hemmeligheder); invitationer, du har sendt; dine supportanmodninger; og de apps, du har lavet. Vi giver dig besked i din Indbakke og på e-mail, når filen er klar (fristerne for link og fil står i afsnit 2.4). Du kan lave op til 10 eksporter om dagen eller bede Logi om at lave en.

**En organisations eller et workspaces data.** Der er ingen selvbetjent eksport af en hel organisation eller et helt workspace; en workspace-admin kan anmode om en på kontakt@logicnodes.ai. Vi leverer den i et struktureret, almindeligt anvendt og maskinlæsbart format (for eksempel JSON eller CSV) inden for 10 arbejdsdage.

---

## 5. Sådan sletter du dine data {#deletion}

Sletning sker med fristerne for gendannelse i afsnit 2, så en fejl kan rettes; derefter fjernes data permanent fra den aktive database og fra sikkerhedskopierne inden for 30 dage (afsnit 7). Alle, der kan styre en samtale, kan slette den. En slettet agent, app eller pakke flyttes til arkivet med alt indhold. Du kan slette enkelte noter i Logis hukommelse eller det hele under **Det, Logi husker om mig**.

**Din konto.** **Slet din konto** i dine indstillinger (eller en anmodning til kontakt@logicnodes.ai) sletter din konto og dine personoplysninger med det samme. Der er to undtagelser:

- Hvis du er den eneste person i dit workspace, deaktiveres din konto med det samme, workspacet begynder sin lukning på 30 dage, og din konto slettes, når lukningen er gennemført. Gendannes workspacet inden da, annulleres sletningen.
- Hvis du er den eneste workspace-admin i et workspace, som andre bruger, skal du først gøre en anden til workspace-admin.

En person, som en workspace-admin fjerner fra deres sidste workspace, slettes på samme måde.

**En organisation.** En workspace-admin kan slette en organisation (**Slet organisation…**). Sletningen planlægges **30 dage** frem og kan annulleres indtil da; på den dato slettes organisationen endeligt med alt indhold. Workspacets eneste organisation kan ikke slettes.

**Et workspace.** Når et workspace lukkes, er dets organisationer inaktive i **30 dage**, hvor lukningen kan annulleres. Derefter slettes organisationerne og workspacet, og abonnementet opsiges.

Hvis du har brug for skriftlig bekræftelse på en sletning, for eksempel i forbindelse med en GDPR-anmodning om sletning, kan du skrive til kontakt@logicnodes.ai.

---

## 6. Logge, og hvad der opbevares efter sletning {#logs}

Logge registrerer, hvad der er sket i Logi AI. Vi opbevarer dem som dataansvarlig på grundlag af vores legitime interesse i sikkerhed, i at forebygge svindel og i at fastlægge eller forsvare retskrav (art. 6, stk. 1, litra f, GDPR), i en fast periode, også efter en anmodning om sletning; den natlige oprydning (afsnit 3) sletter hver registrering ved udgangen af dens periode. Hvor art. 17, stk. 3, litra e, GDPR finder anvendelse, slettes de ikke efter anmodning. Revisionsregistreringer om din organisation kan fås efter anmodning på kontakt@logicnodes.ai, og din organisations supportbesøg vises under **Indstillinger → Support**.

### 6.1 Revisionsloggen {#audit-log}

**Hvad en registrering indeholder.** Hændelsens art; hvem der udførte den (personens bruger-id eller medarbejderen og den person, en medarbejder handlede for); det workspace, den organisation, app eller det element, den vedrører, med organisationens navn; for ændrede indstillinger de gamle og nye værdier af de berørte felter; IP-adresse, browser (user agent) og loginsession; og tidspunktet. Indhold, e-mailadresser og kode nævnes i en registrering, men kopieres ikke ind i den, undtagen i ændrede indstillingsværdier (f.eks. en faktureringskontakt). En anden undtagelse er registreringen af en slettet konto, som indeholder personens e-mailadresse og navn. Revisionsregistreringer kan ikke ændres eller slettes, undtagen af oprydningen ved udgangen af deres periode, og de bevares, når den person, organisation eller det workspace, de vedrører, slettes.

**Opbevares 5 år** fra hændelsen:

- alt, hvad en medarbejder hos LogicNodes gør, også i medarbejderværktøjerne;
- alt, hvad der gøres under et supportbesøg, herunder hvilke samtaler medarbejderne åbnede;
- hændelser om fakturering, forhandlere og rabatkoder samt medarbejderes handlinger vedrørende fakturering;
- planændringer, ændringer af forhandler og provision, ændringer af kundesegment og enterprise-opsætning af et workspace;
- registreringen i hvert workspace af, at en persons plads er fjernet, fordi personens konto er slettet (den indeholder ingen e-mailadresse eller navn);
- registreringen af, at et workspace er slettet.

**Opbevares 1 år** fra hændelsen: alle andre registreringer. Det gælder blandt andet ændringer af organisationer, workspaces, personers adgang og indstillinger; skrivning af hemmeligheder; sletning af organisationer; og den registrering, der skrives, når en person sletter sin egen konto, og som indeholder den slettede persons e-mailadresse og navn. Hvis en medarbejder udfører sletningen af en konto, er registreringen en medarbejderhandling og opbevares 5 år.

**Hvorfor disse perioder.**

- *Medarbejderhandlinger og supportbesøg (5 år):* de viser, hvem hos LogicNodes der har haft adgang til en Kundes data, og hvad de gjorde. Misbrug kan komme frem længe efter, og et krav forældes først 3 år efter, at fordringshaveren fik eller burde have fået kendskab til det (forældelseslovens § 3, stk. 1 og 2).
- *Hændelser om fakturering, forhandlere, rabatkoder og planer (5 år):* de er grundlaget for fakturaer, krediteringer og provision, opbevares som andet regnskabsmateriale (bogføringslovens § 12, stk. 1) og afgør tvister om, hvad der er opkrævet eller betalt.
- *En slettet persons plads og et slettet workspace (5 år):* de dokumenterer, at og hvornår sletningen er gennemført (GDPR art. 5, stk. 2), og knytter den sidste fakturering til workspacet.
- *Alt andet (1 år):* sikkerhedshændelser, fejl og misbrug kommer normalt frem inden for få måneder.

### 6.2 Andre logge og registreringer

| Log | Hvad den indeholder | Hvor længe den opbevares |
|---|---|---|
| Registreringer af supportbesøg (listen under Indstillinger → Support) | Medarbejderen, den besøgte person eller organisation, begrundelsen, de åbnede samtaler og de foretagne ændringer | Revisionsregistreringen af hvert besøg: **5 år** (afsnit 6.1). Selve listen over besøg: **3 år** fra besøget, også efter den besøgte person eller organisation er slettet. |
| Registreringer af, at medarbejdere åbner en persons eller organisations data i medarbejderværktøjerne | Hvilken medarbejder der åbnede hvilken person eller organisation, og hvornår | **1 år**. |
| Loginlog (vores loginudbyder, Supabase) | Login- og kontohændelser med IP-adresse | Slettes sammen med personens konto og senest efter **3 år**. |
| Registreringer af kald til AI-modeller | Model, mængder, pris, organisationen og samtalen; intet indhold og intet bruger-id | **13 måneder**. |
| Creditposteringer og registreringer af afviste credits | Ændringer af credits med den person, der foretog dem, og en note | **13 måneder**. |
| Betalingshændelser fra Stripe | Henvisninger til workspace og Stripe | **13 måneder** efter behandling. |
| Serverlogge på vores produktionsservere | Bruger-id'er; e-mailadresser i nogle poster (sletning af konti, ændringer af organisationer, invitationer); IP-adresse og status for afviste eller fejlede forespørgsler; for browsersessioner sessionen, organisationen og de websteder, der blev besøgt | Højst **3 år**; en størrelsesgrænse kan skubbe de ældste poster ud tidligere. |

**Når en person, en organisation eller et workspace slettes,** slettes en persons loginlog sammen med kontoen (afsnit 5). Revisionsregistreringer bevares i deres periode (afsnit 6.1) med personens bruger-id, IP-adresse og browser og organisationens navn. Registreringer af supportbesøg bevares, men uden henvisningerne til personen eller organisationen.

---

## 7. Data i sikkerhedskopier {#backups}

Vi tager hver nat en krypteret sikkerhedskopi af databasen til en Hetzner Storage Box i Helsinki, Finland, og opbevarer hver kopi i **30 dage**. Gemte filer (for eksempel optagelser, vedhæftede filer og eksporter) kopieres krypteret til samme Storage Box, og filer, der erstattes eller slettes, opbevares dér i 30 dage. Vores databaseudbyder, Supabase, opbevarer desuden sine egne daglige sikkerhedskopier i **7 dage**.

Data, der slettes fra den aktive database, forsvinder derfor fra sikkerhedskopierne inden for **30 dage**. Sikkerhedskopierne kan ikke tilgås via platformen; vi bruger dem til at genoprette efter et nedbrud og til at teste genoprettelsen. Hvordan sikkerhedskopierne er beskyttet, er beskrevet i [sikkerhedsarkitekturen](/da/sikkerhedsarkitektur/#encryption).

---

## 8. Kontakt

Spørgsmål om dataopbevaring, eksport eller sletning: **kontakt@logicnodes.ai**. Svartider og vores øvrige kontakter står på siden [Support](/da/support/#contact).

---
