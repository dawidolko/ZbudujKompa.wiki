# ZbudujKompa

![ZbudujKompa: a picture of the project above a band with its logo, its name and zbudujkompa.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/ZbudujKompa/images/banner.jpg)

ZbudujKompa is a bilingual (Polish and English) reference site for building a PC. It covers CPU platforms and sockets, cooling classes, a catalogue of real components with dated Polish price ranges, complete reference builds and step-by-step guides, including installing Windows and Linux. Each recommendation comes with the reasoning behind it.

There is no backend and no database. The whole site is a Next.js static export served by GitHub Pages; the configurator, the calculators and the chat assistant run in the browser. Polish is the default language.

**Live site:** https://zbudujkompa.dawidolko.pl/pl/

## Features

- **Configurator** with live compatibility checks (socket, memory generation, VRM capacity, physical clearances, power supply headroom), graded as error, warning or pass, each with an explanation
- **Components** with a checked price range in złoty, the check date and live search links to Ceneo, Allegro and Amazon.pl; a price older than 45 days is hidden
- **Platforms** (AMD and Intel sockets with chipset tables) and **cooling classes** compared on heat, noise and price
- **Guides**: assembly, first boot, BIOS, Windows and Linux installation, overclocking, quiet builds, diagnostics, maintenance
- **Calculators** (PSU sizing, clearances, running cost, acoustics, thermals, display bandwidth, memory latency), each showing its working
- **Articles** with perishable pieces flagged by age
- **Chat assistant** that answers from a local knowledge base with no API key; an optional OpenAI-compatible LLM can be layered on top
- Light and dark themes, an accessibility panel, WCAG 2.2 AA checks with axe in both themes

![The ZbudujKompa home page in light mode](https://raw.githubusercontent.com/dawidolko/ZbudujKompa/main/docs/screenshots/home-light.webp)

![The build configurator, showing selected parts and a live compatibility summary](https://raw.githubusercontent.com/dawidolko/ZbudujKompa/main/docs/screenshots/configurator.webp)

![An assembly guide with a sticky table of contents and technical diagrams](https://raw.githubusercontent.com/dawidolko/ZbudujKompa/main/docs/screenshots/guide.webp)

## Tech stack

- Next.js 16 (App Router, `output: 'export'`), React 19
- TypeScript 5 (strict), Tailwind CSS 4 via `@tailwindcss/postcss`
- ESLint 9 with `eslint-config-next`, Prettier 3
- Playwright and `@axe-core/playwright` for browser and accessibility tests
- `sharp` for the photo pipeline
- Docker (Node 22 build, nginx 1.27 runtime) in `.tools/docker/`
- GitHub Actions and GitHub Pages

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
