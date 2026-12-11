# FrameLead Media — GitHub Pages Site

Ready-to-publish static landing page for **FrameLead Media** (`frameleadmedia@gmail.com`).

## 3-Step GitHub Pages Deploy
1. Create a public GitHub repo (e.g., `framelead-media`).
2. Upload `index.html` and the `assets/` folder from this zip directly to the root of your repo.
3. Go to **Settings → Pages → Source: Deploy from a branch (`main` / `/root`) → Save**. Your live site will be up in ~60 seconds.

## Adding Your Luxury Coat Video (`1000126805.mp4`)
- Compress `1000126805.mp4` under `20 MB` (GitHub's fast-load sweet spot) and save it as `assets/coat-ad.mp4`.
- In `index.html`, find `id: 'slot-6'` inside `PORTFOLIO_SLOTS` and change:
  - `hasEmbeddedVideo: true,`
  - `videoSrc: 'assets/coat-ad.mp4',`
  - `statusLabel: 'LIVE LOOPING VIDEO',`
