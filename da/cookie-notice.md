---
layout: legal
title: Cookiepolitik
lang: da
lang_equivalent: /en/cookie-notice
last_updated: 2026-12-02
---

# Cookiepolitik

<p class="last-updated">Senest opdateret: {{ page.last_updated | date: "%-d. %B %Y" }}</p>

Denne cookiepolitik gælder for **Logi AI** på **app.logicnodes.ai** og for det, Logi AI selv gemmer i browseren på de apps, som Kunder bygger på platformen (afsnit 2.3). Webstedet logiai.dk er ikke omfattet; se meddelelsen dér.

**Accept af Vilkårene.** Når du accepterer vores [vilkår](/da/vilkaar/), accepterer du også de cookies, det browserlager og de målinger, der er beskrevet i denne cookiepolitik.

## 1. Hvad er en cookie?

En cookie er en lille tekstfil, som et websted gemmer på din enhed. De samme regler gælder for browserens lokale lager (local storage) og sessionslager (session storage), så denne politik dækker begge.

## 2. Cookies vi anvender

### 2.1 Cookies på app.logicnodes.ai

App.logicnodes.ai sætter udelukkende følgende førstepartscookies. Login-cookies placeres af Supabase Authentication, som vi anvender til sessionsstyring; de øvrige sættes af Logi AI selv.

| Cookienavn | Type | Formål | Varighed |
|---|---|---|---|
| `sb-[ref]-auth-token` (kan være delt i `.0`, `.1`, …) | Strengt nødvendig | Holder dig logget ind. Den indeholder din login-session (et adgangstoken og et opdateringstoken, som identificerer din konto). Uden den kan du ikke forblive logget ind. | Til du logger ud; sessionen udløber efter 30 dage uden brug, cookien efter 400 dage |
| `sb-[ref]-auth-token-code-verifier` | Strengt nødvendig | Gemmer PKCE-kodeverifikatoren, mens du logger ind med Google, Microsoft eller Apple. Denne engangsværdi beskytter mod, at loginkoden opfanges. | Kun under login (sat med en udløbstid på 400 dage; slettes, når login er gennemført) |
| `NEXT_LOCALE` | Strengt nødvendig (dit valg af sprog) | Husker det sprog, du har valgt til brugerfladen, så siderne åbner på dit sprog | 1 år |
| `theme` | Strengt nødvendig (dit valg af udseende) | Husker det lyse, mørke eller systemtema, du har valgt, så siden vises korrekt fra første øjeblik | 1 år |
| `motion` | Strengt nødvendig (dit valg af udseende) | Husker, at du har valgt reduceret bevægelse; fjernes, når du slår det fra | 1 år |
| `TZ` | Funktionel (sættes automatisk) | Din browsers tidszone, så tidspunkter vises korrekt. Appen sætter den selv, ikke fordi du har valgt noget. | 1 år |
| `recent_organizations` | Funktionel (skift af organisation) | Dit bruger-ID og de organisationer, du senest har brugt, så de vises først, når du skifter organisation. Den indeholder dit bruger-ID, som er en personoplysning. | 1 år; slettes, når du logger ud |

Der sættes ingen andre cookies af applikationen, og ingen sættes af tredjeparter.

Login-cookies og de cookies, der husker et valg, du har truffet (`NEXT_LOCALE`, `theme`, `motion`), er strengt nødvendige for en tjeneste, du udtrykkeligt har bedt om. Efter cookiebekendtgørelsens § 4, stk. 1, nr. 2 og artikel 5, stk. 3, i EU's ePrivacy-direktiv er en sådan lagring undtaget fra både samtykkekravet og oplysningskravet. `TZ` og `recent_organizations` er funktionelle, og når du accepterer Vilkårene, accepterer du dem. Hvor en cookie indeholder personoplysninger, f.eks. kontoens identitet i login-cookies eller bruger-ID'et i `recent_organizations`, gælder vores [privatlivspolitik](/da/privatlivspolitik/) også.

### 2.2 Browserlager på app.logicnodes.ai

Appen gemmer også nogle få værdier i din browsers lager, som aldrig sendes til andre:

- **Lokalt lager:** `sidebar.choice`, om sidepanelet er åbent eller lukket.
- **Sessionslager:** under et supportbesøg gemmes, hvilken person der besøges, kun i medarbejderens browserfane. Sessionslageret ryddes, når fanen lukkes.

### 2.3 Apps bygget på Logi AI

Kunder kan bygge apps på Logi AI. De åbner på `<app>.logiusercontent.ai`, og offentlige apps kan også åbne på Kundens eget domæne.

- **Kunden er ansvarlig** for cookie- og privatlivsmeddelelsen for sine apps, herunder alt det, appens egen kode gemmer i browseren.
- **Det, Logi AI selv gemmer dér:** Logi AI's egen kode sætter **ingen cookies** på disse domæner. I det lokale lager gemmer den appens tilstand (`ln.state.<key>`) og en seernøgle; når seernøglen skifter, slettes appens gemte data. En offentlig apps indgang gemmer sit adgangsbevis i det lokale lager (`apps.door.proof.<slug>`): et besøgsbevis, der gælder i 90 dage, eller login-sessionen for en person, der er logget ind med en e-mailkode. Nogle få værdier overføres mellem sider i sessionslageret under login. Har du allerede en `NEXT_LOCALE`-sprogcookie, læser en offentlig apps indgang den.
- Vercel Web Analytics og Speed Insights kører ikke på apps' domæner. De kører på Kundens egne domæner.

## 3. Analyse — uden cookies

Vi indsamler grundlæggende sidevisnings- og ydeevnedata for at forstå, hvordan platformen anvendes, og for at identificere fejl, med to værktøjer fra Vercel, vores webhost, på app.logicnodes.ai: **Vercel Web Analytics** (førstepartsanalyse af sidevisninger) og **Vercel Speed Insights** (Core Web Vitals, målinger af sideindlæsningens ydeevne). Ifølge Vercel sætter ingen af værktøjerne cookies. Dataene bruges kun samlet, og Vercel står på vores liste over [underdatabehandlere](/da/underbehandlere/). Når du accepterer Vilkårene, accepterer du også disse målinger.

## 4. Hvad vi ikke anvender

Ingen reklame-, adfærds- eller tværgående sporing, ingen tredjepartscookies overhovedet og ingen sporings- eller analyseværktøjer som Google Analytics, Google Tag Manager, Meta Pixel, LinkedIn Insight Tag, Hotjar, Mixpanel eller Segment.

## 5. Dine valgmuligheder

**Strengt nødvendige cookies** kan ikke deaktiveres uden at ødelægge platformens kernefunktionalitet. Hvis du sletter eller blokerer `sb-[ref]-auth-token`-cookien, vil du blive logget ud og ikke kunne anvende platformen. Sletter du præferencecookies, bruger appen sine standardvalg og sætter dem igen ud fra dine indstillinger. Browserlageret i afsnit 2.2 er strengt nødvendigt på samme måde og kræver derfor heller ikke samtykke.

Du kan til enhver tid administrere cookies via dine browserindstillinger.

## 6. Ændringer i denne cookiepolitik

Vi opdaterer denne cookiepolitik, når vores brug af cookies ændrer sig, og datoen øverst viser den seneste revision. Væsentlige ændringer meddeles desuden i appen eller pr. e-mail til hvert workspaces admins og faktureringskontakt.

## 7. Kontakt og dine rettigheder

Spørgsmål til denne cookiepolitik eller vores brug af cookies: **kontakt@logicnodes.ai** (øvrige kontakter: [Support](/da/support/#contact)).

Dine rettigheder over personoplysninger i cookies, og hvordan du klager til Datatilsynet, står i vores privatlivspolitik: [Dine rettigheder](/da/privatlivspolitik/#your-rights) og [Klage](/da/privatlivspolitik/#complaint).

---
