# Anvera

Independent AI and quantitative research initiative exploring financial intelligence, mathematical modeling, and scientific discovery.

## Live website

https://anvera-ai.vercel.app/

## Repository contents

- `index.html` — Anvera homepage with research divisions, agenda, platform concept, and roadmap.
- `discovery/index.html` — Discovery v0.4, a local-first workspace for research briefs, source records, CSV analysis, and experiment logs.

Both pages are buildless HTML/CSS/JavaScript and can be served locally with `python3 -m http.server 8000`.

The previous Discovery v0.3 PDF/analysis prototype remains available at `/discovery/lab/` in the Vercel deployment. Its source is not yet checked into this repository.

## Notes

- Discovery uses browser localStorage for research records. Data is specific to the browser/device and should be exported for backups.
- The CSV analysis is descriptive; outputs do not constitute investment recommendations.
- Product roadmaps and illustrative performance figures are concepts, not live research results.
