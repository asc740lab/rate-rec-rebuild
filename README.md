# Rate Rec Rebuild

An ASC 740 practice game. You rebuild the effective tax rate reconciliation from a set of facts: decide what belongs in the rec, compute each tax effect, assign the ASU 2023-09 category, and tie to the reported provision.

It runs as a home-screen web app. It works offline after the first visit and saves your puzzle if you close the app.

## Files

- `index.html`: the game
- `manifest.webmanifest`: the app name, icon and standalone display
- `sw.js`: offline caching
- `*.png`: the home-screen icons

## Deploy on GitHub Pages

1. Create a public repo named `rate-rec-rebuild` under `asc740lab`.
2. Upload every file in this folder to the repo root.
3. Go to Settings → Pages → Build and deployment. Choose "Deploy from a branch," then `main` and `/ (root)`, and save.
4. After a minute or two the app is live at `https://asc740lab.github.io/rate-rec-rebuild/`.

## Install on iPhone

Open the link in Safari, tap Share → Add to Home Screen, and launch it from the icon.

## Shipping an update

Change `VERSION` in `sw.js` (for example to `rate-rec-v2`) whenever you change `index.html`. That way installed copies pick up the new version.
