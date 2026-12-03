---
layout: legal
title: Privatlivspolitik
last_updated: 2026-12-02
lang: da
lang_equivalent: /en/privacy-policy/
---

# Privatlivspolitik

<p class="last-updated">Senest opdateret: {{ page.last_updated | date: "%B %-d, %Y" }}</p>

---

## 1. Hvem vi er {#controller}

LogicNodes ApS ("LogicNodes", "vi", "os") leverer **Logi AI**, en platform, hvor virksomheder arbejder med Logi, AI-assistenten, og med deres egne agenter, apps og integrationer. Denne politik forklarer, hvordan vi indsamler, bruger og deler personoplysninger, når du bruger Logi AI: webappen på app.logicnodes.ai, telefonappen og de apps, som Kunder bygger på platformen. Den indeholder de oplysninger, der kræves efter databeskyttelsesforordningens (GDPR) artikel 13 og 14.

**Dataansvarlig:** LogicNodes ApS, Sletvej 2D, 8310 Tranbjerg, Danmark, CVR DK45318362, legal@logicnodes.ai. **Databeskyttelsesrådgiver (DPO):** dpo@logicnodes.ai.

Vi er etableret i Danmark og direkte underlagt GDPR; vores ledende tilsynsmyndighed er Datatilsynet ([afsnit 11](#complaint)). For personer i Storbritannien betyder "GDPR" her UK GDPR sammenholdt med Data Protection Act 2018; for personer i Schweiz den schweiziske forbundslov om databeskyttelse (FADP) i den reviderede udgave fra 1. september 2023.

**Hvem har ansvaret for hvad.** LogicNodes er **dataansvarlig** for de oplysninger, vi har brug for til at drive din konto og vores virksomhed, og denne politik handler primært om disse oplysninger. For det indhold, som en **Kunde** (den virksomhed, der har et workspace og har accepteret vores [vilkår](/da/vilkaar/)) lægger i Logi AI, er Kunden dataansvarlig, og vi er Kundens databehandler ([afsnit 6](#customer-data)).

## 2. Oplysninger vi indsamler

Tabellen i [afsnit 3](#legal-bases) viser de oplysninger, vi har som dataansvarlig, hvorfor, på hvilket grundlag og hvor længe. Bruger du en adgangskode, hashes og opbevares den af Supabase Auth, og vi ser den aldrig i klartekst. Dit profilbillede er et, du uploader, eller som vi kopierer fra dit Google- eller Microsoft-login. Ved Log ind med Apple gemmer vi et token i vores krypterede boks, så vi kan tilbagekalde det hos Apple, når du sletter din konto. Totrinslogin bruger en faktor fra en godkendelsesapp (TOTP). Kort indtastes direkte hos Stripe; vi gemmer ikke kortnumre.

### 2.1 Telefonappen

- **Login** - som i webappen samt Log ind med Apple.
- **Biometrisk oplåsning** - slår du det til, gemmer appen din e-mail og adgangskode på telefonen, så de kun kan læses, når dit fingeraftryk eller ansigt er genkendt (telefonens kode kan ikke bruges i stedet), og bruger dem kun til at logge dig ind.
- **Optagelse** - appen kan optage i baggrunden og uploade optagelser som baggrundsopgaver. Optagelser er Kundens indhold ([afsnit 6](#customer-data)).
- **Din telefon** - et push-token, telefonmodel, styresystem og appversion, registreret, når telefonen tillader beskeder fra appen.
- **Push-notifikationer** - sendes via Apple (APNs) eller Google (Firebase Cloud Messaging) i USA, som kun modtager push-tokenet og en fast tekst, aldrig navne, organisationens navn, titler på godkendelser eller indhold ([listen over underdatabehandlere](/da/underbehandlere/#eu-processing)).
- **Skrifttyper** - følger med appen; appen henter ikke skrifttyper fra Google.

### 2.2 Cookies, og hvad vi ikke indsamler

Logi AI sætter kun førstepartscookies: Supabase-login-sessionscookies (`sb-*`) og nogle få præferencecookies (sprog, tema, reduceret bevægelse, tidszone og seneste organisationer). Hver enkelt, og hvad appen gemmer i din browsers lager, er beskrevet i vores [cookiepolitik](/da/cookie-notice/).

Vi indsamler ikke data til annoncering eller sporing på tværs af websteder, analyser til marketing, tredjepartscookies eller sporingspixels, enhedsfingeraftryk eller præcis placering (f.eks. GPS). Vi gemmer dog din tidszone og IP-adresser i vores logge.

## 3. Formål og retsgrundlag {#legal-bases}

Vi bruger oplysningerne til at logge dig ind, drive Logi AI, tilpasse Logis svar, fakturere workspacet, beskytte konti og forebygge misbrug, hjælpe Kunder, sende nødvendige beskeder (tjenesteopdateringer, sikkerhedsadvarsler, svar; aldrig markedsføring) og opfylde retlige forpligtelser.

| Hvad vi gør | Oplysninger | Retsgrundlag | Opbevares |
|---|---|---|---|
| Konto, præferencer, adgang og telefon | E-mail, navn, billede, hashet adgangskode, identitet fra Google, Microsoft eller Apple, totrinsfaktor, sessionstokens; præferencer (sprog, tidszone, tema, reduceret bevægelse, notifikationer); pladser, adgang til organisationer og ting i dem (Kan bruge / Kan redigere), teams, brugsniveau, invitationer; sete guider, belønningsopgaver og credits; push-token, telefonmodel, styresystem, appversion | Kontrakt, art. 6, stk. 1, litra b, eller legitime interesser, art. 6, stk. 1, litra f (se under tabellen) | Til kontoen slettes; en session udløber efter 30 dage uden brug; adgangen ophører, når du forlader workspacet; ventende invitationer 7 dage efter accept eller udløb; telefonoplysninger 270 dage efter, at telefonen sidst blev set |
| Fakturering via Stripe | Faktureringskontakt, workspacets og virksomhedens navn, adresse, momsnummer, abonnement, forbrug, fakturaer; kortoplysninger indtastet hos Stripe | Kontrakt, art. 6, stk. 1, litra b, eller legitime interesser, art. 6, stk. 1, litra f (se under tabellen); retlig forpligtelse, art. 6, stk. 1, litra c (bogføringslovens § 12, stk. 1) | Faktureringsperioder og forbrug 5 år fra udgangen af regnskabsåret; creditposteringer og Stripe-hændelser 13 måneder. Stripe opbevarer betalingsdata efter sine egne vilkår ([afsnit 5](#recipients)) |
| Sanktionsscreening ([vilkårene §3.5](/da/vilkaar/#sanctions)) | Navnene på workspacet og dets organisationer; navn, land og skatte-ID i faktureringsoplysningerne | Retlig forpligtelse, art. 6, stk. 1, litra c (forordning (EU) nr. 269/2014 og 833/2014). Modtagere: de kompetente myndigheder, hvor loven kræver en indberetning | I kundeforholdet og derefter 5 år |
| Supportbesøg og medarbejderes adgang | Medarbejderens identitet, besøgt organisation eller person, begrundelse, åbnede samtaler, foretagne ændringer, IP-adresse | Legitime interesser, art. 6, stk. 1, litra f (support, platformsintegritet) | 5 år (revisionsregistreringer); listen under Indstillinger → Support 3 år; medarbejderes visninger af en kunde 1 år |
| Revisionslogge | Bruger-ID, IP-adresse, browser, hændelsestype, hvad den vedrører; registreringen af en slettet konto indeholder også dens e-mail og navn | Legitime interesser, art. 6, stk. 1, litra f (sikkerhed, retskrav; sletning begrænset af art. 17, stk. 3, litra e) | 1 eller 5 år efter klasse ([opbevaring af data, afsnit 6.1](/da/data-retention/#audit-log)) |
| Registrering af en slettet konto | E-mail, navn, hvordan og af hvem den blev slettet | Legitime interesser, art. 6, stk. 1, litra f (svindel, retskrav; sletning begrænset af art. 17, stk. 3, litra e) | 1 år |
| Loginlog | Login- og kontohændelser, IP-adresse | Legitime interesser, art. 6, stk. 1, litra f (sikkerhed) | Slettes med din konto og senest efter 3 år |
| Serverlogge | Bruger-ID'er og i nogle poster e-mailadresser (sletning af konti, ændringer af organisationer, invitationer); IP-adresser for afviste eller fejlede forespørgsler | Legitime interesser, art. 6, stk. 1, litra f (drift og sikring af tjenesten) | Højst 3 år; en størrelsesgrænse kan overskrive de ældste poster tidligere |
| Supportanmodninger og henvendelser | Kontaktoplysninger, anmodningen og dens beskeder, korrespondance | Legitime interesser, art. 6, stk. 1, litra f (at svare dig, dokumentere hvad der blev aftalt) | Supportanmodninger: 3 år efter, at anmodningen er lukket ([Dataopbevaring](/da/data-retention/#periods)); anden korrespondance: korrespondancen plus en rimelig periode |
| Samlet brugsstatistik | Platformens metadata (såsom registreringer af kald til AI-modeller uden samtaleindhold) og Vercel Analytics | Legitime interesser, art. 6, stk. 1, litra f (at beslutte, hvad vi skal bygge); laves kun ud fra platformens registreringer af brugen af funktioner, aldrig ud fra samtale- eller Kundeindhold; kun totaler rapporteres, og de deles aldrig med tredjeparter | Registreringer af kald til AI-modeller 13 måneder |

**Besøgende på Kunders apps.** På en Kundes eget domæne tæller Vercel Web Analytics sidevisninger uden cookies; det gør vi for Kunden som dens databehandler efter [databehandleraftalen](/da/databehandleraftale/).

Vi bruger ingen oplysninger til annoncering eller til formål, der ikke står her, og vi bruger ikke dine personoplysninger til at træne, finjustere eller evaluere AI-modeller.

**Legitime interesser.** Hvor vi bygger på art. 6, stk. 1, litra f, har vi afvejet vores interesse mod dine: oplysningernes karakter, hvor lidt behandlingen griber ind, og hvad brugere af en erhvervsplatform med rimelighed kan forvente, herunder at medarbejdere yder support. Vores interesser tilsidesættes ikke af dine rettigheder og frihedsrettigheder. Du kan til enhver tid gøre indsigelse ([afsnit 10](#your-rights)).

**Kontrakt eller legitime interesser.** Kontrakt (art. 6, stk. 1, litra b) er vores grundlag, hvor du selv er vores aftalepart, f.eks. når du har workspacet som enkeltmandsvirksomhed. Bruger du Logi AI som ansat eller anden person hos en Kunde, er aftalen indgået med Kunden, og vi bygger i stedet på vores og Kundens legitime interesse i at levere den tjeneste, Kunden har bestilt til sine personer (art. 6, stk. 1, litra f).

**Samtykke.** Vi bygger ikke behandlingerne i tabellen på samtykke. Beder vi om dit samtykke til andet, kan du til enhver tid trække det tilbage, lige så let som du gav det, uden at det berører lovligheden af behandlingen før tilbagetrækningen.

**Skal du give os oplysningerne?** Din e-mailadresse er nødvendig for at oprette en konto og logge ind; uden den kan du ikke bruge Logi AI. Faktureringsoplysningerne er nødvendige for Kundens aftale, og bogføringsloven kræver, at vi opbevarer dem. Ud over det kræver hverken lov eller aftale, at du giver os oplysninger: resten vælger du selv at give, eller det opstår, når du bruger Logi AI.

**Hvor oplysningerne kommer fra.** Mest fra dig selv. Nogle kommer fra andre: din identitet fra Google, Microsoft eller Apple, når du logger ind med dem; dit navn, din e-mailadresse, din plads og din adgang fra Kundens workspace-admins og de personer, der inviterer dig eller deler noget med dig; faktureringsoplysninger fra Kundens faktureringskontakt og fra Stripe; og logposter fra vores systemer, når du, andre i dit workspace eller LogicNodes' medarbejdere handler i din konto.

## 4. Hvor længe vi opbevarer oplysninger

Tabellen ovenfor angiver perioderne for de oplysninger, vi er dataansvarlige for; indhold, slettede elementer og sikkerhedskopier står på vores side om [dataopbevaring](/da/data-retention/#periods).

## 5. Hvem vi deler oplysninger med {#recipients}

Vi sælger, udlejer eller bytter ikke personoplysninger, og vi deler ingen med annonceringsnetværk eller datamæglere. Vi deler dem kun:

- **Med tjenesteudbydere (underdatabehandlere)**, der kontraktligt er forpligtet til kun at bruge oplysningerne til deres tjeneste for os, beskytte dem og slette eller returnere dem, når tjenesten ophører: for vores egne oplysninger udbydere af hosting, database, e-mail og fakturering. Fakturering sker via Stripe Payments Europe, Limited (Irland) og Stripe, LLC (USA); Stripe er desuden selvstændig dataansvarlig for forebyggelse af svindel, hvidvaskkontrol og sine regulerede betalingstjenester. Stripe er nævnt her; [listen over underdatabehandlere](/da/underbehandlere/) nævner de øvrige med formål og placering.
- **Hvor loven kræver det**, eller hvor vi i god tro mener, det er nødvendigt for at overholde loven, beskytte vores rettigheder, ejendom eller sikkerhed, undersøge svindel eller sikkerhedsproblemer eller beskytte os mod juridisk ansvar.
- **På din anmodning eller efter din instruks**, for eksempel når du beder os om at videregive oplysninger til nogen.
- **Inden for Logi AI.** Personer i din organisation ser det, der er delt med dem ("Hvem kan bruge den": Kun mig / Alle i ‹organisation› / Udvalgte personer), og workspace-admins har adgang til alle organisationer i deres workspace. Skaberprofiler i Marketplace er offentlige. Et problem, der meldes med en installeret pakke, når frem til **skaberens** organisation som en maskeret sag, der aldrig nævner, hvem der skrev beskederne ([databehandleraftalen](/da/databehandleraftale/#package-issues)).

### 5.1 Integrationer og forbindelser

Når Kundens personer forbinder en integration (f.eks. Google Workspace, Microsoft 365, Shopify eller et bogføringssystem), flyder data mellem Logi AI og tjenesten efter Kundens anvisning. Tjenestens egne vilkår og privatlivspolitik regulerer dens behandling, og LogicNodes er ikke ansvarlig for den. Når et workspace forbinder sin egen AI-konto, arbejder den udbyder for Kunden, ikke for os.

Hvilken forbindelse Logi bruger, står i [vilkårene](/da/vilkaar/#integrations). **Forbinder du din egen konto** (f.eks. din postkasse), kommer dens data ind i organisationens samtaler, hvor de personer, der har adgang til dem, kan se dem, og de følger organisationens opbevaringsperiode.

**Brugerdata fra Google.** Logi AI's brug og overførsel af oplysninger modtaget fra Google API'er til andre apps vil overholde [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), herunder kravene om begrænset brug (Limited Use). Data fra Google Workspace API'er (såsom Gmail, Drev, Kalender og Kontakter) bruges kun til at levere de funktioner, du bruger dem til, og videregives kun til vores underdatabehandlere (såsom AI-modeludbyderen) for at levere disse funktioner. De sælges ikke, bruges ikke til annoncering og overføres eller bruges ikke til at skabe, træne eller forbedre nogen maskinlærings- eller AI-model, hverken generelle eller ikke-personaliserede modeller. Medarbejdere hos LogicNodes læser dem kun under support, som du accepterede, da du oprettede dig (ved at acceptere Vilkårene), og som din organisation kan slå fra; ved nødadgang af hensyn til sikkerhed, misbrug eller juridiske forhold; eller hvor loven kræver det ([afsnit 7](#staff-access)).

### 5.2 Bank Connect

Med **Bank Connect** henter Logi AI organisationens kontoudtog fra organisationens egen bank og sender, når betalinger bruges, betalingsfiler (hver betalingsmodtagers navn, kontonummer, beløb, reference og dato) til banken efter organisationens godkendelsesindstillinger og grænser ([vilkårene](/da/vilkaar/#bank-connect)). Kontoudtogene indeholder modparternes navne, kontonumre, beløb og tekster, og posteringer, som Logi slår op, indgår i samtalen og når derfor frem til den AI-udbyder, der bruges; hvor længe kontoudtog og betalingsregistreringer opbevares, står på vores side om [dataopbevaring](/da/data-retention/#periods). Banken er selvstændig dataansvarlig, ikke vores underdatabehandler; Kunden er dataansvarlig for de personer, der optræder i dens bankdata.

## 6. Indhold i en Kundes workspace {#customer-data}

Samtaler, filer, optagelser og transskriptioner, organisationens viden og hukommelse (herunder det, Logi husker om dig), data, som integrationer henter ind, og e-mails og webhook-kald sendt til agenter (med afsenderens oplysninger) tilhører Kunden. For dette indhold er **Kunden dataansvarlig**, og LogicNodes er Kundens **databehandler** efter vores [databehandleraftale](/da/databehandleraftale/) og handler på Kundens dokumenterede instrukser; vi bruger det ikke til egne formål. **Spørgsmål og anmodninger om dette indhold skal rettes til Kunden**, f.eks. din arbejdsgiver. Sender du os en anmodning om dette indhold, giver vi den videre til Kunden og fortæller dig, at vi har gjort det.

Indholdet kan rumme alle slags personoplysninger, herunder særlige kategorier (GDPR art. 9) og CPR-numre; vi kontrollerer ikke indholdet, og Kunden skal selv have et retsgrundlag og oplyse de berørte personer ([databehandleraftalen om særlige kategorier](/da/databehandleraftale/#sensitive-data)). Hvor indholdet behandles, og reglerne for særlige kategorier af oplysninger, står i [Hvor behandlingen sker](/da/underbehandlere/#where-processing-happens).

**Personer, der bruger en Kundes apps**, får Kundens egen privatlivsmeddelelse. Hvor længe vi opbevarer eksterne brugeres login-konti, står på vores side om [dataopbevaring](/da/data-retention/#periods); hvad en besøgendes browser gemmer, står i vores [cookiepolitik](/da/cookie-notice/).

## 7. Sikkerhed og medarbejderes adgang {#staff-access}

Data krypteres under overførsel (TLS) og ved lagring, også vores natlige sikkerhedskopier af databasen, og sikkerhed på rækkeniveau adskiller organisationer. Ingen overførsel over internettet er helt sikker. Detaljer: [sikkerhedsarkitektur](/da/sikkerhedsarkitektur/).

Et begrænset antal autoriserede medarbejdere under NDA, der er uddannet i at håndtere kundedata, læser kun kundeindhold under support, som brugeren accepterede ved oprettelsen (ved at acceptere Vilkårene), og som organisationen kan slå fra; ved nødadgang af hensyn til sikkerhed, misbrug eller juridiske forhold; eller hvor loven kræver det. Under support bruger, gemmer eller håndterer de kun kundedata, hvor det er strengt nødvendigt. Hver handling er knyttet til en navngiven medarbejder, revisionslogges og vises under Indstillinger → Support, hvor organisationen kan slå "Logi AI-support må komme ind, når det hjælper dig" fra. Nødadgang (break-glass) kan åbnes i 1 til 24 timer med en skriftlig begrundelse, også når supportadgang er slået fra, og varsles pr. e-mail. Medarbejderne bruger kun Claude Code via Anthropic til arbejde på platformen, aldrig med kundedata eller produktionslogge; hvor support kræver kundedata, bruger de Claude Code via Google Cloud Vertex AI i EU. [Databehandleraftalen om medarbejderes adgang](/da/databehandleraftale/#staff-access) fastsætter de fulde vilkår, som Kunden accepterer ved at acceptere Vilkårene.

## 8. Internationale overførsler {#transfers}

Vi opbevarer personoplysninger i EU og overfører dem ikke ud af EØS med henblik på opbevaring; hver udbyders placering står på [listen over underdatabehandlere](/da/underbehandlere/). Nogle af vores udbydere er amerikanske virksomheder eller ejes af dem. Fjernadgang uden for EØS (f.eks. ved support) og amerikansk lovgivning kan indebære en overførsel, som deres aftaler dækker med de grundlag, der står nedenfor.

Hvor en udbyder behandler oplysninger, vi er dataansvarlige for, uden for EØS, bygger overførslen på **EU-US Data Privacy Framework** (tilstrækkelighedsafgørelsen af 10. juli 2023), hvor udbyderen er certificeret, og ellers på **standardkontraktbestemmelserne** (afgørelse (EU) 2021/914), modul 2. Faktureringsoplysninger, som Stripe, LLC behandler i USA, bygger på Data Privacy Framework, som Stripe, LLC er certificeret under. Kundens indhold, som et valg fra Kunden under standardbehandling sender ud af EØS (f.eks. søgeforespørgsler ved websøgning til Brave Software, Inc. i USA), overføres efter det grundlag, der står for valget i [Hvor behandlingen sker](/da/underbehandlere/#where-processing-happens), som beskrevet i [databehandleraftalen om overførsler](/da/databehandleraftale/#transfers). Kopi af bestemmelserne udleveres på anmodning.

**To undtagelser.** Push-notifikationer via Apple (APNs) i USA har intet overførselsgrundlag, da Apple ikke tilbyder et; en push-besked indeholder kun push-tokenet og en fast tekst, aldrig indhold. Søgeforespørgsler ved websøgning går til Brave Software, Inc. i USA under standardkontraktbestemmelserne i Braves tillæg, som efter Braves eget udsagn ikke dækker forespørgslerne; hold følsomme oplysninger ude af søgninger.

Efter britisk ret bruger vi den britiske internationale dataoverførselsaftale (IDTA) eller UK-tillægget til EU's standardkontraktbestemmelser; efter schweizisk FADP gælder bestemmelserne, idet henvisninger til GDPR læses som FADP og schweizisk ret.

## 9. Automatiske afgørelser {#automated-decisions}

LogicNodes træffer ingen afgørelser om dig ved automatisk behandling, der har retsvirkning eller på tilsvarende måde betydeligt påvirker dig (GDPR art. 22).

Automatiseringer i Logi AI sættes op af Kunden og handler kun inden for Kundens opsætning og godkendelsesindstillinger ([vilkårene](/da/vilkaar/#ai-outputs)); betalinger via Bank Connect følger Kundens godkendelsesindstillinger og grænser ([vilkårene §9.3](/da/vilkaar/#bank-connect)).

Hvor en Kundes automatiseringer kan påvirke personer betydeligt, er Kunden som dataansvarlig ansvarlig for art. 22, herunder menneskelig gennemgang, forklaring og mulighed for at anfægte. Godkendelsesindstillingerne er værktøjer, Kunden kan bruge; LogicNodes stiller ikke disse garantier til rådighed på Kundens vegne ([databehandleraftalen](/da/databehandleraftale/#sensitive-data)).

## 10. Dine rettigheder {#your-rights}

Efter GDPR har du, med de betingelser og undtagelser, forordningen fastsætter, ret til:

- **Indsigt (art. 15)** - en kopi af dine oplysninger og oplysning om, hvordan vi behandler dem.
- **Berigtigelse (art. 16)** - at få dine oplysninger rettet eller gjort fuldstændige.
- **Sletning (art. 17)** - undtagen hvor vi skal opbevare oplysninger efter loven (f.eks. regnskabsmateriale efter bogføringsloven) eller af hensyn til retskrav.
- **Begrænsning (art. 18)** - at vi opbevarer, men ikke bruger, dine oplysninger, mens deres rigtighed eller din indsigelse undersøges, eller hvor du har brug for dem til et retskrav.
- **Dataportabilitet (art. 20)** - at modtage de oplysninger, du har givet os under kontrakten, i et struktureret, maskinlæsbart format og give dem videre til en anden dataansvarlig.
- **Indsigelse (art. 21)** - mod behandling på grundlag af legitime interesser; vi stopper så, medmindre vi har vægtige grunde eller skal bruge oplysningerne til retskrav. Du kan altid gøre indsigelse mod direkte markedsføring; vi sender ingen.
- **Ikke at være genstand for automatiske afgørelser (art. 22)** - se [afsnit 9](#automated-decisions).
- **Klage** til en tilsynsmyndighed ([afsnit 11](#complaint)).

**I dine indstillinger** kan du:

- **"Download alt om mig"**: én ZIP-fil med din profil, dine samtaler og de øvrige oplysninger om dig; hvad den indeholder, og hvor længe linket virker, står i afsnit 4 på vores side om [dataopbevaring](/da/data-retention/). En Kunde kan bede os om en eksport af en organisations data (f.eks. JSON eller CSV).
- Ændre dit navn, billede, sprog og din tidszone; kontakt os for alt andet.
- **"Det, Logi husker om mig"**: se og slet Logis noter om dig, eller vælg "Glem alt…" i alle organisationer.
- **"Slet din konto"** (eller skriv til kontakt@logicnodes.ai); hvordan og hvornår den slettes, står i afsnit 5 på vores side om [dataopbevaring](/da/data-retention/#deletion). Vi beholder kun de revisions- og faktureringsregistreringer og serverlogge, der står i [afsnit 3](#legal-bases). Indhold i en organisation tilhører Kunden: bed Kunden om at slette det.

Du kan framelde dig ikke-nødvendige beskeder; vi kan stadig sende dem, din kontos sikkerhed kræver.

**Anmodning til os.** Skriv til legal@logicnodes.ai med emnet "GDPR-rettighedsanmodning", og oplys, hvilken rettighed du vil bruge, og nok til, at vi kan identificere dig. Vi kan bede dig bekræfte din identitet og bruger ikke de oplysninger til andet. Vi svarer uden unødig forsinkelse og senest inden for **30 kalenderdage** (art. 12, stk. 3); ved komplekse eller mange anmodninger kan vi forlænge fristen med to måneder og oplyser dig om årsagen inden for de første 30 dage. Det er gratis, men vi kan opkræve et rimeligt gebyr for eller afvise åbenbart grundløse eller overdrevne anmodninger.

## 11. Klage {#complaint}

Du kan klage til en tilsynsmyndighed, navnlig der, hvor du bor eller arbejder, eller hvor den påståede overtrædelse fandt sted. Vores ledende tilsynsmyndighed er Datatilsynet, Carl Jacobsens Vej 35, 2500 Valby; [datatilsynet.dk](https://www.datatilsynet.dk), dt@datatilsynet.dk. I Storbritannien: Information Commissioner's Office (ICO), Wycliffe House, Water Lane, Wilmslow, Cheshire SK9 5AF; ico.org.uk. I Schweiz: Federal Data Protection and Information Commissioner (FDPIC); edoeb.admin.ch.

## 12. Børn

Logi AI er for erhvervsbrugere. Organisationer sørger for, at deres brugere opfylder gældende alderskrav. Vi indsamler ikke bevidst oplysninger om personer under 16 år, og opdager vi, at vi har gjort det, sletter vi dem.

## 13. Ændringer af denne politik

Vi giver besked om væsentlige ændringer mindst **14 dage**, før de træder i kraft, pr. e-mail til hvert workspaces admins og faktureringskontakt og med en meddelelse på vores websted, og vi opdaterer datoen øverst. Ændringer, der ikke berører dine rettigheder, f.eks. rettelse af slåfejl, kan ske uden varsel. Bruger du Logi AI, efter en ændring er trådt i kraft, accepterer du den.

## 14. Kontakt

**legal@logicnodes.ai**; DPO: dpo@logicnodes.ai. Vi sigter mod at svare på privatlivsspørgsmål inden for 5 arbejdsdage (rettighedsanmodninger: [afsnit 10](#your-rights)).

LogicNodes ApS  
Sletvej 2D  
8310 Tranbjerg  
Danmark  
CVR: DK45318362

---

## Ændringslog

| Dato | Afsnit |
|---|---|
| 2026-12-03 | Fuld omskrivning; omstruktureret. |
