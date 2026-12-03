---
layout: legal
title: Cookie Notice
lang: en
lang_equivalent: /da/cookie-notice
last_updated: 2026-12-02
---

# Cookie Notice

<p class="last-updated">Last Updated: {{ page.last_updated | date: "%B %-d, %Y" }}</p>

This notice covers **Logi AI** at **app.logicnodes.ai**, and what Logi AI itself stores in the browser on the apps that Customers build on it (Section 2.3). The website logiai.dk is not covered; see the notice there.

**Accepting the Terms.** Accepting our [Terms](/en/terms/) also accepts the cookies, browser storage and measurement described in this notice.

## 1. What Is a Cookie?

A cookie is a small text file that a website stores on your device. The same rules apply to your browser's local and session storage, so this notice covers both.

## 2. Cookies We Use

### 2.1 Cookies on app.logicnodes.ai

App.logicnodes.ai sets only the following first-party cookies. The sign-in cookies are placed by Supabase Authentication, which we use to manage sessions; the others are set by Logi AI itself.

| Cookie name | Type | Purpose | Duration |
|---|---|---|---|
| `sb-[ref]-auth-token` (may be split into `.0`, `.1`, …) | Strictly necessary | Keeps you signed in. It holds your sign-in session (an access token and a refresh token, which identify your account). Without it you cannot stay signed in. | Until you sign out; the session ends after 30 days without use, the cookie after 400 days |
| `sb-[ref]-auth-token-code-verifier` | Strictly necessary | Stores the PKCE code verifier used while you sign in with Google, Microsoft or Apple. This one-time security value protects against interception of the sign-in code. | Deleted when sign-in finishes (set with a 400-day expiry) |
| `NEXT_LOCALE` | Strictly necessary (your choice of language) | Remembers the interface language you chose, so pages open in your language | 1 year |
| `theme` | Strictly necessary (your choice of look) | Remembers the light, dark or system theme you chose, so the page is drawn correctly from the first moment | 1 year |
| `motion` | Strictly necessary (your choice of look) | Remembers that you chose reduced motion; removed when you turn it off | 1 year |
| `TZ` | Functional (set automatically) | Your browser's time zone, so that times are shown correctly. The app sets it on its own, not because you chose something. | 1 year |
| `recent_organizations` | Functional (organization switcher) | Your user ID and the organizations you used most recently, so the organization switcher can list them first. It holds your user ID, which is personal data. | 1 year; deleted when you sign out |

No other cookies are set by the application, and none is set by a third party.

The sign-in cookies and the cookies that remember a choice you made (`NEXT_LOCALE`, `theme`, `motion`) are strictly necessary for a service you have explicitly asked for. Under the Danish cookie order (cookiebekendtgørelsen § 4, stk. 1, nr. 2) and Article 5(3) of the EU ePrivacy Directive, such storage is exempt from both the consent requirement and the information requirement. `TZ` and `recent_organizations` are functional, and accepting the Terms accepts them. Where a cookie holds personal data, such as the account identity in the sign-in cookies or the user ID in `recent_organizations`, our [Privacy Policy](/en/privacy-policy/) also applies.

### 2.2 Browser Storage on app.logicnodes.ai

The app also keeps a few values in your browser's storage, never sent to anyone else:

- **Local storage:** `sidebar.choice`, whether the sidebar is open or closed.
- **Session storage:** during a support visit, the person being visited, for the staff member's browser tab only. Session storage is cleared when the tab closes.

### 2.3 Apps Built on Logi AI

Customers can build apps on Logi AI. They open at `<app>.logiusercontent.ai`, and public apps can also open on the Customer's own domain.

- **The Customer is responsible** for the cookie and privacy notice for its apps, including anything the app's own code stores in the browser.
- **What Logi AI itself stores there:** Logi AI's own code sets **no cookies** on these domains. In local storage it keeps the app's state (`ln.state.<key>`) and a viewer key; when the viewer key changes, the app's stored data is wiped. A public app's door keeps its proof of access in local storage (`apps.door.proof.<slug>`): a visitor credential, valid for 90 days, or the sign-in session of a person who signed in with an e-mail code. A few values pass between pages in session storage during sign-in. If you already have a `NEXT_LOCALE` language cookie, a public app's door reads it.
- Vercel Web Analytics and Speed Insights do not run on apps' domains. They do run on the Customer's own domains.

## 3. Analytics — Cookieless

We collect basic page-view and performance data to understand how the platform is used and to identify issues, with two tools from Vercel, our web host, on app.logicnodes.ai: **Vercel Web Analytics** (first-party page views) and **Vercel Speed Insights** (Core Web Vitals, measurements of page load performance). According to Vercel, neither tool sets cookies. The data is used only in aggregate, and Vercel is listed as our [sub-processor](/en/subprocessors/). Accepting the Terms accepts this measurement.

## 4. What We Do Not Use

No advertising, behavioural or cross-site tracking, no third-party cookies of any kind, and no tracking or analytics tools such as Google Analytics, Google Tag Manager, the Meta Pixel, the LinkedIn Insight Tag, Hotjar, Mixpanel or Segment.

## 5. Your Choices

**Strictly necessary cookies** cannot be disabled without breaking core functionality. If you delete or block the `sb-[ref]-auth-token` cookie, you will be signed out and will not be able to use the platform. If you delete the preference cookies, the app falls back to its defaults and sets them again from your settings. The browser storage in Section 2.2 is strictly necessary in the same way, so it needs no consent either.

You can manage cookies through your browser settings at any time.

## 6. Changes to This Notice

We update this notice when our cookie use changes, and the date at the top shows the last revision. Material changes are also announced in the app or by e-mail to each workspace's admins and billing contact.

## 7. Contact and Your Rights

Questions about this notice or our use of cookies: **kontakt@logicnodes.ai** (other contacts: [Support](/en/support/#contact)).

Your rights over personal data in cookies, and how to complain to Datatilsynet, are in our Privacy Policy: [Your rights](/en/privacy-policy/#your-rights) and [Complaints](/en/privacy-policy/#complaint).

---
