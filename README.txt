# YouTube Visual Studio — Installable PWA

## Files
- `index.html` — mobile-first app
- `manifest.webmanifest` — install metadata
- `sw.js` — offline caching
- `icons/` — app icons

## Important: installation requires HTTPS
A PWA cannot be installed from a downloaded `file://` HTML file. Upload these files to an HTTPS host (for example GitHub Pages, Netlify, or your own website).

## Install on Android (Chrome)
1. Open the hosted HTTPS app URL in Chrome.
2. Open Chrome's ⋮ menu.
3. Tap **Install app** or **Add to Home screen**.
4. Confirm. The app will appear on the phone's home screen and open in standalone mode.

The first online visit registers the service worker and caches the app for offline use. No API key or payment is needed.
