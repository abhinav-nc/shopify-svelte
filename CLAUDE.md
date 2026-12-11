# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A Shopify app template: a SvelteKit port of the official [`Shopify/shopify-app-template-react-router`](https://github.com/Shopify/shopify-app-template-react-router), the template `shopify app init` uses. React Router becomes SvelteKit. Everything else follows the official template and Shopify docs.

Required choices:

- Strictly TypeScript.
- Containerised: Dockerfile and Docker Compose.
- Node 24 runtime with npm, built with `@sveltejs/adapter-node`. Not Bun.
- Drizzle instead of Prisma, PostgreSQL instead of SQLite.
- Authentication is Shopify's own (session tokens). Better Auth was dropped.

## Rules for Shopify work

- Check Shopify docs through the Shopify AI Toolkit (the `shopify-plugin:shopify` skill) before writing Shopify code, and validate generated GraphQL and Polaris code with it. Don't rely on memory for API versions, fields or component names.
- Read the matching file in the official template before porting a feature, and keep its behaviour and conventions. Deviate only where SvelteKit requires it.

## Current state

Update or delete this section, and other "not yet" notes, as porting lands.

The code is still the `sv create` starter plus Drizzle and Vitest. There is no Shopify code, Dockerfile, `shopify.app.toml` or `shopify.web.toml` yet; `compose.yaml` only runs Postgres. `src/lib/vitest-examples/` and the `task` table are starter examples.

## Commands

```sh
npm run dev            # Vite dev server (not yet `shopify app dev`)
npm run build          # production build into build/
npm start              # run that build with Node (reads PORT; does not load .env)
npm run check          # svelte-check type check
npm run lint           # Prettier check and ESLint (type-aware)
npm run format         # Prettier write

npm test                                              # all tests once
npm run test:unit                                     # watch mode
npx vitest --run src/lib/vitest-examples/greet.spec.ts  # one file
npx vitest --run -t "returns a greeting"              # one test by name
npx vitest --run --project server                     # or: client

npm run db:start       # Postgres in Docker, stays in the foreground
npm run db:push        # push schema (db:generate / db:migrate for migrations)
npm run db:studio
```

Vitest has two projects: `client` runs `*.svelte.{test,spec}.ts` in headless Chromium (`npx playwright install chromium` first), and `server` runs the other specs in Node. Tests without an assertion fail.

Environment: copy `.env.example` to `.env`.

## Architecture

This is SvelteKit 3, which differs from older SvelteKit:

- Environment variables are declared in `src/env.ts` (`defineEnvVars`) and imported from `$app/env/private`. A new variable, including each Shopify one, must be added there.
- The library alias is `#lib/...` (`package.json` `imports`), with file extensions. SvelteKit 3 removed `$lib`.
- SvelteKit and adapter settings are passed to the `sveltekit()` plugin in `vite.config.ts`; there is no `svelte.config.js`. Runes mode is forced.

`adapter-node` bundles `devDependencies` into the build and leaves `dependencies` external. Every package is currently a dev dependency. Anything that must be installed at runtime goes in `dependencies`, and the build stage needs the full install, so the template's single-stage `npm ci --omit=dev` Dockerfile can't be copied as is. The template migrates the database at container start; whatever does that here (`drizzle-kit` or the `drizzle-orm` migrator) must be present in the runtime image.

There is no `src/hooks.server.ts` yet. `src/lib/server/db/schema.ts` is the Drizzle schema root.

## Porting from the React Router template

- **No official SvelteKit library exists.** `@shopify/shopify-app-react-router` depends on React Router, so build the server layer on `@shopify/shopify-api` and reproduce what that package provides: `authenticate.admin` and `authenticate.webhook`, token exchange with expiring offline tokens and `login`.
- **Thrown responses:** the React Router package throws `Response`s (re-auth redirects, the bounce page, retry headers) and `boundary` passes them through. SvelteKit turns a `Response` thrown from a `load` or action into a 500, and `handle` never sees it. Design `authenticate` so these reach the client with status and headers intact.
- **Document headers:** what `addDocumentResponseHeaders` does in `app/entry.server.tsx` (iframe CSP) belongs in `src/hooks.server.ts`.
- **Dev server:** `shopify app dev` serves through a tunnel and starts the app from `shopify.web.toml`. Port the template's `shopify.web.toml.liquid` (running Drizzle migrations instead of Prisma's) and its `vite.config.ts` server settings (`HOST` to `SHOPIFY_APP_URL`, `allowedHosts`, `PORT`, HMR over `wss`).
- **Sessions:** use `DrizzleSessionStoragePostgres` from `@shopify/shopify-app-session-storage-drizzle`. Take the table columns from the package's `src/schemas/postgres.schema.ts`, not its README, which omits the refresh-token columns that expiring offline tokens need.
- **UI:** use Polaris web components (`<s-page>` and so on) and the App Bridge script directly; the React wrappers (`AppProvider`, `useAppBridge`) don't carry over.
- **Routes:** keep the template's URLs (`/app`, `/auth/...`, `/auth/login`, `/webhooks/...`), because `shopify.app.toml` points at them. Webhooks become `+server.ts` handlers.
- **Auth per request:** authenticate in every server `load`, action and endpoint, as the template does. A layout `load` does not protect child loads or actions.

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues on `abhinav-nc/shopify-svelte` (public), using `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
