# Physics Study Hub — Ready-to-Upload PWA Package (v27)

This folder contains everything needed to deploy **Physics Study Hub (Grades 9–12)** as an offline-ready Progressive Web App (PWA) or wrap it later in Android Studio (TWA / WebView / Capacitor).

## Folder Contents
- `index.html` — Main app (all 25 units, 189 concepts, 40 Full Interactive Lessons, quizzes, worksheets, 60-MCQ exam blueprint, labs, glossary, and progress tracker)
- `manifest.json` — Web app manifest (name, theme color `#4f46e5`, background `#f8fafc`, standalone display, icons)
- `sw.js` — Offline-first service worker (precaches the app shell and caches Tailwind/font assets at runtime)
- `icons/` — App icons (`icon-192.png`, `icon-512.png`, `maskable-512.png`, and `icon.svg`)

## Important Note on Testing Offline
Browsers only activate Service Workers over **HTTPS** or **`http://localhost`** (not `file://`).

To test offline locally before uploading:
1. Open a terminal inside this folder.
2. Run: `python3 -m http.server 8080`
3. Open `http://localhost:8080` in Chrome/Edge **once while online** so `sw.js` caches the app shell, Tailwind CSS, and fonts.
4. DevTools → Network → check **Offline**, then reload — the app continues working cleanly!

## Ready-to-Upload Hosting (Free HTTPS)
- **Netlify Drop:** Drag and drop this entire folder onto https://app.netlify.com/drop
- **GitHub Pages:** Upload all files in this folder to the root of a repository and enable Pages in Settings.
- **Vercel / Cloudflare Pages:** Deploy the folder as a static site (no build command needed).

## Next Step: Android Studio / APK
Once hosted over HTTPS, you can generate an Android app (`.aab`/`.apk`) using:
- **Bubblewrap CLI (TWA):** `npx @bubblewrap/cli init --manifest=https://your-site.example/manifest.json`
- **PWABuilder:** Paste your hosted URL at https://www.pwabuilder.com
- **Android Studio WebView:** Copy this folder into `app/src/main/assets/` and load `index.html` (enable JavaScript and DOM Storage in WebSettings).
