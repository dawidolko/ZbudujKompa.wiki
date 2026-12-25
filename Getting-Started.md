# Getting Started

## Prerequisites

- Node.js 22 or newer (`.nvmrc` is `22`, `engines.node` is `>=22.0.0`)
- npm
- Optional: Docker, for the containerised runtime
- Optional: Playwright Chromium for the browser test suites (`npx playwright install chromium`)

## Clone and install

```bash
git clone https://github.com/dawidolko/ZbudujKompa.git
cd ZbudujKompa
npm ci
```

## Configuration

Copy [`.env.example`](https://github.com/dawidolko/ZbudujKompa/blob/main/.env.example) to `.env.local`. All variables are compiled into the static output, so treat them as public. See [[Deployment]] for the list.

## Run and build

```bash
npm run dev      # next dev, http://localhost:3000
npm run build    # static export into ./out
npm run serve    # serves ./out on http://localhost:3000 (npx serve)
```

![The ZbudujKompa home page in dark mode](https://raw.githubusercontent.com/dawidolko/ZbudujKompa/main/docs/screenshots/home-dark.webp)

## Docker

```bash
npm run docker:build   # build the production image
npm run docker:up      # production image on http://localhost:8080 (WEB_PORT)
npm run docker:dev     # dev server with hot reload on port 3000 (DEV_PORT)
npm run docker:logs
npm run docker:down
```

## Quality checks

```bash
npm run check:secrets   # scan tracked files for keys
npm run typecheck       # tsc --noEmit
npm run lint            # eslint .
npm run lint:fix
npm run format          # prettier --write
npm run format:check
npm run verify          # check:secrets, typecheck, lint, format:check, build
```

## Tests

```bash
npm test   # all suites below in sequence
```

Individual suites:

| Script | File | Needs a running site |
| --- | --- | --- |
| `test:jsonld` | `tests/jsonld.spec.mjs` | no |
| `test:chat` | `tests/chat.spec.mjs` | no |
| `test:compat` | `tests/compatibility.spec.mjs` | no |
| `test:calc` | `tests/calculators.spec.mjs` | no |
| `test:prices` | `tests/prices.spec.mjs` | no |
| `test:theme` | `tests/theme.spec.mjs` | yes |
| `test:a11ypanel` | `tests/accessibility-panel.spec.mjs` | yes |
| `test:priceage` | `tests/price-age.spec.mjs` | yes |
| `test:interaction` | `tests/interaction.spec.mjs` | yes |
| `test:a11y` | `tests/a11y.spec.mjs` | yes |

The browser suites need the built site running: `npm run build && npm run serve`, or set `TEST_BASE_URL` to point elsewhere.

## Other scripts

```bash
npm run chat:key -- <key>   # verifies an LLM key, then writes .env.local
npm run prices:update       # SerpApi price refresh (needs SERPAPI_KEY)
npm run photos:fetch        # .tools/scripts/fetch-photos.mjs
npm run brand:assets        # .tools/scripts/generate-brand-assets.mjs
```
