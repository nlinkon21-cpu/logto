# CLAUDE.md

Guidance for Claude Code (claude.ai/code) when working in this repository. See also `AGENTS.md` (root) for PR/changeset/dev-environment rules and `.agents/skills/` for on-demand dev workflows — both apply here too.

## What this is

**Logto** is an open-source identity and access management platform (OIDC provider + Management API + admin console + customizable sign-in experience), MPL-2.0 licensed, by Silverhand Inc. This repo is the full product: backend, frontends, DB schema, i18n, CLI, and ~55 connector packages.

## Monorepo layout

pnpm workspace monorepo (no turbo/nx — orchestration is plain `pnpm -r`). Workspaces per `pnpm-workspace.yaml`: `packages/*`, `packages/toolkit/*`, `packages/connectors/*` (excluding `connectors/templates`).

- **`packages/core`** — the backend (Koa + `oidc-provider`). Serves user API on port 3001 and admin/Management API on 3002. In production it also serves the built frontend apps (it depends on console/experience/etc. via `workspace:*`).
- **`packages/console`** — admin console SPA (React 18 + Vite).
- **`packages/experience`** — sign-in experience SPA (React + Vite).
- **`packages/account`** — account center SPA; **`packages/elements`** — Lit web components (`@logto/elements`).
- **`packages/schemas`** — DB source of truth: `tables/*.sql`, generated TS models, seeds, and `alterations/` (migrations).
- **`packages/phrases`** / **`packages/phrases-experience`** — i18n phrases as TypeScript, one dir per locale under `src/locales/` (`en` is the source language; console/core use `phrases`, experience uses `phrases-experience`).
- **`packages/cli`** — `logto` CLI (`db seed`, `db alt`/alterations, connector management, tenant ops).
- **`packages/connectors/connector-*`** — one package per SMS/email/social/SSO connector; `connectors/templates` holds the shared preset merged into each connector's `package.json`.
- **`packages/toolkit/{connector-kit,core-kit,language-kit}`** — published foundation kits.
- **`packages/shared`** — shared utils incl. env parsing (`GlobalValues`, where `isDevFeaturesEnabled` lives).
- **`packages/api`** — `@logto/api`: generated OpenAPI types + `openapi-fetch` Management API client.
- **`packages/integration-tests`** — Jest + Puppeteer suites (`api`, `experience`, `console`, `well-known`).
- Smaller: `demo-app`, `device-demo-app` (demo SPAs), `translate` (`logto-translate` i18n CLI), `tunnel` (cloud dev tunnel), `create` (`npm init @logto`), `app-insights`.

## Development commands

Prereqs (root `package.json` `engines` + CI): **Node `^22.14.0`**, **pnpm `^9 || ^10`** (CI uses pnpm 10; `preinstall` enforces pnpm via `only-allow`), **Postgres** (dev docs say ^14; AGENTS.md uses postgres:17). `rsync` is required by core's `copy:apidocs`. Note: `.github/CONTRIBUTING.md` still says Node ^18 — it is stale; trust `engines`.

```bash
pnpm i && pnpm prepack        # install + build workspace deps (prepack builds lib/ of every package)

# Database (set DB_URL, e.g. postgres://user:pass@localhost:5432/logto — .env at root works)
pnpm cli db seed              # first run on an empty database
pnpm alteration deploy        # = `logto db alt deploy`; deploy pending migrations (add `next` for unreleased ones)
pnpm cli connector link -p .  # link local connectors (optional in dev)

pnpm dev                      # prepack + watch-run everything (console :5002, experience :5001, core :3001/:3002)
pnpm start:dev                # same but skips the prepack step
pnpm dev:cloud                # dev with IS_CLOUD=1

pnpm ci:build                 # pnpm -r build
pnpm -r check                 # typecheck (tsc --noEmit); run `pnpm prepack` first or lib/ types are missing
pnpm ci:lint                  # ESLint across all packages
pnpm ci:stylelint             # Stylelint (SCSS packages)
pnpm ci:test                  # all unit tests in parallel (+ .scripts/compare-database.test.js)
pnpm test:integration [api|experience|console|well-known]   # Docker-based; default target is api

pnpm changeset                # add a changeset (run from root)
pnpm connectors <cmd>         # run a script across all connector packages
```

Per-package: `pnpm test`, `pnpm lint`, `pnpm check`, `pnpm build` inside the package dir.

## Architecture overview

- **core** (`packages/core/src`): `routes/` is the Management API + experience API (each route file often paired with a handwritten `*.openapi.json` for API docs); `routes-me/` is the admin-tenant `/me` API; `middleware/` holds `koa-*` middleware (auth, guard via zod, audit log, error handling, pagination, security headers…); `oidc/` wraps `oidc-provider`; `queries/` (slonik SQL) and `libraries/` (business logic) per entity; `tenants/` implements multi-tenancy (each tenant gets its own app/OIDC instance); `sso/`, `saml-application/`, `sentinel/` for enterprise SSO, SAML apps, and brute-force protection; `env-set/` bootstraps config from env + DB.
- **schemas**: edit `tables/*.sql`, then `pnpm build` in the package runs `generate.sh` to regenerate `src/db-entries/` (generated — never hand-edit; eslint-ignored). Migrations live in `alterations/` as `next-<unix-ts>-<name>.ts` exporting `up`/`down`; on release `update-next.sh` renames `next-` to the package version. **Never modify an existing alteration file — add a new one.** Deploy dev alterations with `pnpm alteration deploy next`.
- **phrases**: add a key to `en` first; other locales are translated via `pnpm translate` (`@logto/translate` CLI). Locale files are TS objects, type-checked against the `en` shape.
- **connectors**: each implements the `@logto/connector-kit` interface. Their `package.json` files are **generated**: `templates/sync-preset.js` merges each connector's `package.extend.json` into `templates/package.json` (runs on `pnpm i` via `pnpm:devPreinstall`; CI fails if out of sync — rerun `pnpm run pnpm:devPreinstall` and commit).
- Frontends talk to core's APIs; `console` consumes `@logto/schemas`/`@logto/phrases`; `experience` consumes `@logto/phrases-experience` and the experience API.

## Key conventions & gotchas

- **Strict ESM everywhere** (`"type": "module"`). Jest packages need `NODE_OPTIONS=--experimental-vm-modules` (already in their scripts). Core maps `#src/*` imports to `./build/*` — so **core tests run against the build**: run `pnpm build:test` in `packages/core` before `pnpm test:only` (plain `pnpm test` does both).
- **Stale workspace artifacts** are the #1 source of confusing type/lint errors: run `pnpm prepack` to rebuild `lib/` outputs. Never bypass commit hooks (husky pre-commit runs `lint-staged`; commitlint enforces conventional commits).
- **Feature flags**: new features default behind `isDevFeaturesEnabled` (`DEV_FEATURES_ENABLED` env; always on in non-production) — see `AGENTS.md` for when to use a flag vs. a changeset, and for changeset text format (lowercase first letter, no trailing period, user-facing wording).
- **Changesets** (`.changeset/`) drive versioning; `@logto/core`, `@logto/api`, `@logto/cli`, `@logto/create`, `@logto/schemas` are version-fixed together (`.changeset/config.json`, baseBranch `master`).
- **Test frameworks differ per package**: Jest (core, console, experience, account, integration-tests), Vitest (schemas, cli, shared, api, translate, toolkit kits), Web Test Runner + Playwright (elements — needs `pnpm exec playwright install chromium --with-deps`).
- **Lint**: ESLint 8 with `@silverhand/eslint-config` (+`-react`), configured via the `eslintConfig` field in each `package.json` (no root eslintrc); Prettier config comes from the same package; Stylelint for SCSS; tsconfigs extend `@silverhand/ts-config(-react)`.
- **Generated files — don't hand-edit**: `schemas/src/db-entries/`, connector `package.json`s, `console/src/consts/jwt-customizer-type-definition.ts` (via `generate.sh`), `api/src/generated-types/`, `cli`/`translate`/`tunnel` `src/package-json.ts`.
- `pnpm i` runs `sync-preset` over every `packages/connectors/connector-*` dir; an orphan connector folder without `package.json` breaks install.
- Connector load errors when starting `pnpm start:dev` are expected — connector packages are excluded from the dev watch and aren't built by default.

## CI (`.github/workflows`)

- **`main.yml`** (push to master + PRs): connector generated-files sync check; `pnpm ci:build`; `pnpm prepack` + `pnpm -r check`; `pnpm ci:lint` + `pnpm ci:stylelint`; `pnpm -r build:test` + `pnpm ci:test` with Codecov upload; Docker image build.
- **`integration-test.yml`**: packages an artifact, then runs integration targets `api`/`experience`/`console` in a matrix with `DEV_FEATURES_ENABLED` true and false, on ubuntu-22.04 (Puppeteer/Chromium constraint); auto-reruns flaky failures.
- **`alteration-compatibility-integration-test.yml`**: checks DB alteration compatibility when `packages/schemas` changes.
- **`commitlint.yml`** (conventional commits, PR title), **`codeql-analysis.yml`**, and **`changesets.yml`/`release.yml`** for version PRs and publishing.

Match CI locally before pushing: `pnpm ci:lint`, `pnpm ci:stylelint`, `pnpm -r check` (after `pnpm prepack`), and the relevant package's `pnpm test`.
