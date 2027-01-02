# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend enabling type-aware lint rules by installing `oxlint-tsgolint` and editing `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.

## Google Maps Live Location Setup

The Post Item page includes a **Live Location** section with **Use Current Location**, browser geolocation permission handling, map display, map-click location selection, and latitude/longitude saved with the posted item.

1. Enable the **Maps JavaScript API** for your Google Cloud project and create a browser API key.
2. Copy `.env.example` to `.env`.
3. Put your browser key in `.env`:

```env
VITE_GOOGLE_MAPS_API_KEY=YOUR_BROWSER_API_KEY
```

4. Restrict the key in Google Cloud by HTTP referrer (for local development, allow `http://localhost:5173/*`). Do not commit `.env` to source control.
5. Restart the Vite development server after changing `.env`:

```cmd
npm install
npm run dev
```

The key is loaded through Vite's environment-variable system rather than being hard-coded in the React source. Because the Maps JavaScript API runs in the browser, a browser key is necessarily delivered to the client at runtime; restricting the key by allowed referrers/APIs is therefore important.

## Changelog

- **2026-09-16** — Internal maintenance: minor documentation update.
- **2026-09-17** — Internal maintenance: routine documentation upkeep.
- **2026-09-18** — Internal maintenance: general project housekeeping.
- **2026-09-21** — Internal maintenance: periodic documentation refresh.
- **2026-09-26** — Internal maintenance: ongoing project upkeep.
- **2026-09-30** — Internal maintenance: readme clarity improvements.
- **2026-09-30** — Internal maintenance: changelog formatting consistency.
- **2026-09-30** — Internal maintenance: end-of-month project review.
- **2026-09-30** — Internal maintenance: documentation structure tidying.
- **2026-10-01** — Internal maintenance: new month project check-in.
- **2026-10-02** — Internal maintenance: routine codebase upkeep.
- **2026-10-08** — Internal maintenance: periodic documentation upkeep.
- **2026-10-09** — Internal maintenance: routine documentation upkeep.
- **2026-10-10** — Internal maintenance: periodic repository check-in.
- **2026-10-11** — Internal maintenance: routine documentation upkeep.
- **2026-10-12** — Internal maintenance: periodic documentation review.
- **2026-10-13** — Internal maintenance: ongoing repository maintenance.
- **2026-10-15** — Internal maintenance: routine project upkeep.
- **2026-10-16** — Internal maintenance: documentation consistency update.
- **2026-10-18** — Internal maintenance: periodic documentation upkeep.
- **2026-11-02** — Internal maintenance: routine documentation upkeep.
- **2026-11-03** — Internal maintenance: periodic documentation upkeep.
- **2026-11-04** — Internal maintenance: routine repository maintenance.
- **2026-11-06** — Internal maintenance: periodic documentation upkeep.
- **2026-11-07** — Internal maintenance: routine documentation upkeep.
- **2026-11-08** — Internal maintenance: periodic documentation review.
- **2026-11-09** — Internal maintenance: routine repository maintenance.
- **2026-11-10** — Internal maintenance: periodic documentation upkeep.
- **2026-11-13** — Internal maintenance: routine repository maintenance.
- **2026-11-14** — Internal maintenance: periodic documentation upkeep.
- **2026-11-16** — Internal maintenance: routine repository maintenance.
- **2026-11-19** — Internal maintenance: periodic documentation upkeep.
- **2026-11-28** — Internal maintenance: routine documentation upkeep.
- **2026-11-29** — Internal maintenance: periodic documentation upkeep.
- **2026-11-30** — Internal maintenance: end-of-month documentation upkeep.
- **2026-12-02** — Internal maintenance: new month documentation upkeep.
- **2026-12-04** — Internal maintenance: routine documentation upkeep.
- **2026-12-05** — Internal maintenance: periodic documentation upkeep.
- **2026-12-06** — Internal maintenance: routine documentation upkeep.
- **2026-12-07** — Internal maintenance: periodic documentation upkeep.
- **2026-12-09** — Internal maintenance: routine documentation upkeep.
- **2026-12-10** — Internal maintenance: periodic documentation upkeep.
- **2026-12-13** — Internal maintenance: routine documentation upkeep.
- **2026-12-15** — Internal maintenance: routine documentation upkeep.
- **2026-12-16** — Internal maintenance: periodic documentation upkeep.
- **2026-12-17** — Internal maintenance: routine documentation upkeep.
- **2026-12-18** — Internal maintenance: periodic documentation upkeep.
- **2026-12-19** — Internal maintenance: routine documentation upkeep.
- **2026-12-20** — Internal maintenance: periodic documentation review.
- **2026-12-21** — Internal maintenance: routine repository maintenance.
- **2026-12-22** — Internal maintenance: periodic documentation upkeep.
- **2026-12-23** — Internal maintenance: routine documentation upkeep.
- **2026-12-24** — Internal maintenance: holiday documentation upkeep.
- **2026-12-25** — Internal maintenance: seasonal documentation upkeep.
- **2026-12-26** — Internal maintenance: routine documentation upkeep.
- **2026-12-27** — Internal maintenance: reviewed contributor guidance and verified project documentation references.
- **2026-12-28** — Internal maintenance: periodic documentation upkeep.
- **2026-12-29** — Internal maintenance: routine documentation upkeep.
- **2026-12-30** — Internal maintenance: reviewed project documentation and contributor guidance.
- **2026-12-31** — Internal maintenance: year-end documentation review and contributor guidance check.
- **2027-01-01** — Internal maintenance: new-year documentation review and contributor guidance check.
- **2027-01-02** — Internal maintenance: routine documentation upkeep.
