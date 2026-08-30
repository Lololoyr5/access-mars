# Access Mars — Base44 dev environment

## What this is
Static WebVR frontend (NASA/JPL/Google "Access Mars"). No backend, no database, no external services/secrets. A-Frame + Three.js + browserify.

## Toolchain (old, 2017-era)
- Dev server: **budo** (browserify live-reload), bundles `src/js/vr.js` → served at `/js/vr.js`.
- CSS: **node-sass 4.5.3** compiles `src/scss/main.scss` → `public/css/vr.css`.
- These packages require **Node 8** (node-sass 4.5.3 has no binary for newer Node). The compose uses `node:8`.

## Running
```
docker compose -f docker-compose.base44.yml up -d
```
- A one-shot `install` service runs `npm install && npm run build-css` first (writes `node_modules` and `public/css/vr.css` into the bind mount), then the `web` service starts budo on port 3000 bound to 0.0.0.0.
- Source is bind-mounted, so edits hot-reload via budo's live reload. CSS changes require re-running `npm run build-css` (restart the `install` service or run it in the web container).

## Verifying it works
- `curl -sf http://localhost:3000/` returns the index.html.
- `/js/vr.js` returns the live browserify bundle (not a prebuilt file) — confirms the dev edit loop is live.
- budo has no host allowlist; the external preview Host header is accepted.

## No secrets
No external credentials are needed.
