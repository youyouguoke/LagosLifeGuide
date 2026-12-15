# Deploy readiness report — 2026-10-22

Base SHA: `9b636be8803c453cbd60bb457652a7698155e1c0` (head of the default branch; the merged Adsterra change is included).

This is the site's first deploy. No code changes are needed for this release; this document only records the deploy-facing configuration of the current source.

## Production URL

- `https://lagoslifeguide.app` — set as `site` in `astro.config.mjs`, used by the sitemap integration and by the canonical-host middleware.

## Build command

- `npm run build` → `astro build` (Astro 5, static output, Tailwind via Vite plugin).
- Required CI checks: `npm run check` (`astro check`) and `npm run test` (`vitest run`). These are run by the runtime; this report does not assert their result.

## Hosting secret

- `ADSTERRA_AD_KEY` — declared in `astro.config.mjs` under `env.schema` as `optional: true`, `context: "server"`, `access: "secret"`.
- It must be provided as a hosting (Cloudflare) secret for the Adsterra slot (`src/components/AdsterraSlot.astro`) to render ads.
- It is optional: the site builds and runs without it; the component renders nothing when the key is absent or blank. No key is ever committed to the repository.

## Redirect surface

1. `public/_redirects` (Cloudflare Pages, 301): 60 rules mapping the migrated job records from `/game-data/<id>` (bare and trailing-slash variants) to `/jobs/<id>/` — e.g. `/game-data/tech` and `/game-data/tech/` → `/jobs/tech/`. Covers tech, banking, music, trader, nurse, stylist, chef, dj, trainer, creator, teacher, planner, pundit, retail, lawyer, doctor, civil, broadcast, realtor, aviation, product, oilgas, airport, civilService, abjKeke, abjTrader, abjTea, abjWaiter, phTrader, phFerry, phBoleSeller, phSecurity, refinery.
2. `astro.config.mjs` `redirects` (build-time meta-refresh pages for static output): `/data/jobs/`, `/data/housing-costs/`, `/data/skills-actions/`, `/data/locations/` → `/game-data/` (PRD-era `/data/*` routes).
3. `functions/_middleware.ts`: 301 from any `www.` host or `http` scheme to `https://lagoslifeguide.app/<path>` with a trailing slash appended (file assets with an extension are kept as-is).
4. Sitemap: `@astrojs/sitemap` emits `sitemap-0.xml`, copied to `sitemap.xml` by the `sitemap-xml-alias` build hook.

## CI

- `.github/workflows/shipsite-check.yml` is ShipSite's build check / engineer-session workflow. It never deploys and never writes to the repository.

## Go / no-go

**GO.** No blocker found in the deploy-facing configuration for deploying base SHA `9b636be` unchanged. The only action item is adding the `ADSTERRA_AD_KEY` secret in hosting (optional — omit it and the site simply serves without ads). Final go-live remains subject to the runtime's build, preview, `npm run check` and `npm run test` passing.
