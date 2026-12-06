---
layout: legal
title: Cookiepolitik
lang: da
lang_equivalent: /en/cookie-notice
last_updated: 2026-12-07
---

# Cookiepolitik

<p class="last-updated">Senest opdateret: {{ page.last_updated | date: "%-d. %B %Y" }}</p>

Denne cookiepolitik gælder for **Logi AI** på **app.logicnodes.ai** og for det, Logi AI selv gemmer i browseren på apps, som Kunder bygger på platformen (afsnit 2.3). Webstedet logiai.dk har sin egen meddelelse.

**Accept af Vilkårene.** Når du accepterer vores [vilkår](/da/vilkaar/), accepterer du også de cookies, det browserlager og de målinger, der står i denne cookiepolitik.

## 1. Hvad er en cookie?

En cookie er en lille tekstfil, som et websted gemmer på din enhed. De samme regler gælder for browserens lokale lager (local storage) og sessionslager (session storage), så denne politik dækker begge.

## 2. Cookies vi anvender

### 2.1 Cookies på app.logicnodes.ai

App.logicnodes.ai sætter kun disse førstepartscookies. Supabase Authentication, der styrer vores sessioner, sætter login-cookies; Logi AI sætter de øvrige.

| Cookienavn | Type | Formål | Varighed |
|---|---|---|---|
| `sb-[ref]-auth-token` (kan være delt i `.0`, `.1`, …) | Strengt nødvendig | Holder dig logget ind (indeholder dine sessionstokens, som identificerer din konto) | Til du logger ud; sessionen udløber efter 30 dage uden brug, cookien efter 400 dage |
| `sb-[ref]-auth-token-code-verifier` | Strengt nødvendig | Beskytter login med Google, Microsoft eller Apple mod, at loginkoden opfanges (engangsværdi, PKCE) | Slettes, når login er gennemført (udløbstid 400 dage) |
| `NEXT_LOCALE` | Strengt nødvendig (dit valg) | Husker dit sprog | 1 år |
| `theme` | Strengt nødvendig (dit valg) | Husker dit tema (lyst, mørkt eller system) | 1 år |
| `TZ` | Funktionel (sættes automatisk) | Viser tidspunkter i din browsers tidszone | 1 år |
| `recent_organizations` | Funktionel | Viser dine seneste organisationer først, når du skifter organisation; indeholder dit bruger-ID (en personoplysning) | 1 år; slettes, når du logger ud |
| `logi_admin_consent` | Strengt nødvendig | Sættes af vores API, kun mens en Microsoft-administrator giver samtykke til en integration; knytter Microsofts svar til din anmodning og beskytter den mod forfalskning | 1 time |

Der sættes ingen andre cookies, hverken af appen eller af tredjeparter.

Login-cookies, `logi_admin_consent` og de cookies, der husker dine valg (`NEXT_LOCALE`, `theme`), er strengt nødvendige for en tjeneste, du udtrykkeligt har bedt om, og er derfor efter cookiebekendtgørelsens § 4, stk. 1, nr. 2 og artikel 5, stk. 3, i ePrivacy-direktivet undtaget fra både samtykkekravet og oplysningskravet. `TZ` og `recent_organizations` er funktionelle, og når du accepterer Vilkårene, accepterer du dem. Hvor en cookie indeholder personoplysninger (kontoens identitet i login-cookies, bruger-ID'et i `recent_organizations`), gælder vores [privatlivspolitik](/da/privatlivspolitik/) også.

### 2.2 Browserlager på app.logicnodes.ai

Appen gemmer også værdier i din browsers lager. Kun appen læser dem, og de sendes aldrig til andre:

- **Lokalt lager:** dine valg i appen (f.eks. sidepanelet, sorteringer og panelbredder) og dit tema; beskeder, du ikke har sendt endnu; meddelelser, du har lukket; en invitation, du er ved at acceptere; og, hvis du har sat flueben ved "Husk mig", din e-mailadresse til login-siden.
- **Sessionslager:** det, den aktuelle fane har brug for, f.eks. dens login i hver organisation, den organisation og side, den var på, et login-, opsætnings- eller tilmeldingslink eller en kode, der er i gang, og under et supportbesøg den person, der besøges (kun i medarbejderens fane); ryddes, når fanen lukkes.

Når du logger ud, slettes alt undtagen dine valg i appen og en husket e-mailadresse.

### 2.3 Apps bygget på Logi AI

Kunders apps åbner på `<app>.logiusercontent.ai`; offentlige apps kan også åbne på Kundens eget domæne.

- **Kunden er ansvarlig** for cookie- og privatlivsmeddelelsen for sine apps, herunder alt, hvad appens egen kode gemmer.
- **Det, Logi AI selv gemmer dér:** **ingen cookies**. I det lokale lager: appens tilstand (`ln.state.<key>`) og en seernøgle (når den skifter, slettes appens gemte data); en offentlig apps adgangsbevis (`apps.door.proof.<slug>`): et besøgsbevis, der gælder i 90 dage, eller sessionen for en person, der er logget ind med en e-mailkode; og indgangens login-session (`logi.door.<key>`). I sessionslageret: nogle få værdier, der overføres mellem sider under login, og en engangsværdi til sikkerhed for appens ramme (`ln.shell.nonce`). En offentlig apps indgang læser en eksisterende `NEXT_LOCALE`-cookie.
- Vercel Web Analytics og Speed Insights kører på Kundens egne domæner, ikke på apps' domæner.

## 3. Analyse — uden cookies

For at forstå brugen af platformen og finde fejl måler vi sidevisninger og sideindlæsningens ydeevne på app.logicnodes.ai med **Vercel Web Analytics** (førstepart) og **Vercel Speed Insights** (Core Web Vitals) fra Vercel, vores webhost og [underdatabehandler](/da/underbehandlere/). Ifølge Vercel sætter ingen af dem cookies. Dataene bruges kun samlet. Når du accepterer Vilkårene, accepterer du disse målinger.

## 4. Hvad vi ikke anvender

Ingen reklame-, adfærds- eller tværgående sporing, ingen tredjepartscookies og ingen sporings- eller analyseværktøjer som Google Analytics eller Meta Pixel.

## 5. Dine valgmuligheder

**Strengt nødvendige cookies** kan ikke slås fra, uden at platformen holder op med at virke: uden `sb-[ref]-auth-token` bliver du logget ud og kan ikke bruge den. Slettede præferencecookies sættes igen ud fra dine indstillinger. Browserlageret i afsnit 2.2 er strengt nødvendigt på samme måde og kræver derfor heller ikke samtykke.

Du kan til enhver tid administrere cookies i dine browserindstillinger.

## 6. Ændringer i denne cookiepolitik

Vi opdaterer cookiepolitikken, når vores brug af cookies ændrer sig; datoen øverst viser den seneste revision. Væsentlige ændringer meddeles desuden i appen eller pr. e-mail til hvert workspaces admins og faktureringskontakt.

## 7. Kontakt og dine rettigheder

Spørgsmål: **kontakt@logicnodes.ai** (øvrige kontakter: [Support](/da/support/#contact)).

Dine rettigheder over personoplysninger i cookies, og hvordan du klager til Datatilsynet: privatlivspolitikken, [Dine rettigheder](/da/privatlivspolitik/#your-rights) og [Klage](/da/privatlivspolitik/#complaint).

---
