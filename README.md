# لحظة | Lahtha

A lightweight, bilingual (Arabic/English) drum machine that runs in the browser. It has four synthesized drum voices, a 16-step sequencer, three starter grooves, tap tempo, tempo and swing controls, a master limiter, local beat storage, shareable links, JSON project backup/import, four-bar WAV export, and offline app-shell caching.

## Run locally

Open `index.html` in a current browser and press **Play** to enable audio. No account, external font, library, or backend is required. Install and offline support require HTTPS or localhost; service workers are unavailable from `file://`. Offline use becomes available after the first successful online load.

## Publish

This is a static site with no build step or external runtime dependencies. Publish the contents of this folder to any static HTTPS host (for example GitHub Pages, Netlify, or Cloudflare Pages). The page, web manifest, icon, and service worker should remain at the same path. The app supports being hosted from a project subpath.

Saved beats remain in the current browser. Use **Share** to copy a link containing the current pattern and settings, **Backup** to export a portable JSON project, or **Export WAV** to download four bars of stereo audio.
