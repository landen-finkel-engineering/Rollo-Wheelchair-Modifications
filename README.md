# 🏆 World Cup Tracker

A phone-friendly web app that tracks the FIFA World Cup 2026 — live scores, group
standings, and the knockout bracket. Installs to your home screen with a gold
trophy icon and works like a native app (full screen, offline shell, cached data).

## Features

- **Matches** — live scores with the match clock, plus today's, upcoming, and
  finished games in your local time zone. Auto-refreshes every minute while a
  match is live.
- **Groups** — standings tables for every group, with qualification spots marked.
- **Bracket** — knockout rounds from the Round of 32 through the Final,
  including penalty-shootout results.
- Live data comes from ESPN's public World Cup scoreboard; the last data you
  loaded is cached on your phone so the app still shows something offline.

## Get it on your phone

The app is a PWA (progressive web app), so it needs to be served over HTTPS once.
The easiest free way is **GitHub Pages**:

1. In this repository on GitHub, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, pick this
   branch, folder `/ (root)`, and save.
3. After a minute, your app is live at
   `https://<your-username>.github.io/<repo-name>/`.

Then install it:

- **iPhone (Safari):** open the URL → tap the **Share** button → **Add to Home
  Screen**. The trophy icon appears on your home screen.
- **Android (Chrome):** open the URL → tap the **⋮** menu → **Add to Home
  screen** (or tap the "Install app" prompt).

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The entire app (UI + logic, no build step) |
| `manifest.webmanifest` | PWA manifest — name, trophy icons, standalone display |
| `sw.js` | Service worker that caches the app shell for instant/offline loads |
| `icons/` | Trophy icon: source SVG plus PNGs (192, 512, maskable, apple-touch) |

## Development

No build step. Serve the folder with any static server and open it:

```sh
npx http-server -p 8080
```
