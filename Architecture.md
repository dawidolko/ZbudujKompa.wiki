# Architecture

A Next.js App Router project exported to static HTML. Every content route lives under `src/app/[locale]/` and exists in Polish and English. Data (parts, prices, sockets, builds, guides, articles, knowledge base) is TypeScript modules in `src/lib/`, so the build needs no external service.

## Folder structure

```text
.github/workflows/   deploy.yml, update-prices.yml
.tools/
  docker/            Dockerfile, docker-compose.yml, nginx.conf, security-headers.conf
  scripts/           check-secrets, setup-chat-key, fetch-photos, generate-brand-assets
scripts/
  update-prices.mjs        SerpApi Google Shopping refresh of src/lib/parts/prices.ts
  update-energy-price.mjs  Eurostat electricity price into src/lib/energy-price.ts
  lib/                     price matching and energy price helpers
public/              CNAME, .nojekyll, icons, photos, videos, llms.txt, manifest
src/
  app/
    [locale]/        every content route (Polish slugs, e.g. konfigurator, poradniki, kalkulatory)
    layout.tsx, page.tsx, robots.ts, sitemap.ts, globals.css
  components/        blog, chat, configurator, diagrams, guides, layout, parts, tools, ui ...
  i18n/              locale config and PL/EN dictionaries
  lib/
    parts/           component catalogue, prices.ts, price tiers, compatibility engine, autopick
    chat/            knowledge base and optional provider
    guides/, blog/   guide and article content
    calculators.ts   all calculator formulas (testable without a browser)
    sockets.ts, cooling.ts, builds.ts, energy-price.ts, theme.ts, json-ld.ts
tests/               Node and Playwright suites
```

## Main modules

- **Compatibility engine** - `src/lib/parts/compatibility.ts`, tested by `tests/compatibility.spec.mjs`
- **Calculators** - pure functions in `src/lib/calculators.ts`
- **Prices** - `src/lib/parts/prices.ts` is the only place a price is stored (`min`, `max`, `tier`, `checkedAt`, `sources`). Every figure on the site goes through the `Price` component, which hides prices older than 45 days.
- **Chat assistant** - local matching against `src/lib/chat`; optional OpenAI-compatible provider with a 15-second timeout and fallback to the local answer
- **Navigation and sitemap** derive from the data modules; adding a socket to `src/lib/sockets.ts` adds it to the menu, footer, sitemap and a generated page

## Data flow

```mermaid
flowchart LR
  S[SerpApi Google Shopping] --> U[update-prices.yml<br>cron 17 4 3,17 * *]
  E[Eurostat nrg_pc_204] --> U
  U -->|commit prices.ts, energy-price.ts| R[(main branch)]
  U -->|gh workflow run| D[deploy.yml]
  R -->|push| D
  C[cron 41 3 * * *] --> D
  D --> B[next build -> out/]
  B --> P[gh-pages branch]
  P --> G[GitHub Pages<br>zbudujkompa.dawidolko.pl]
```

## Price age enforcement

The 45-day limit is applied in three places: the build judges the static HTML against its build time (`NEXT_PUBLIC_BUILT_AT`), a daily scheduled deploy keeps that current, and the browser re-checks against the reader's clock (a small head script hides expired figures before the first paint).
