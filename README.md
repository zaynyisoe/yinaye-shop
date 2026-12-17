# ယဉ်အေး (Yin Aye) Photo Frame Shop

Standalone static website — one `index.html`, no backend, no API keys.
Works on GitHub Pages as-is.

## Features
- Burmese UI, mobile-friendly, warm wood tones
- 16 photo frames (F01–F16) with prices in MMK and stock
- Filter chips: All / Wooden / Rotating / LED / Collage / Wedding
- Search in Burmese or English (e.g. `သစ်သား 4x6`, `LED`, `wedding`)
- Cart with total in MMK
- Photo upload preview inside the selected frame (CSS, client-side only)
- Mic button: Web Speech API (`my-MM`) where available, text search fallback

## Test locally
Open `index.html` in a browser, or:
```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
Note: microphone needs HTTPS (or localhost) and browser permission;
iPhone Safari/Chrome support for Web Speech recognition is limited —
text search always works.

## Publish on GitHub Pages (when ready)
1. Create a GitHub repo, e.g. `yinaye-shop`
2. Push `index.html` (and this README) to the `main` branch
3. Repo Settings → Pages → Source: `main` / root
4. Site appears at `https://<username>.github.io/yinaye-shop/`

Prices/stock are sample data — edit the `PRODUCTS` array in `index.html`.
