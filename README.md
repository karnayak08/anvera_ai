# Anvera

An independent AI and quantitative research initiative building software for scientific inquiry, data analysis, and historical strategy research.

**Live:** https://anvera-ai.vercel.app/ · **Discovery:** https://anvera-ai.vercel.app/discovery/

## Features

- Research projects, briefs, evidence library, experiment logs, and Markdown export.
- CSV data laboratory with summary statistics and charting.
- Quant Lab: moving-average backtesting, transaction costs, benchmark comparison, return/drawdown/Sharpe metrics, preset comparison, downloadable results and locally saved run history.
- Research Coach: deterministic, discipline-specific research planning and methodological critique. **This is not a generative AI model.**
- Workspace portability: browser-local storage, JSON backup and restore.
- How-it-works guide and in-product explanations of research methods and quantitative metrics.

## Technical notes

The static site is written in HTML/CSS/JavaScript. Run locally with `python3 -m http.server 8000`.

The original Discovery PDF workspace remains deployed at `/discovery/lab/` (source not yet present here).

Quant Lab runs historical simulations, not live trades. The synthetic sample is for demonstration only. Daily Sharpe annualization assumes 252 trading periods/year, zero risk-free return, and ignores taxes, dividends, financing, and many real-world frictions. Backtests cannot predict future returns.

Research data and run summaries are stored in the user's browser, not synchronized across devices. Export backups regularly.
