# BuildTrack LK

A Tamil-English construction project and financial tracker for Sri Lankan construction projects, using LKR.

## Features

- Multi-project management
- Contract value and client payment tracking
- Material bills and supplier expenses
- Subcontractor payment tracking
- Extra labour and site overhead expenses
- Project dashboard and recent transaction ledger
- CSV/Excel-compatible export and print reports
- JSON backup and restore
- Local browser storage so entries persist on the same device and browser

## Run locally

Open `index.html` in a modern browser, or serve this folder with any static web server.

## Data and cloud sync

By default, the app stores data in the browser's local storage on the current device/browser. The original Firebase integration is retained for deployments where the Firebase runtime configuration and authentication token are supplied by the hosting environment. A normal static GitHub Pages deployment does not automatically configure Firebase.

## Deployment

Enable GitHub Pages in the repository settings and select the `main` branch with the `/ (root)` folder. The app will then be served from the repository's `index.html`.

## Technology

- HTML, CSS, and JavaScript
- Tailwind CSS CDN
- Lucide icons
- Firebase Web SDK (optional cloud-sync integration)
