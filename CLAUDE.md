# CLAUDE.md

## Project overview

Bilingual portfolio/CV website for Vincent Fraillon (Data & AI Engineer).
- **FR**: https://cv.fraillon.com
- **EN**: https://resume.fraillon.com

## Deployment

- **Live custom domains (`cv.fraillon.com`, `resume.fraillon.com`)**: Served by the **personal Cloudflare account** (`e895da33f6beb3b63d4f2b64d126fe67`), Direct Upload Pages project `resume-fraillon` (`resume-fraillon-bqp.pages.dev`). Deploy staging with `--branch=staging` and production with `--branch=main`:
  ```bash
  cd deploy && npm run build
  CLOUDFLARE_API_TOKEN="$CLOUDFLARE_API_TOKEN_NEW" CLOUDFLARE_ACCOUNT_ID="e895da33f6beb3b63d4f2b64d126fe67" \
    /Users/vincentfraillon/repos/q4o-io-client-portal/node_modules/.bin/wrangler pages deploy deploy/dist --project-name=resume-fraillon --branch=main
  ```
- **Company account mirror (`resume-fraillon.pages.dev`)**: Cloudflare Pages Git integration on `main` (`npm run build` in `deploy/` → `dist/`). Push to `origin main` updates this mirror automatically.

## Key files

- `deploy/src/App.jsx` — All content and UI. Both languages live here.
- `deploy/vite.config.js` — Vite config (React plugin only)
- `deploy/public/` — Static assets (favicon, PDFs)
- `scripts/generate_cv_pdfs.py` — ReportLab script that generates the bilingual one-page CV PDFs
- `CONTEXT.md` — Full project context (content decisions, PDF generation, etc.)

## Tech stack

React 19, Vite, Lucide React icons, inline CSS (no framework).
Dark/light mode + FR/EN toggle based on subdomain.

## Common tasks

**Edit site content**: Modify `deploy/src/App.jsx`, push to `main`.

**Regenerate PDFs** (via `uv` with ReportLab):
```bash
uv run --with reportlab python3 scripts/generate_cv_pdfs.py
```
The script writes the two PDFs to `deploy/public/` and copies them to the repo root.

**Local dev**:
```bash
cd deploy && npm install && npm run dev
```

## Important notes

- Language detection uses subdomain: `cv.` → FR, `resume.` → EN
- Vincent was NOT VP Engineering at Theodo — that was at Isskar (`10/2024–03/2026`); at Theodo Data & AI (`09/2022–05/2024`) he was Lead Data Engineer and coached 10 Data Engineers
- Cedrus description: "Python engine generating PowerPoint reports from Power BI data"
- Use `Carrefour` (not `Carrefour Links`)
- Temporary stars (`★`) currently highlight Lirone Solutions, Colisée, and Carrefour
