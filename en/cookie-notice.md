---
layout: legal
title: Cookie Notice
lang: en
lang_equivalent: /da/cookie-notice
last_updated: 2026-12-07
---

# Cookie Notice

<p class="last-updated">Last Updated: {{ page.last_updated | date: "%B %-d, %Y" }}</p>

This notice covers **Logi AI** at **app.logicnodes.ai**, and what Logi AI itself stores in the browser on apps Customers build on it (Section 2.3). The website logiai.dk has its own notice.

**Accepting the Terms.** Accepting our [Terms](/en/terms/) also accepts the cookies, browser storage and measurement in this notice.

## 1. What Is a Cookie?

A cookie is a small text file a website stores on your device. The same rules apply to your browser's local and session storage, so this notice covers both.

## 2. Cookies We Use

### 2.1 Cookies on app.logicnodes.ai

App.logicnodes.ai sets only these first-party cookies. Supabase Authentication, which manages our sessions, sets the sign-in cookies; Logi AI sets the others.

| Cookie name | Type | Purpose | Duration |
|---|---|---|---|
| `sb-[ref]-auth-token` (may be split into `.0`, `.1`, …) | Strictly necessary | Keeps you signed in (holds your session tokens, which identify your account) | Until you sign out; the session ends after 30 days unused, the cookie after 400 days |
| `sb-[ref]-auth-token-code-verifier` | Strictly necessary | Protects sign-in with Google, Microsoft or Apple against interception of the sign-in code (one-time PKCE value) | Deleted when sign-in finishes (400-day expiry) |
| `NEXT_LOCALE` | Strictly necessary (your choice) | Remembers your language | 1 year |
| `theme` | Strictly necessary (your choice) | Remembers your theme (light, dark or system) | 1 year |
| `TZ` | Functional (set automatically) | Shows times in your browser's time zone | 1 year |
| `recent_organizations` | Functional | Lists your recent organizations first in the organization switcher; holds your user ID (personal data) | 1 year; deleted when you sign out |
| `logi_admin_consent` | Strictly necessary | Set by our API only while a Microsoft administrator grants consent for an integration; ties Microsoft's answer to your request and protects it against forgery | 1 hour |

No other cookies are set, by the app or by any third party.

The sign-in cookies, `logi_admin_consent` and the cookies that remember your choices (`NEXT_LOCALE`, `theme`) are strictly necessary for a service you have explicitly asked for, so under cookiebekendtgørelsen § 4, stk. 1, nr. 2 and Article 5(3) of the ePrivacy Directive they are exempt from both the consent and the information requirement. `TZ` and `recent_organizations` are functional, and accepting the Terms accepts them. Where a cookie holds personal data (the account identity in the sign-in cookies, the user ID in `recent_organizations`), our [Privacy Policy](/en/privacy-policy/) also applies.

### 2.2 Browser Storage on app.logicnodes.ai

The app also keeps values in your browser's storage. Only the app reads them, and they are never sent to anyone else:

- **Local storage:** your choices in the app (such as the sidebar, sort orders and panel widths) and theme; unsent message drafts; dismissed announcements; an invitation you are accepting; and, if you ticked "Remember me", your e-mail address for the sign-in page.
- **Session storage:** what the current tab needs, such as its sign-in to each organization, the organization and page it was on, a sign-in, setup or signup link or code in progress and, during a support visit, the person being visited (in the staff member's tab only); cleared when the tab closes.

Signing out deletes everything except your choices in the app and a remembered e-mail address.

### 2.3 Apps Built on Logi AI

Customer apps open at `<app>.logiusercontent.ai`; public apps can also open on the Customer's own domain.

- **The Customer is responsible** for the cookie and privacy notice for its apps, including anything the app's own code stores.
- **What Logi AI itself stores there:** **no cookies**. In local storage: the app's state (`ln.state.<key>`) and a viewer key (when it changes, the app's stored data is wiped); a public app's proof of access (`apps.door.proof.<slug>`): a visitor credential valid for 90 days, or the session of a person who signed in with an e-mail code; and the door's sign-in session (`logi.door.<key>`). In session storage: a few values passed between pages during sign-in, and a one-time security value of the app's frame (`ln.shell.nonce`). A public app's door reads an existing `NEXT_LOCALE` cookie.
- Vercel Web Analytics and Speed Insights run on the Customer's own domains, not on apps' domains.

## 3. Analytics — Cookieless

To understand use of the platform and find issues, we measure page views and page-load performance on app.logicnodes.ai with **Vercel Web Analytics** (first-party) and **Vercel Speed Insights** (Core Web Vitals), from Vercel, our web host and [sub-processor](/en/subprocessors/). According to Vercel, neither sets cookies. The data is used only in aggregate. Accepting the Terms accepts this measurement.

## 4. What We Do Not Use

No advertising, behavioural or cross-site tracking, no third-party cookies, and no tracking or analytics tools such as Google Analytics or the Meta Pixel.

## 5. Your Choices

**Strictly necessary cookies** cannot be disabled without breaking the platform: without `sb-[ref]-auth-token` you are signed out and cannot use it. Deleted preference cookies are set again from your settings. The browser storage in Section 2.2 is strictly necessary in the same way, so it needs no consent either.

You can manage cookies in your browser settings at any time.

## 6. Changes to This Notice

We update this notice when our cookie use changes; the date at the top shows the last revision. Material changes are also announced in the app or by e-mail to each workspace's admins and billing contact.

## 7. Contact and Your Rights

Questions: **kontakt@logicnodes.ai** (other contacts: [Support](/en/support/#contact)).

Your rights over personal data in cookies, and how to complain to Datatilsynet: Privacy Policy, [Your rights](/en/privacy-policy/#your-rights) and [Complaints](/en/privacy-policy/#complaint).

---
