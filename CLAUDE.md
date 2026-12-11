# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

A Turborepo + pnpm monorepo (`pnpm-workspace.yaml` covers `apps/*` and `packages/*`; one root `pnpm-lock.yaml`):

- `apps/backend` (package `backend`) — Medusa 2.x server (`medusa develop`, http://localhost:9000, admin dashboard at `/app`). Scaffolded with `create-medusa-app` (DTC starter) and flattened into this workspace; the starter's own monorepo wrapper was dropped, and its pnpm settings (`allowBuilds`, `tsconfig-paths` override) now live in the root `pnpm-workspace.yaml`.
- `apps/storefront` (package `medusa-next`) — Next.js 15 (App Router, React 19) storefront from the Medusa v2 Next.js starter, talks to the backend over its Store API.
- `packages/` — empty, reserved for shared packages.

pnpm is the package manager. Don't add another lockfile (e.g. `yarn.lock`) inside an app: Turbopack treats the nearest lockfile as its project root, and then cannot resolve `next` from the root `node_modules/.pnpm` ("Next.js package not found").

pnpm blocks dependency install scripts by default: if an install fails with `ERR_PNPM_IGNORED_BUILDS`, add the package to `allowBuilds` in `pnpm-workspace.yaml` (after confirming it is expected to build).

## Database (Neon)

The backend uses a Neon Postgres project (`floral-credit-46919093`, linked via `.neon/` and `neon.ts` at the root, both managed by the `neon` CLI). `neon env pull` writes `DATABASE_URL` (pooled) and `DATABASE_URL_UNPOOLED` into the root `.env.local`. Medusa reads `DATABASE_URL` from `apps/backend/.env`, which is set to the **unpooled** URL — Medusa's migrations and locks need a direct connection, not the pooler. If the Neon branch changes, copy the new unpooled URL there.

## Commands

From the repo root (run through Turbo across all apps):

```sh
pnpm dev      # turbo run dev (backend :9000 + storefront :8000)
pnpm build    # turbo run build
pnpm lint     # turbo run lint
pnpm dev:backend      # one app only (turbo --filter=backend)
pnpm dev:storefront   # turbo --filter=medusa-next
pnpm build:backend / pnpm build:storefront
```

Inside `apps/backend` (Medusa CLI):

```sh
pnpm exec medusa db:migrate                 # run migrations + src/migration-scripts (initial data seed)
pnpm exec medusa db:generate <module>       # after changing a custom module's models
pnpm exec medusa user -e <email> -p <password>
pnpm exec medusa exec ./src/scripts/seed-demo-products.ts
pnpm run test:unit -- <path-or-pattern>     # also test:integration:http, test:integration:modules
```

The backend's `test:*` scripts use POSIX `VAR=value cmd` syntax, which does not work under pnpm's default Windows shell (cmd); run them from Git Bash or set `TEST_TYPE` some other way. Integration tests need a reachable Postgres.

Backend conventions (from the Medusa starter): file-based API routes in `src/api/{store,admin}/<path>/route.ts`; business logic in `src/workflows`, and commerce data is mutated through `@medusajs/medusa/core-flows` workflows rather than module services directly; import framework APIs from `@medusajs/framework/*` subpaths, not `@medusajs/utils` etc.; lint with `@medusajs/eslint-plugin` and fix rather than disable its rules. Installed `@medusajs/*` packages ship an `AGENTS.md` in `node_modules` describing their exact API — prefer it over memory.

Inside `apps/storefront`:

```sh
next dev --turbopack -p 8000   # "dev" script; storefront serves on port 8000
next build
next start -p 8000
next lint
```

The storefront has no test suite; the root `pnpm test` runs nothing (neither app defines a plain `test` script).

`next build` ignores TypeScript and ESLint errors (`next.config.js`), so run `npx tsc --noEmit` and `next lint` explicitly to catch them.

## Environment

Backend: `apps/backend/.env` (template `.env.template`) holds CORS origins, JWT/cookie secrets and `DATABASE_URL`. Storefront: copy `apps/storefront/.env.template` to `.env.local`; the publishable key comes from the Medusa admin (Settings → Publishable API Keys). `next.config.js` calls `check-env-variables.js`, which exits the process if `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` is missing. `MEDUSA_BACKEND_URL` (server-only, no `NEXT_PUBLIC_` prefix) must point at a running Medusa server that has at least one region with countries configured — otherwise the middleware returns a 500 for every page.

## Storefront architecture

**Region-prefixed routing.** Every page lives under `src/app/[countryCode]/`. `src/middleware.ts` fetches `/store/regions` from Medusa (cached 1h, in-memory map of ISO-2 country → region), picks a country from the URL, then the `x-vercel-ip-country` header, then `NEXT_PUBLIC_DEFAULT_REGION`, and redirects to `/{countryCode}/...`. It also sets the `_medusa_cache_id` cookie. Route groups `(main)` and `(checkout)` give separate layouts; `account` uses parallel routes (`@dashboard` / `@login`) chosen by auth state.

**Data layer (`src/lib/data/*`).** All Medusa access goes through server-side modules (`"use server"` / `server-only`) using the shared `sdk` from `src/lib/config.ts` (`@medusajs/js-sdk`). The SDK's `fetch` is wrapped to add an `x-medusa-locale` header. Components should call these functions (or server actions exported from them), not the SDK directly.

**Session state lives in httpOnly cookies** (`src/lib/data/cookies.ts`): `_medusa_jwt` (customer auth, sent as Bearer header via `getAuthHeaders()`), `_medusa_cart_id`, and `_medusa_cache_id`.

**Caching pattern.** Read functions fetch with `cache: "force-cache"` and `next: await getCacheOptions("<tag>")`, which produces a per-visitor tag `<tag>-<_medusa_cache_id>`. Mutations call `revalidateTag(await getCacheTag("<tag>"))` (e.g. `carts`, `fulfillment`, `customers`, `orders`) to invalidate. When adding a new read/mutation pair, follow this pattern or stale data will be served.

**UI organization.** `src/app` pages are thin; real UI is in `src/modules/<domain>/` (account, cart, checkout, products, …), each split into `templates/` (page-level compositions) and `components/` (one folder per component with an `index.tsx`). Shared primitives are in `src/modules/common`. Styling is Tailwind with the `@medusajs/ui-preset`; components from `@medusajs/ui` and `@medusajs/icons` are used throughout.

**Path aliases** (`tsconfig.json`, `baseUrl: ./src`): `@lib/*` → `src/lib/*`, `@modules/*` → `src/modules/*`.

**Payments.** Checkout supports Stripe (`NEXT_PUBLIC_STRIPE_KEY`) and Medusa Payments; provider-specific handling is in `src/modules/checkout/components/payment*` and `src/lib/constants.tsx`.

## Conventions

Prettier config is in `apps/storefront/.prettierrc` (no semicolons, double quotes) — match it.
