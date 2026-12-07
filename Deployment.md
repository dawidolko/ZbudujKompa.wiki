# Deployment

The site is published to GitHub Pages from the `gh-pages` branch at **https://zbudujkompa.dawidolko.pl**.

There is no `CNAME` file in the repository root. The domain comes from [`public/CNAME`](https://github.com/dawidolko/ZbudujKompa/blob/main/public/CNAME), which Next.js copies into `out/` during the export; the deploy workflow fails if `out/CNAME` is missing. `public/.nojekyll` is copied the same way so GitHub Pages does not strip `_next/`.

## Workflows

### `deploy.yml` - Deploy to GitHub Pages

- **Triggers:** push to `main`, `workflow_dispatch`, and cron `41 3 * * *` (daily at 03:41 UTC). The daily rebuild moves the build date forward so expired prices disappear from the served HTML.
- **Node:** 22
- **Jobs:**
  1. `verify` - `npm ci`, `check:secrets`, `typecheck`, `lint`, `format:check`
  2. `test` - build with `NEXT_PUBLIC_SITE_URL=http://localhost:3000`, serve `out/` on port 3000, then run chat, compatibility, calculator, price, theme, accessibility panel, price age and axe suites
  3. `build` - build with the production URL, check that `out/.nojekyll`, `out/CNAME` and `out/pl/index.html` exist, then publish `./out` to the `gh-pages` branch with `peaceiris/actions-gh-pages@v4` (`force_orphan: true`)
- **Permissions:** `contents: write`

### `update-prices.yml` - Update prices

- **Triggers:** cron `17 4 3,17 * *` (04:17 UTC on the 3rd and 17th of each month), `workflow_dispatch`
- **Node:** 22, timeout 180 minutes
- **Steps:**
  - If `SERPAPI_KEY` is set: `scripts/update-prices.mjs` queries SerpApi (`https://serpapi.com/search`, `engine: google_shopping`) and rewrites `src/lib/parts/prices.ts`
  - Always: `scripts/update-energy-price.mjs` reads Eurostat dataset `nrg_pc_204` (`https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/nrg_pc_204`) into `src/lib/energy-price.ts`
  - Formats both files with Prettier, commits if they changed, pushes to `main` and runs `gh workflow run deploy.yml --ref main`
  - Fails the run if either refresh step failed
- **Permissions:** `contents: write`, `actions: write`

## Environment variables

Build-time variables (all compiled into the public bundle):

| Name | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SITE_URL` | Canonical address for metadata, Open Graph, structured data and the sitemap |
| `NEXT_PUBLIC_BASE_PATH` | Sub-path prefix; empty on a custom domain, `/<repo>` for a project Pages site |
| `NEXT_PUBLIC_CHAT_API_URL` | Optional OpenAI-compatible chat endpoint |
| `NEXT_PUBLIC_CHAT_API_KEY` | Optional chat API key (public once built) |
| `NEXT_PUBLIC_CHAT_MODEL` | Optional chat model name |
| `NEXT_PUBLIC_BUILT_AT` | Build timestamp used for price age; defaults to the current time in `next.config.ts` |

Script and test variables:

| Name | Purpose |
| --- | --- |
| `SERPAPI_KEY` | SerpApi key for the price refresh (Actions secret only, never in `.env.local`) |
| `PRICE_MAX_SEARCHES` | Override for the number of searches per run |
| `PRICE_DELAY_MS` | Delay between searches, default 75000 ms |
| `SERPAPI_ENDPOINT`, `SERPAPI_ACCOUNT_ENDPOINT`, `EUROSTAT_ENDPOINT` | Endpoint overrides (used by tests) |
| `TEST_BASE_URL` | Base URL for the browser test suites |
| `WEB_PORT`, `DEV_PORT` | Host ports for Docker Compose (defaults 8080 and 3000) |

Repository secrets used by the workflows: `SERPAPI_KEY`, `CHAT_API_URL`, `CHAT_API_KEY`, `CHAT_MODEL` (the last three are mapped to the `NEXT_PUBLIC_CHAT_*` variables at build time).

## Docker

`.tools/docker/Dockerfile` is a three-stage build: dependencies and Next.js build on `node:22-alpine`, then an `nginx:1.27-alpine` runtime that serves only the export on port 8080 as an unprivileged user. `docker-compose.yml` runs it with a read-only filesystem and a healthcheck; the `dev` profile runs `next dev` on port 3000.
