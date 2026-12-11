# Dossier de Compétences — Project Context

## What this is

Personal portfolio / CV website for Vincent Fraillon (Data & AI Engineer, freelance).
Deployed as a static React app on Cloudflare Pages at:

- **FR**: https://cv.fraillon.com
- **EN**: https://resume.fraillon.com

The site auto-detects language from the subdomain (`cv.` → FR, `resume.` → EN).

## Repo structure

```
dossier-competences/
├── deploy/                          # Vite + React 19 project (source of truth)
│   ├── src/App.jsx                  # Main component — all content lives here (bilingual)
│   ├── vite.config.js
│   └── dist/                        # Build output
├── generate_pdf.py                  # Playwright script to export website → one-pager A4 PDFs
├── Vincent_Fraillon_Resume.pdf      # EN one-pager (generated)
├── Vincent_Fraillon_CV.pdf          # FR one-pager (generated)
├── CONTEXT.md                       # This file
└── CLAUDE.md                        # Claude Code / Cowork instructions
```

## How to generate PDFs

`scripts/generate_cv_pdfs.py` uses ReportLab to generate both one-page A4 PDFs directly in `deploy/public/` and copies them to the repo root:

```bash
uv run --with reportlab python3 scripts/generate_cv_pdfs.py
```

## How to build & deploy

**Important**: After the June 2026 Cloudflare account migration, `fraillon.com` lives on the **personal Cloudflare account** (`e895da33f6beb3b63d4f2b64d126fe67`).

- **Production (`cv.fraillon.com`, `resume.fraillon.com`, `resume-fraillon-bqp.pages.dev`)**: Direct Upload Pages project `resume-fraillon` on the personal Cloudflare account (`Git Provider: No`).
  - Staging deploy: `wrangler pages deploy deploy/dist --project-name=resume-fraillon --branch=staging`
  - Production deploy: `wrangler pages deploy deploy/dist --project-name=resume-fraillon --branch=main`
- **Company mirror (`resume-fraillon.pages.dev`)**: GitHub-connected Cloudflare Pages project (`chiptuned/resume-fraillon`, `main` → `npm run build` in `deploy/` → `dist/`). Pushing to `origin main` updates this mirror.

To test locally:
```bash
cd deploy
npm install
npm run dev      # dev server
npm run build    # production build → dist/
```

## Key content decisions

- **No long bio** in PDF — replaced with one-sentence intro
- **Current experience**: Founder at q4o (company created May 2026, full-time activity since September 2026); Lirone Solutions mission (2026, custom B2B CRM from scratch replacing legacy CRM, migrating all sales portfolios, with Generative AI capabilities — conversational assistant, syntheses, automated follow-ups); VP Data Engineering at Isskar, October 2024–March 2026; Lead Data Engineer at Theodo Data & AI, September 2022–May 2024 (ESN where missions were delivered and 10 Data Engineers coached).
- **Temporary highlight stars (`★`)**: Currently set on Lirone Solutions, Colisée, and Carrefour (temporarily replacing the GAMBIT star).
- **Client naming**: Use `Carrefour` (not `Carrefour Links`). Lirone Solutions is a caution client (no confidential client figures, no client employee names, no unverified metrics, no logo).
- **Current positioning**: AI applications and production delivery, combining Python, C++, SQL, prompt design, product framing, team leadership, and Lean methods.
- **Important**: Vincent was NOT VP Engineering at Theodo — he was VP Data Engineering at Isskar (`10/2024–03/2026`). Theodo Data & AI (`09/2022–05/2024`) was an earlier Lead Data Engineer role.
- **Cedrus description**: "Python engine generating PowerPoint reports from Power BI data" (not "Power BI → PowerPoint")
- **Removed from descriptions**: "(LBO model)" from Colisée, "(5 months FTE)" / "(5 mois ETP)" from Saint-Gobain
- **No footer** in PDF
- **Email**: vincent@q4o.com

## Tech stack (website)

- React 19 + Vite
- Lucide React icons
- No external CSS framework — inline styles
- Dark/light mode toggle
- FR/EN language toggle
- Expandable "How?" / "Comment ?" sections per project

## Owner

Vincent Fraillon — vincent@q4o.com
