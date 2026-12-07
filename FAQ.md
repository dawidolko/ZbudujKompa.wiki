# FAQ

### Why does a component show "Check current price" instead of a figure?
Every price has a check date. Once it is more than 45 days old, the figure and every total that includes it are hidden and replaced by live links to Ceneo, Allegro and Amazon.pl.

### How often are prices refreshed?
`update-prices.yml` runs at cron `17 4 3,17 * *` (the 3rd and 17th of each month). It refreshes part prices only when the `SERPAPI_KEY` secret is set; without it the run exits cleanly and only the Eurostat electricity price is updated. The site itself is rebuilt daily at cron `41 3 * * *`.

### How many SerpApi searches does a run use?
At most 60 per run, oldest checks first, keeping a reserve of 5 in the account, and it waits 75 seconds between searches to stay under the free plan's hourly limit. A full run can take over an hour.

### Is it safe to put a chat API key in `.env.local` or the repository secrets?
Only a free-tier key you are ready to treat as public. The site is a static export, so `NEXT_PUBLIC_CHAT_API_KEY` ends up in the JavaScript bundle. The assistant works without any key.

### The browser tests fail with connection errors. Why?
The theme, accessibility panel, price age, interaction and axe suites need the built site running. Run `npm run build && npm run serve` first, or set `TEST_BASE_URL`.

### Does CI run every suite in `npm test`?
No. `deploy.yml` does not run `test:jsonld` or `test:interaction`; run them locally.

### I am deploying to `https://<user>.github.io/<repo>/`. What must change?
Set `NEXT_PUBLIC_BASE_PATH=/<repo>`. On a custom domain leave it empty.

### Where is the custom domain set?
In `public/CNAME`, which is copied into `out/` on build. There is no root `CNAME` file.

### Which Node version is required?
Node 22 or newer (`.nvmrc` is 22, CI and Docker use 22). Some test scripts use `node --experimental-strip-types` to import TypeScript data modules directly.

### Why are the URLs in Polish?
Routes under `src/app/[locale]/` use Polish slugs (for example `/pl/konfigurator/`) in both languages.
