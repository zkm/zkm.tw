# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Zach Schneider's personal portfolio site (zkm.tw): a single-page React app (Portfolio + collapsible Resume) plus a small Cloudflare Worker that backs an AI chat widget. Prerequisites: Node 24+, Yarn 4 (via Corepack).

## Commands

```bash
yarn dev              # Vite dev server
yarn build             # yarn clean, tsc -b (app + node configs), then vite build. Yarn 4 does not run pre/post hooks, so build does NOT run verify
yarn verify             # lint + format check + typecheck + test — run this before considering a change done
yarn typecheck:worker   # tsc over workers/chat (needs `yarn install` inside workers/chat; run in CI)
yarn fix                # biome check --write (lint + format; Biome, not ESLint/Prettier — config in biome.json; husky runs `yarn lint` on commit). Biome's YAML and Markdown formatters are off in biome.json: `--write` rewrote those files even though the read-only check passed
yarn test               # vitest run (single run)
yarn test:watch         # vitest watch mode
yarn test:coverage      # vitest with coverage (counts every file in src/, tested or not; config in vitest.config.ts)
```

Run a single test file: `yarn vitest run src/__tests__/Portfolio.test.tsx`
Run tests matching a name: `yarn vitest run -t "renders resume"`

Other scripts of note: `yarn health` / `health:full` / `health:report` (scripts/*.js), `yarn deps:check` / `deps:audit`.

Docker (`docker-compose.yml`, multi-stage `Dockerfile`) is a local convenience, not the production path: `yarn docker:dev` runs Vite with HMR on `:5173`/`:24678`; `yarn docker:prod` builds and serves `dist/` via nginx (Chainguard image + `nginx.conf`) on `:8082`. Actual production is DigitalOcean App Platform in static-site mode — the nginx/Docker prod target does not reflect prod headers/routing. Production security headers come from a Cloudflare response-header rule (see [docs/deploy.md](docs/deploy.md#response-headers)).

### Chat worker (`workers/chat/`)

This is a separate Yarn project (its own `package.json`/lockfile), not part of the root workspace.

```bash
cd workers/chat
yarn wrangler dev       # local worker on :8787
yarn wrangler deploy    # deploy to Cloudflare
```

The root `vite dev` server proxies `/api` to `http://localhost:8787` (see `vite.config.ts`), so run `wrangler dev` alongside `yarn dev` to exercise the chat widget locally. Secrets (`ANTHROPIC_API_KEY`) are set via `wrangler secret put` and are not present in the repo (`.dev.vars.example` shows the shape).

## Architecture

- **Entry**: `src/main.tsx` → `App.tsx` → `Portfolio.tsx`. `Resume.tsx` is lazy-loaded (`React.lazy`) and shown inside `Portfolio` as a collapsible/modal section, not a separate route — there is no router.
- **Data-driven content**: profile and resume content live in `public/data/profile.json` and `public/data/resume.json`, fetched at runtime by `src/hooks/useProfileData.ts` and `src/hooks/useResumeData.ts`. To change site copy/experience/skills, edit those JSON files rather than the components. Full field-by-field schema and which component/hook/worker reads what: [docs/data-schema.md](docs/data-schema.md).
- **Styling**: Tailwind CSS v4 utility classes directly in JSX (`@import 'tailwindcss'` in `src/index.css`, config via `@tailwindcss/postcss`). `src/theme/ThemeContext.tsx`, `src/assets/styles/GlobalStyles.tsx`, and `src/data/links.tsx` are currently empty stub files (`styled-components`/`styled-system` were removed as unused) — don't assume they're wired up.
- **Chat worker** (currently unused): the frontend widget (`Chatbot.tsx`) was removed and nothing in the site calls `/api/chat`. The Worker at `workers/chat/src/index.ts` remains in the repo, but `wrangler.toml` has no routes and sets `workers_dev = false` and `preview_urls = false`, so it has no public URL; in dev `/api` is proxied to local `wrangler dev`. Removing a route from `wrangler.toml` does not unroute a deployed Worker (wrangler only publishes routes when there is at least one), so the live route has to be deleted in the Cloudflare dashboard. Without `workers_dev = false`, a routeless deploy would expose the Worker on `workers.dev`. The Worker independently fetches `https://zkm.tw/data/profile.json` and `resume.json` to build the Claude system prompt (cached in Cloudflare Cache API for 1h), enforces a per-IP rate limit and a global daily budget via `CHAT_KV`, and calls the Anthropic Messages API (`claude-haiku-4-5`, capped at 300 output tokens). Treat the worker as the source of truth for chat behavior/limits — it's not just a passthrough. Exact limits, gating order, and prompt-construction details: [docs/chat-worker.md](docs/chat-worker.md).
- **Email/phone obfuscation**: contact info in `Portfolio.tsx` and `Resume.tsx` is stored reversed + base64-encoded (`decodeObfuscatedEmail`/equivalent) to deter scraping, decoded client-side with `atob`. If you regenerate an obfuscated value, keep the same "base64 then reverse the string" scheme both places it's duplicated (`Portfolio.tsx` and `Resume.tsx` each have their own copy).
- **Icons**: social icons are local SVG files under `src/components/icons/`, rendered as `<img>` (not inline SVG/React components) specifically to avoid `currentColor`/fill inheritance issues across browsers — see the comment in `Portfolio.tsx`. Non-social icons come from `lucide-react`.
- **Testing**: Vitest + `@testing-library/react`, jsdom environment (`vitest.config.ts`). `src/test-setup.ts` globally mocks `framer-motion` (strips motion props, renders plain tags) and `lucide-react` (renders `data-testid` stubs) — when adding a new lucide icon or animated component, check whether it needs a corresponding mock entry there for tests to pass.
- **TypeScript**: project-referenced tsconfig split into `tsconfig.app.json` (src), `tsconfig.node.json` (vite.config.ts), and `tsconfig.test.json` (extends app config, adds vitest types). `yarn build` type-checks both app and node configs before invoking `vite build`; `yarn typecheck` runs `tsc --noEmit` per config (app, node, test) because the root `tsconfig.json` is solution-style (`files: []`) and a bare `tsc --noEmit` checks nothing.

## Deployment

Pushing a `vX.Y.Z` tag on `master` deploys; merging to `master` alone does not. The tag must match `version` in `package.json`, so a release is: bump the version in a PR, merge, tag the merge commit. `.github/workflows/deploy.yml` runs `ci.yml` on the tag, saves a `dist/` tarball on a GitHub Release (pre-release until deployed), waits for approval on the `production` environment, force-pushes the `release` branch to the tag, and runs `doctl apps create-deployment --wait`, failing unless the deployment is `ACTIVE` on the tag's commit. Rollback: run the Deploy workflow by hand from an older tag. Full flow and the one-time setup (DO token, environment rules, app spec): [docs/deploy.md](docs/deploy.md).

zkm.tw is a DigitalOcean App Platform static site (`jellyfish-app`) that builds the `release` branch with `deploy_on_push: false`: Node buildpack, `yarn build`, serving `dist/`. App Platform can only build a branch tip, which is why the workflow moves `release` rather than deploying the tag directly; DO rebuilds the source, so the Release tarball is a record, not the served bytes. Only the workflow should move `release`. The buildpack honours `engines.node` and `packageManager` (Yarn 4) in `package.json`, so keep those accurate. A failed build leaves the previous deployment live.

Changing the app's branch through the app spec (rather than a push) redeploys the last commit DigitalOcean has on record for that branch, which can be very old: switching to `master` once redeployed a commit from August 2025. Make sure the branch is current before switching.

There is no `production` branch or `yarn deploy` script any more; both belonged to an older manual flow that pushed a built `dist/` to `production`.

`.github/workflows/ci.yml` (install → `yarn verify` → worker typecheck → `yarn build`) runs on push/PR to `master` and is the main correctness gate (its "Verify and Build" job is a required check on `master`).

`.github/workflows/coverage.yml` runs `yarn test:coverage` on every push to `master` and force-pushes a one-file orphan `badges` branch (`coverage.json`, a shields.io endpoint) that the README's coverage badge reads. Only that workflow should write to `badges`.
