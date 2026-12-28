# vorlexis.github.io

Minimal static website for **Vorlexis**, where I publish focused, practical utilities built independently.

## Files

- `index.html` — Main homepage (zero JavaScript, zero external requests)
- `assets/css/tokens.css` — Color, typography, spacing tokens + self-hosted Inter Variable WOFF2
- `assets/css/styles.css` — Responsive Obsidian Precision layout
- `assets/img/vorlexis-mark.svg` — Geometric V brand mark
- `assets/img/receiptpack-icon.png` — ReceiptPack icon (copied from `receipt-pack/src/icons/icon-128.png`)
- `receiptpack/privacy-policy.html` — Live Microsoft Edge Add-ons privacy policy (**keep URL stable**)
- `robots.txt`, `sitemap.xml`, `favicon.svg` — Basic SEO and icon files

## Preview Locally

```powershell
cd c:\Users\aaree\Documents\ai-tool\vorlexis-site
python -m http.server 4173
```

Then open `http://127.0.0.1:4173/`.

## Common Updates

- **Add the live Microsoft Edge Add-ons URL:** In `index.html`, replace the `.status-note` box inside `<article class="product-card">` and add an `"Install on Microsoft Edge"` `<a class="btn btn-primary">` link pointing to the published store URL.
- **Add a second product:** Duplicate the `<article class="product-card">` block inside `#products` with its icon, verified platform metadata, spec list, and privacy policy link.
- **Deploy:** After verifying changes locally, commit and run `git push origin main`. GitHub Pages rebuilds automatically.
