# Eight Lights

An English-language digital Hanukkiah for Hanukkah 5787 / 2026. Choose a location for candle-lighting times, follow the blessings, and kindle each night’s candles with the shamash. Progress is stored locally in the browser. The previous completed lighting is shown on the Hanukkiah until the current night opens; choose an earlier date to revisit it.

## Run locally

From the repository root, run `python3 -m http.server 8000` and open `http://localhost:8000/`. The site uses static HTML, CSS, and JavaScript. No build or external API is required.

## Publication

This repository is the source for `https://weirdflex.online/hanukkah2026/`. The runtime files (`index.html`, `app.js`, `style.css`, and `art/`) are published under `hanukkah2026/` in `djrozzo-glitch/weirdflex`. Update that directory and its `.source-commit` when publishing a change. Cloudflare Pages deploys the WeirdFlex repository’s `main` branch.
