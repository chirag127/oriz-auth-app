---
type: Architecture
description: How the static Astro shell loads Clerk, mounts the sign-in UI and guards return URLs.
tags: [architecture, clerk, astro, auth, sso]
generated: { by: claude-code, at: 2026-12-10 }
sources:
  - id: clerk-ts
    resource: src/lib/clerk.ts
    title: Clerk loader and mount helpers
  - id: return-url
    resource: src/lib/return-url.ts
    title: Open-redirect guard
  - id: astro-config
    resource: astro.config.mjs
    title: Astro config
---

# Architecture

## Shape

- Astro 6 with `output: "static"` and `site: "https://account.oriz.in"`[^astro-config].
- No UI framework. Each page has an inline client `<script>` that imports
  helpers from `src/lib/`.
- `src/layouts/AuthShell.astro` is the shared two-column layout. It renders
  `#clerk-mount` and a `#clerk-status` live region.
- Hosted on Cloudflare Pages, project `oriz-auth-app`.

## Pages

| Route | Behavior |
| --- | --- |
| `/` | Loads Clerk, then redirects to `/account` or `/sign-in`, keeping the query string. |
| `/sign-in` | `bootstrapClerk("sign-in")` mounts Clerk SignIn. |
| `/sign-up` | `bootstrapClerk("sign-up")` mounts Clerk SignUp. |
| `/account` | Mounts UserButton; if signed out, goes to `/sign-in?return=...`. |

## Clerk loading

- The Frontend API host is decoded from the publishable key (base64 after
  `pk_live_` or `pk_test_`, trailing `$` removed)[^clerk-ts].
- Two CDN scripts load from that host: `@clerk/clerk-js@6` core and the
  separate `@clerk/ui@1` bundle. The UI bundle sets
  `window.__internal_ClerkUICtor`.
- `loadOptions()` passes that constructor to `clerk.load({ ui: { ClerkUI } })`.
  Without it, the mount calls throw "Clerk was not loaded with Ui components".
- If a user is already signed in on a sign-in or sign-up page, the page
  redirects to the return URL at once.

## Return-URL guard

`safeReturnUrl()`[^return-url] allows only:

- `https:` on `oriz.in` or any host ending in `.oriz.in`;
- `http:` on `localhost` or `127.0.0.1`, any port.

Anything else, including parse errors, returns `https://oriz.in`.

[^clerk-ts]: `src/lib/clerk.ts`
[^return-url]: `src/lib/return-url.ts`
[^astro-config]: `astro.config.mjs`
