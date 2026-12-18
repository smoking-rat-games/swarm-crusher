# Swarm Crusher

Vertical, touch-controlled mech roguelite. Bounce rounds into an endless bug horde.

Play: open the GitHub Pages URL on your phone.

## Offline / install
- The game is one self-contained `index.html` (font embedded, no external requests).
- A service worker caches everything on the first visit, so it plays with no connection afterwards.
- **iPhone:** Safari → Share → **Add to Home Screen**. Launches fullscreen like an app.
- **Android:** Chrome → menu → **Install app**.

## Deploy to GitHub Pages
1. Push these files to the root of a repository (`main` branch).
2. Repository → **Settings → Pages** → Source: **Deploy from a branch**, Branch: `main`, folder `/ (root)`.
3. After a minute the game is at `https://<owner>.github.io/swarm-crusher/`.

## Updating
Replace `index.html` and change the `CACHE` name in `sw.js` (any new value). Installed copies pick up the new version on the next launch while online.

Progress is saved in the browser (localStorage) per site, so saves from other copies of the game don't carry over.
