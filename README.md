# Eight Lights

An English-language digital Hanukkiah for Hanukkah 5787 / 2026. Choose a location for candle-lighting times, follow the blessings, and kindle each night’s candles with the shamash. Progress is stored locally in the browser. The previous completed lighting is shown on the Hanukkiah until the current night opens; choose an earlier date to revisit it.

## Run locally

From the repository root, run `python3 -m http.server 8000` and open `http://localhost:8000/`. The site uses static HTML, CSS, and JavaScript. No build or external API is required.

City data is adapted from [GeoNames](https://www.geonames.org/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The picker groups cities by their UTC offsets during Hanukkah. Sunset calculations use each city’s own location.

## Publication

This repository is the source for `https://weirdflex.online/hanukkah2026/`. The Russian edition is served at `/hanukkah2026/ru/`. The runtime files (`index.html`, `app.js`, `style.css`, `art/`, `audio/`, and `ru/`) are published under `hanukkah2026/` in `djrozzo-glitch/weirdflex`. Update that directory and its `.source-commit` when publishing a change. Cloudflare Pages deploys the WeirdFlex repository’s `main` branch.
