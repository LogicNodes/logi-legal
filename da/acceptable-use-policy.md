---
layout: legal
title: Politik for Acceptabel Brug
lang: da
lang_equivalent: /en/acceptable-use-policy
last_updated: 2026-12-02
---

# Politik for acceptabel brug

<p class="last-updated">Senest opdateret: {{ page.last_updated | date: "%-d. %B %Y" }}</p>

---

## 1. Indledning

LogicNodes ApS ("LogicNodes", "vi", "os" eller "vores") stiller Logi AI til rådighed for virksomheder og de personer, de giver adgang til deres workspaces, til lovlige forretningsformål. Denne politik for acceptabel brug ("AUP") er en del af [Vilkår og Betingelser](/da/vilkaar/), og dens definerede begreber har den betydning, de har dér. Ved at bruge Logi AI accepterer du at overholde den; overtrædelser kan medføre suspension eller opsigelse af dit workspace efter Vilkårene.

---

## 2. Forbudte aktiviteter — sikkerhed

Du må ikke anvende platformen til at:

- Forsøge at opnå uautoriseret adgang til systemer, netværk, konti eller data, herunder enhver del af LogicNodes' infrastruktur eller tredjepartssystemer;
- Omgå, deaktivere eller på anden måde undergrave autentificeringsmekanismer, adgangskontroller eller sikkerhedsfunktioner i platformen eller tilsluttede tjenester;
- Planlægge, iværksætte eller facilitere overbelastningsangreb (DoS eller DDoS) eller andre cyberangreb mod systemer, netværk eller mål;
- Introducere, transmittere eller distribuere malware, ransomware, spyware, vira, orme eller anden skadelig kode;
- Udnytte sikkerhedssårbarheder i platformen eller tredjepartstjenester ud over påvisning på konceptniveau (proof-of-concept) foretaget i god tro via ansvarlige kanaler for sårbarhedsrapportering;
- Forsøge at jailbreake, omgå eller på anden måde underminere sikkerhedsforanstaltninger, indholdsfiltre eller driftsbegrænsninger i AI-modeller, der er tilgængelige via platformen;

---

## 3. Forbudte aktiviteter — indhold og output

Du må ikke anvende platformen til at generere, behandle, lagre eller distribuere indhold, der er ulovligt i henhold til gældende ret. Dette omfatter uden begrænsning indhold, der falder ind under de forbudte AI-praksisser i artikel 5 i forordning (EU) 2024/1689 (EU's AI-forordning), og indhold, der er strafbart i henhold til dansk eller EU-ret.

Følgende er af særlig relevans for Logi AI:

- Intimbilleder uden samtykke eller syntetiske medier (deepfakes), der fremstiller virkelige personer uden deres udtrykkelige samtykke;
- Indhold, der udgiver sig for at være en virkelig person eller organisation med henblik på at vildlede, bedrage eller manipulere, herunder i udgående kommunikation eller agentpersonaer;
- Indhold, der i stort omfang krænker tredjeparters intellektuelle ejendomsrettigheder via automatiseret generering eller distribution.

---

## 4. Forbudte aktiviteter — privatlivsbeskyttelse og data

Du må ikke anvende platformen til at:

- Behandle personoplysninger — herunder offentligt udstedte identifikationsnumre, helbredsoplysninger eller betalingskortdata — uden et lovligt grundlag i henhold til gældende databeskyttelseslovgivning, herunder GDPR (se afsnit 7 om følsomme oplysninger);
- Oprette biometriske profiler af enkeltpersoner uden den pågældendes udtrykkelige og informerede samtykke;
- Forbinde en bankkonto via Bank Connect, eller en anden konto, som organisationen ikke har ret til at læse eller betale fra, eller bruge en aktiveringskode, der er udstedt til en anden;
- Indsamle, høste eller udtrække data fra tredjepartssystemer eller -tjenester uden systemejers tilladelse og i overensstemmelse med den pågældende tjenestes brugsbetingelser.

---

## 5. Forbudte aktiviteter — platformens integritet

Du må ikke:

- Oprette flere konti eller organisationer med det formål at omgå brugsgrænser, kontoblokeringer eller andre platformsrestriktioner;
- Sælge eller på anden måde give tredjeparter direkte adgang til platformen — herunder ved at sælge individuelle konti, pladser eller logins i dit workspace til parter, der ikke er dine medarbejdere, konsulenter eller gæster, du arbejder sammen med. Du må gerne opbygge og sælge dit eget produkt eller din egen managed service, der delvist drives af Logi AI, også via apps, du bygger på Logi AI, forudsat at dine kunder kun bruger Logi AI via din tjeneste eller dine apps og ikke får pladser, konti eller anden direkte adgang til Logi AI;
- Proxye, tunnel eller re-eksponere platformens API eller grænseflader under et andet navn, brand eller produkt;
- Anvende platformen til at benchmarke, evaluere eller generere træningsdata til brug i udvikling eller forbedring af konkurrerende AI-produkter eller -tjenester;
- Skrabe, udtrække eller systematisk kopiere platformdata, brugerflader eller proprietært indhold i større omfang, herunder ved brug af automatiserede metoder;
- Generere, offentliggøre eller distribuere falske anmeldelser, anbefalinger, engagementsmetrikker eller andet indhold udformet til at vildlede om kvaliteten, funktionerne eller arten af et produkt eller en tjeneste.

Henvisning af potentielle kunder til Logi AI — herunder som forhandler eller under en anden henvisningsordning aftalt med LogicNodes — er tilladt. Hver henvist kunde har sit eget workspace og accepterer selv Vilkår og Betingelser. En forhandler optjener provision på det, de henviste workspaces betaler, efter sin aftale med LogicNodes, og ser navn, plantype og status for hvert henvist workspace, men aldrig dets forbrug eller indhold. At være forhandler giver ingen adgang til en henvist kundes workspace.

---

## 6. Højrisikoanvendelse — krav om menneskelig kontrol {#high-risk-use}

Logi AI må ikke anvendes som det **primære** automatiserede beslutningssystem — uden kvalificeret menneskelig kontrol — inden for følgende højrisikoområder:

- **Medicinske og kliniske beslutninger** — herunder diagnose, behandlingsanbefalinger, receptudstedelse eller triage af patienter;
- **Juridisk rådgivning til tredjeparter** — herunder automatiserede juridiske vurderinger, risikoanalyser eller dokumentgenerering, der er beregnet til at fungere som juridisk rådgivning over for en slutbruger;
- **Finansiel rådgivning til forbrugere** — herunder investeringsanbefalinger, egnetheds­vurderinger eller kreditbeslutninger. Denne begrænsning gælder ikke for betalingsbehandling, fakturering, udgiftskategorisering eller regnskabsautomatisering, hvor du fortsat er ansvarlig for at kontrollere de betalinger og betalingsanmodninger, Logi eller en agent forbereder eller sender, og for deres godkendelser og grænser ([Vilkår](/da/vilkaar/#bank-connect));
- **Styring af kritisk infrastruktur** — herunder drift, overvågning eller administration af el-net, vandbehandlingssystemer, transportnetværk eller beredskabstjenester.

Anvender du platformen inden for disse områder, er du eneansvarlig for at sikre, at der til enhver tid opretholdes relevant og kvalificeret menneskelig kontrol, og at din implementering opfylder alle gældende sektorspecifikke regulatoriske krav. LogicNodes giver ingen garanti for, at platformen er egnet eller tilstrækkelig til anvendelse inden for disse domæner.

---

## 7. Personoplysninger

Du er dataansvarlig for de personoplysninger, du bringer ind i platformen, og LogicNodes er din databehandler ([databehandleraftalen B.4](/da/databehandleraftale/#roles)). Du må kun have særlige kategorier af personoplysninger eller oplysninger om strafbare forhold (GDPR artikel 9 og 10) i organisationer med EU-behandling og må ikke sende dem med e-mail via Logi AI ([hvor behandlingen sker](/da/underbehandlere/#where-processing-happens), [databehandleraftalen B.6](/da/databehandleraftale/#sensitive-data)).

---

## 8. Håndhævelse

LogicNodes kan efter eget skøn:

- Undersøge enhver anvendelse af platformen, som vi har grund til at tro kan udgøre en overtrædelse af denne AUP;
- Anmode om, at du omgående afhjælper en formodet overtrædelse;
- Midlertidigt begrænse eller suspendere din adgang til platformen eller suspendere dit workspace under en undersøgelse;
- Fjerne et opslag på Marketplace, der overtræder denne AUP;
- Permanent opsige dit workspace, hvor en alvorlig eller gentagen overtrædelse er bekræftet;
- Anmelde formodet strafbar aktivitet til de relevante retshåndhævende myndigheder eller tilsynsmyndigheder.

Håndhævelsestiltag begrænser ikke øvrige rettigheder eller retsmidler, der er til rådighed for LogicNodes i henhold til Vilkår og Betingelser eller gældende lovgivning.

---

## 9. Indberetning af overtrædelser

Hvis du bliver bekendt med en potentiel overtrædelse af denne AUP — uanset om det er begået af en anden bruger eller en tredjepart — bedes du indberette det til os på [kontakt@logicnodes.ai](mailto:kontakt@logicnodes.ai). Indberetning i god tro vil ikke medføre negative konsekvenser for den indberettende part.

---

## 10. Ændringer til denne politik

Væsentlige ændringer af denne AUP varsles mindst **14 dage** i forvejen og træder i kraft, og workspacet kan lukkes, som beskrevet for Vilkårene i [Vilkår og Betingelser](/da/vilkaar/) §15. Vi viser desuden en fremtrædende meddelelse på vores hjemmeside.

---

## 11. Kontakt

[kontakt@logicnodes.ai](mailto:kontakt@logicnodes.ai) · LogicNodes ApS, Sletvej 2D, 8310 Tranbjerg, Danmark · CVR: DK45318362

---

