---
type: Reference
description: Build, typecheck and deploy commands for oriz-auth-app, with observed output.
tags: [commands, build, ci, deploy]
generated: { by: claude-code, at: 2026-12-10 }
stale_after: 2027-06-10
sources:
  - id: pkg
    resource: package.json
    title: npm scripts
  - id: ci
    resource: .github/workflows/deploy.yml
    title: Deploy workflow
---

# Commands

From `package.json`[^pkg]. Node 22.12 or newer.

| Script | Runs |
| --- | --- |
| `npm run dev` | `astro dev` |
| `npm run build` | `astro build` to `dist/` |
| `npm run preview` | `astro preview` |
| `npm run typecheck` | `astro check` |
| `npm run deploy:pages` | `wrangler pages deploy dist --project-name=oriz-auth-app --branch=main --commit-dirty=true` |

Install with `npm ci --legacy-peer-deps` (CI uses `npm install --legacy-peer-deps`).
There is no test suite and no lint script.

## Observed on 2026-12-10

- `npm run build`: 4 pages built, ends with `[build] Complete!`.
- `npm run typecheck`: 4 errors, 0 warnings. All are ts2345 (`HTMLElement`
  not assignable to `HTMLDivElement`) at `src/lib/clerk.ts:132`, `:134`,
  `:136` and `src/pages/account.astro:28`. The build is not blocked.

## CI

`.github/workflows/deploy.yml`[^ci] runs on push to `main` and on manual
dispatch: Node 22, install, `npm run build`, then
`cloudflare/wrangler-action@v4` with `pages deploy dist`. Secrets:
`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`. CI does not run the typecheck.

[^pkg]: `package.json`
[^ci]: `.github/workflows/deploy.yml`
