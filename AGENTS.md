# oriz-auth-app

Central sign-in hub for the oriz.in sites. It is a static Astro 6 site that
loads the Clerk browser SDK (`@clerk/clerk-js` v6 plus the `@clerk/ui` bundle).
Live at <https://account.oriz.in> and <https://auth.oriz.in> on Cloudflare Pages
(project `oriz-auth-app`).

Other sites send users to `/sign-in?return=<url>`. After sign-in, the browser
goes back to `<url>`, but only if `src/lib/return-url.ts` allows it.

## Commands

Node 22.12 or newer. CI uses `npm install --legacy-peer-deps`.

| Job | Command |
| --- | --- |
| Install | `npm ci --legacy-peer-deps` |
| Dev server | `npm run dev` |
| Build | `npm run build` (static output in `dist/`) |
| Typecheck | `npm run typecheck` (`astro check`) |
| Deploy (manual) | `npm run deploy:pages` (wrangler) |

There is no test suite and no lint script.

Healthy build output (ends with):

```text
[build] 4 page(s) built in 14.01s
[build] Complete!
```

Healthy typecheck output (target):

```text
Result (9 files):
- 0 errors
- 0 warnings
- 0 hints
```

Known state (2026-12-10): `astro check` reports 4 errors (ts2345,
`HTMLElement` passed where Clerk mount calls want `HTMLDivElement`) in
`src/lib/clerk.ts:132,134,136` and `src/pages/account.astro:28`. The build
still passes. Fix with a guard or a typed `getElementById` result, not a cast.

## Deploy

Pushing to `main` runs `.github/workflows/deploy.yml`: install, build, then
`wrangler pages deploy dist --project-name=oriz-auth-app --branch=main`.
It needs the `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` repo secrets.

## Constraints

- Public repo under MIT. Commit no secrets, no work emails, no local user paths.
- Only `PUBLIC_CLERK_PUBLISHABLE_KEY` (a `pk_live_` key) is used. It is safe
  in the browser. Never add the Clerk secret key (`sk_...`); this is a static
  frontend.
- `.env` is git-ignored. `.env.enc` is sops + age encrypted; keep it that way.
- Every redirect target must pass `safeReturnUrl()` in `src/lib/return-url.ts`.
  Allowed: `https://oriz.in`, `https://*.oriz.in`, and `http://localhost` or
  `http://127.0.0.1` on any port. Anything else falls back to `https://oriz.in`.
- Pages are `noindex`.
- Conventional commits. Work on `main`; branches only for PRs.

## Knowledge

Durable notes live in `okf/` (OKF v0.3). Start at `okf/index.md`.
