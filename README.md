# Anvera

Anvera is an independent AI and quantitative research initiative exploring financial intelligence, mathematical modeling, and scientific discovery.

**Website:** https://anvera-ai.vercel.app/

## Products

- **Homepage** (`index.html`): research divisions, agenda, roadmap, and links to working tools.
- **Discovery v0.5** (`discovery/index.html` and `discovery/product.js`): local-first research workspace with projects, evidence tracking, experiment logs, structured research coaching, CSV statistics, backtesting, and workspace backup/restore.
- **Original Discovery v0.3**: preserved on the deployed site at `/discovery/lab/` for its PDF research tools. Its source is not yet included here.

## Quant Lab

Import positive historical closing prices as CSV, configure fast/slow moving average windows, set transaction cost in basis points, and run a long-or-cash backtest. The signal uses prior-observation prices to avoid simple look-ahead, with simulated performance and a buy-and-hold comparison. Export results as CSV. A synthetic sample dataset is available for demonstration.

This is research software, **not** a brokerage or a live trading system. Simulations omit slippage beyond the configured cost, dividends, taxes, financing and other market frictions. Do not treat results as trading recommendations.

## Research Coach

The coach is a **transparent, deterministic rule-based planning assistant**, not an externally hosted or trained language model. It suggests hypotheses, methods, baselines, metrics, and validity checks, which require researcher review.

## Data and development

Research notes and run summaries use browser localStorage. Download workspace JSON backups regularly, especially before changing devices or clearing browser data. No account sync or server persistence is implemented.

Run locally with `python3 -m http.server 8000` and open `/` or `/discovery/`. No build tools or credentials are needed.
