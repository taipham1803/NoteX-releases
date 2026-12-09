# MewNote: Study Notes & PDF: landing site

Static site (plain HTML/CSS/JS, no build step) for https://taipham1803.github.io/NoteX-releases/

## Structure
- `index.html`, `privacy.html`, `terms.html`, `support.html`, `404.html` - English pages
- `vi/` - Vietnamese versions (same structure)
- `assets/` - `style.css`, `main.js`, app icon, mascot SVGs (`nex*.svg`), `og.svg`
- `.nojekyll`, `robots.txt`, `sitemap.xml`
- `.github/workflows/pages.yml` - deploys the repo root to GitHub Pages

All links are relative, so the site works under `/NoteX-releases/` and when opened from disk.

## TODO before launch
- Replace the `href="#"` App Store badge links (search `TODO: App Store URL`) in `index.html` and `vi/index.html`.
- Rasterize `assets/og.svg` to `assets/og.png` (1200x630).

## Deploy
1. Make this folder the root of the GitHub repo `NoteX-releases`, push to `main`.
2. In the repo: Settings > Pages > Source = "GitHub Actions".
3. The workflow uploads the repo root with `actions/upload-pages-artifact` and publishes with `actions/deploy-pages`.
