# Portfolio | Mohamed Shamil

Site: **[mohamedshamil.justletmeknow.app](https://mohamedshamil.justletmeknow.app/)**

A static site built with HTML, CSS, and vanilla JavaScript. Every page is committed ready to serve, so the site works with no build step. On Vercel, a zero-dependency Node script validates and regenerates the résumé pages from `profile.json`.

## Files

- `index.html`: main portfolio (Home, Selected Work, About, Contact) and the 60-second overview dialog (`?view=quick` or command palette)
- `project-cert-ed.html`: project detail page for Cert-Ed
- `playground.html`: Lab page with browser tools (QR code maker, text lock & unlock)
- `404.html`: fallback page for unknown routes
- `content.json`: content source (profile copy, selected projects, about, skills, contact) prepared for Git-based CMS editing
- `styles.css`: layout, light/dark themes, responsive rules, and print styles
- `script.js`: light/dark theme toggle and contact form (Web3Forms)
- `qr-maker.js`: client-side QR code maker (link, text, Wi-Fi, contact card, WhatsApp, email, phone, SMS; optional logo; PNG/SVG download)
- `crypto-tool.js`: client-side text lock/unlock (AES-256, Base64, hex, URL, SHA-256, Caesar/ROT13)
- `ui.js`: scroll reveal, active-section highlighting, header state, result pulses, and mobile menu
- `quick-view.js`: opens and closes the 60-second summary dialog
- `palette.js`: command palette (`Ctrl+K` or `/`) to jump to sections, projects, tools, or actions
- `egg.js`: hidden note dialog triggered from the footer dot
- `analytics.js`: privacy-friendly page-view counting (no cookies)
- `api/alert.js`: optional serverless webhook alert handler for contact messages and visits
- `profile.json`: JSON Resume v1.2.1 data source for `/profile.json` and generated résumé pages
- `resume.html`: résumé page generated from `profile.json` (`Save as PDF` prints a one-page layout)
- `variants/<slug>.json`: optional tailored résumé data files (same format as `profile.json`), generating `resume/<slug>.html` (`noindex`)
- `scripts/build-resume.mjs`: validates `profile.json` and `variants/*.json`, then renders `resume.html`, the 60-second view in `index.html`, and `resume/<slug>.html`. `scripts/lib/` holds the validator and renderer, `scripts/*.template.html` the templates, `scripts/profile.schema.json` the schema, and `scripts/test/` the test suite
- `robots.txt`, `sitemap.xml`: search-engine indexing configuration
- `favicon.svg`, `og-image.png`: site icon and social preview image

## Run locally

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

## Profile data & build (`profile.json`)

`profile.json` follows [JSON Resume](https://jsonresume.org/schema) **v1.2.1** plus a strict `meta.x-portfolio` block validated against `scripts/profile.schema.json`.

Do not edit `resume.html` or the `profile:quick-view` block in `index.html` by hand; the build script overwrites them from `profile.json` and the templates in `scripts/`.

```bash
node scripts/build-resume.mjs           # validate profile.json and variants/, then write generated pages
node scripts/build-resume.mjs --check   # validate, and fail if a generated page is stale, missing, or orphaned
node --test "scripts/test/*.test.mjs"  # unit and CLI tests (Node 18+)
```

### Keeping committed pages in sync

The GitHub Actions workflow `.github/workflows/regenerate.yml` runs on pushes to `main` touching `profile.json`, `variants/**`, `scripts/**`, or the workflow itself. It runs the test suite, rebuilds generated pages, and commits any changes back with `[skip ci]`.

## Deploy

Vercel serves the repository root as a static site (`vercel.json`):

- `framework: null` and `installCommand: ""` (zero npm dependencies)
- `buildCommand: node scripts/build-resume.mjs`
- `outputDirectory: "."`
- `ignoreCommand` skips redundant rebuilds triggered by the workflow's own `[skip ci]` commit

`.vercelignore` keeps `README.md`, tests, workflows, and repo config files off the public deployment.
