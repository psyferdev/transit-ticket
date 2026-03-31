# Metro Transit PWA

## Overview
A mobile-first Progressive Web App (PWA) for transit tickets. Built with vanilla JavaScript, HTML, and CSS — no framework, no build step, zero dependencies.

## Project Structure
- `index.html` — Main app UI
- `app.js` — All application logic (ticket state, timer, localStorage persistence)
- `styles.css` — Full stylesheet
- `service-worker.js` — Offline-first caching
- `manifest.json` — PWA manifest
- `server.js` — Simple Node.js static file server (for dev environment)
- `icons/` — App icons
- `tests/` — Playwright tests
- `scripts/` — Helper scripts

## Running the App
The app is served via `server.js` (a plain Node.js HTTP server) on port 5000.

**Workflow:** `Start application` → `node server.js`

## Deployment
Configured as a static site deployment. The entire project root is the public directory.

## Tech Stack
- Vanilla JS (ES6+)
- HTML5 / CSS3
- Service Worker (offline support)
- localStorage (state persistence)
- Playwright (tests)
