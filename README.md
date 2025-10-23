# PriceGlare — Price History & Comparison for Shopping

<div align="center">
  <img src="public/icon-128.png" alt="PriceGlare logo" width="96" />
</div>

PriceGlare helps you find the best price by showing price history and live price comparisons for products on popular e‑commerce sites. See past price trends, get smart alerts, and compare across retailers — all from a lightweight Chrome extension.

## Contents

- Overview
- Features
- Supported sites
- How it works
- Install & try (dev & prod)
- Permissions & privacy
- Troubleshooting
- Contributing & license

## Overview

PriceGlare detects product pages on supported retailers, extracts the product identifier and current price, then shows a compact price-history widget right on the product page. Use it to:

- Inspect historical price charts and annotations (sales, drops)
- Compare the current price across other supported stores
- Save products to watchlists and receive price drop alerts (opt‑in)

Assumptions made for this README:

- The project uses Manifest V3 and the dev/build scripts defined in `package.json` (see the Development section).
- Extension assets such as `public/icon-128.png` are present and packaged by the build.

If any of these assumptions are incorrect for your fork, tell me and I’ll adapt the README.

## Features

- Price history chart embedded on product pages
- Cross-store price comparison for the same or similar items
- Watchlist with optional price-drop notifications (opt‑in)
- Lightweight and privacy conscious — minimal permissions
- Built with React + TypeScript + Vite (developer friendly)

## Supported sites 


Note: Supported sites can be added or removed by updating the product-detection rules in `src/pages/content`. If you want me to add an exact list based on the code, I can scan the repo and update this section.

## How it works (high level)

1. A content script runs on product pages and tries to identify the product (ASIN, SKU, or site-specific id).
2. PriceGlare looks up the product in local cache and in the optional remote price database (depending on settings).
3. The extension injects a small UI widget into the page showing:
   - current price at the visited store
   - historical price chart
   - quick cross-store price comparisons
4. If you add the product to your watchlist and opt into alerts, PriceGlare will notify you of significant price drops.

Privacy note: by default PriceGlare stores price observations locally in the browser. Network calls are only made when explicitly enabled (for example to fetch aggregated price history from a cloud service or to sync watchlists). See the Privacy section for more details.

## Install & try

Developer (local dev)

1. Install dependencies

```bash
# using npm
npm install

# or yarn
yarn
```

2. Start development build for Chrome (watch mode)

```bash
npm run dev:chrome
# or
yarn dev:chrome
```

This runs the dev watcher and rebuilds `dist_chrome` on changes. After the first build, load the unpacked extension in Chrome:

1. Open chrome://extensions
2. Enable Developer mode
3. Click "Load unpacked" and choose the `dist_chrome` folder

Production build

```bash
# Chrome build
npm run build:chrome

# Firefox build
npm run build:firefox
```

The production artifacts will be placed in `dist_chrome` or `dist_firefox`. Zip `dist_chrome` for Chrome Web Store upload.

Publish: follow the Chrome Web Store publishing docs. If you want, I can add a GitHub Action that produces a zip artifact on push.

## Permissions

PriceGlare requests only the permissions it needs to operate on product pages. Typical permissions include:

- host permissions for supported retailers (e.g., `https://*.amazon.com/*`)
- storage (to keep watchlists and cached price points)
- notifications (optional, for alerts)

Permission details are declared in `manifest.json`. The extension asks for notifications only when you enable price alerts.

## Privacy & data handling

- Local-first: price data used for charts is collected and stored locally unless you opt into cloud sync or aggregated history fetching.
- No personal data use: PriceGlare does not require a login for basic functionality.
- Opt‑in telemetry: anonymous, opt‑in telemetry may be available to improve heuristics; it is disabled by default.

If you'd like a stricter privacy mode (no storage beyond the current session), open an issue and I’ll add a toggle.

## Troubleshooting

- Widget not showing: make sure the current page is a supported product page and that the extension is enabled in chrome://extensions.
- Incorrect price detected: site DOMs change frequently. If you spot wrong data, file an issue and include the product URL.
- Dev build not updating: ensure the dev script is running and that you re-load the unpacked extension after the first build (Chrome will auto-reload on file changes if the watcher updates the build folder).

If you need help debugging, open an issue and include console logs from the extension background and content scripts.

## Contributing

Contributions welcome. Short guide:

1. Fork the repo
2. Create a feature branch
3. Add tests or manual reproduction steps
4. Open a PR describing the change

Small, low-risk improvements I can help add for you:

- Add more retailer parsers
- Improve chart UX and mobile responsiveness
- Add a simple CI job to produce build artifacts

## Development notes & scripts

Available scripts (from `package.json`):

- `npm run dev` / `npm run dev:chrome` — run dev watcher for Chrome
- `npm run dev:firefox` — run dev watcher for Firefox
- `npm run build:chrome` — production build for Chrome
- `npm run build:firefox` — production build for Firefox

## License

This project is released under the MIT License. See the `LICENSE` file for details.

---

If you want any specific screenshots, copy text, or a shorter landing blurb for the Chrome Web Store listing, tell me which tone (concise, persuasive, technical) and I’ll produce it.
