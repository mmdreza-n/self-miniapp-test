# Self Mini App Test

A single-file, Persian RTL Telegram Mini App frontend prototype. The production entry point is `index.html`.

## Current scope

- Profile, activation, guide, settings, and wallet views.
- Telegram Web App initialization, theme synchronization, safe-area handling, and native BackButton integration.
- Production mode shows placeholders rather than invented Telegram identity, profile, service, or wallet data.
- The wallet is UI-only: no balance, transaction history, deposit, withdrawal, or payment API is connected.
- Demo mode is disabled by default (`environment: 'production'`, `allowDemo: false`).
- No bot token, API token, private key, or other credential is included in this frontend.

## Run locally

Open `index.html` in a browser to inspect the standalone layout. For a realistic Telegram test, serve it from an HTTPS URL and open it through a Telegram Mini App entry point.

## Publish with GitHub Pages

1. In this repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for the Pages deployment to complete. GitHub will show the public HTTPS address in Settings → Pages.
5. Configure that HTTPS address as the Mini App URL for the bot in Telegram's bot configuration (for example, as the Main Mini App URL or menu button URL).

This repository is public, and the published site is publicly accessible. Do not commit bot tokens, private keys, user records, or other secrets here.

## Validation performed on this snapshot

- JavaScript syntax checked with Node.js `--check`.
- HTML parsed; no duplicate IDs, broken `aria-controls` targets, missing button types, or unmatched navigation routes were found.
- CSS parsed with `tinycss2`; no parser errors were reported.
- 18 interaction/runtime checks passed in headless Chromium using a mocked Telegram WebApp object. These covered startup, placeholder data, disabled demo mode, all five routes, expand/collapse states, Telegram BackButton behavior, theme changes, safe-area updates, and no horizontal overflow at 320px and 390px.
- The Telegram SDK request was stubbed during the isolated browser test. The app has not yet been tested inside an actual Telegram client.
- Representative light/dark theme text and status color pairs were checked against WCAG contrast ratios; all checked pairs exceeded 4.5:1.

## Security boundary before production

The frontend currently does **not** authenticate a Telegram user and does **not** load a real profile or service state. Before exposing account-specific data or allowing actions, implement a backend endpoint and send `Telegram.WebApp.initData` to that backend for server-side validation. Never use `initDataUnsafe` as proof of identity. Enforce authorization and validate every action on the server.

Do not enable demo data in a public deployment. Do not connect real wallet or payment actions until the backend, transaction ledger, and authorization flow have been implemented and reviewed.
