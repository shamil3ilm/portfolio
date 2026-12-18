# Portfolio | Mohamed Shamil

Site: **[mohamedshamil.justletmeknow.app](https://mohamedshamil.justletmeknow.app/)**

Built with HTML, CSS, and JavaScript with zero npm dependencies. Pages are committed ready to serve, and Vercel runs a Node build script to validate `profile.json` and keep generated pages in sync.

## Structure

- `index.html`: main portfolio (`Home`, `Selected Work`, `About`, `Contact`) and `?view=quick` summary dialog
- `project-cert-ed.html`: Cert-Ed project detail page
- `playground.html`: Lab page with browser tools (`qr-maker.js`, `crypto-tool.js`)
- `404.html`: fallback page for unknown routes
- `content.json`: structured content source prepared for Git-based CMS editing
- `profile.json`: JSON Resume data source used by `scripts/build-resume.mjs`
- `resume.html`: résumé page generated from `profile.json` (plus optional `variants/*.json` pages in `resume/`)
- `styles.css`: layout, light/dark themes, and print styles
- `script.js`, `ui.js`, `quick-view.js`, `egg.js`: theme toggle, contact form, scroll/menu behavior, and dialogs
- `analytics.js`, `api/alert.js`: cookie-free analytics and optional webhook alerts
- `scripts/`: `build-resume.mjs`, `profile.schema.json`, HTML templates, and `scripts/test/`

## Run locally

Open `index.html` in a browser, or serve the root folder:

```bash
python -m http.server 8000
```

## Build & test

Requires Node 18+:

```bash
node scripts/build-resume.mjs           # validate profile.json and regenerate resume.html + quick-view
node scripts/build-resume.mjs --check   # validate and check that generated pages are up to date
node --test "scripts/test/*.test.mjs"  # run unit and CLI tests
```

Do not edit `resume.html` or the `profile:quick-view` block in `index.html` by hand; `build-resume.mjs` overwrites them from `profile.json`.

## Deploy

Configured in `vercel.json` to serve the repository root and run `node scripts/build-resume.mjs`. The GitHub Actions workflow `.github/workflows/regenerate.yml` runs tests and commits updated generated pages on pushes touching `profile.json`, `variants/**`, or `scripts/**`. `.vercelignore` excludes docs, tests, and workflows from deployment.
