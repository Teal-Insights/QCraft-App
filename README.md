# Q-CRAFT Explorer

**A free, open-source reimplementation of the IMF's Quantitative Climate Risk Assessment Fiscal Tool (Q-CRAFT)**

Q-CRAFT Explorer projects long-term fiscal outcomes (2009-2099) under different climate scenarios for 175 countries. It combines IMF World Economic Outlook data, UN population projections, and the IMF's FADCP climate damage estimates to show how warming affects sovereign debt sustainability.

This is not an official IMF product. The Explorer aims for full parity with the original Excel-based tool. This is an initial version. We welcome feedback and contributions.

![Q-CRAFT Explorer, the Baseline tab for Uganda](docs/screenshots/hero.png)

**[Q-CRAFT Explorer v2](https://teal-insights.github.io/QCraft-App/explorer/)** | **[Operating guide](https://teal-insights.github.io/QCraft-App/guide/)** | **[Technical documentation](https://teal-insights.github.io/QCraft-App/docs/)**

Earlier editions: [Shiny Explorer](https://tealinsights.shinyapps.io/q-craft_explorer1/) · [March 2026 companion](https://teal-insights.github.io/QCraft-App/) · [March companion PDF](https://teal-insights.github.io/QCraft-App/Q-CRAFT-Explorer-Companion-Guide.pdf).

## Key features

- **175 countries** with WEO macroeconomic data and UN population projections
- **6 climate scenarios**, the User Guide's own set (Paris, Moderate, High, Hot, Hot adapted, Hot unadapted), built on IPCC SSP scenarios with GDP effects from the FADCP Climate Dataset (Centorrino, Massetti and Tagklis, 2024)
- **Interactive charts** for debt-to-GDP, revenue, expenditure, fiscal balances, and GDP trajectories
- **Adjustable parameters**: demography variant, debt target, fiscal rule, expenditure rigidity
- **Data export** for baseline and all-scenario results (CSV)
- **Verified**: 147 of 147 tested countries achieve perfect baseline parity with the original Excel tool

## Quick start

```bash
uv sync
uv run shiny run apps/qcraft-app/app.py
```

Open http://localhost:8000 in your browser.

### Running it without a network

The Explorer is a static bundle, but it is not a folder you can double-click.
Opening `dist/index.html` from the file system gives a blank page: browsers block
`type="module"` scripts and cross-origin stylesheets under the `file:` scheme, so
nothing loads. Serve the folder instead, which needs no install beyond Python:

```bash
python3 -m http.server 8080 --directory apps/qcraft-web/dist
```

Then open http://localhost:8080. That is the offline route for a training room
with no connection: one command, no network, everything else identical.

## Architecture

The project is a Python monorepo with two main components:

- **`packages/qcraft-engine/`**: seven pure-function engine modules (demography, productivity, inflation, baseline GDP, interest rates, fiscal, climate) that compose into a single `run_pipeline()` call. All functions take and return Polars DataFrames. Fiscal recursion uses explicit year-by-year iteration to ensure correct state dependence.

- **`apps/qcraft-app/`**: Shiny for Python UI with Plotly charts. Five tabs: Baseline (summary cards + debt/revenue/balance charts), Analysis (climate scenario comparison), Climate (GDP impact trajectories), Data (table + CSV export), and Methodology.

Data is extracted from the IMF Q-CRAFT Excel workbook and stored as Parquet files in `data/processed/`.

## Verification

147 of 147 tested countries achieve perfect baseline parity (0.0 percentage point deviation) with the original IMF Excel tool. An additional 25 parameter sensitivity combinations were tested, all passing. Climate scenario parity is confirmed for ratio metrics (debt-to-GDP, revenue, expenditure as percent of GDP) across all tested countries and scenarios.

```bash
uv run pytest tests/        # 198 golden-master tests
uv run pyright packages/qcraft-engine/
uv run ruff check .
```

Full verification results are in `verification-logs/`.

## Documentation

- **[Companion Guide](https://teal-insights.github.io/QCraft-App/)**: what Q-CRAFT computes, how to use the Explorer, how to get involved
- **[Companion Guide (PDF)](https://teal-insights.github.io/QCraft-App/Q-CRAFT-Explorer-Companion-Guide.pdf)**: for offline reading and sharing

## License

[MIT License](LICENSE). The original joint notice for Teal Insights and NatureFinance covers pre-existing contributions. NatureFinance holds copyright in work developed or modified under the Q-CRAFT v2 commission. Teal Insights is the author of that work.

## Credits

A SovTech tool, built by Teal Insights and commissioned by NatureFinance. [Teal Insights](https://tealinsights.com) · [NatureFinance](https://naturefinance.net). Based on the IMF Q-CRAFT methodology: the Q-CRAFT workbook is by the IMF Fiscal Affairs Department (Version 1.0_11-15-2024), documented in Tim, T. and Rahman, J. (2024), *Climate Change Fiscal Risks: User Guide for the Quantitative Climate Risk Assessment Fiscal Tool (Q-CRAFT), Version 1.0*, IMF Fiscal Affairs Department.

We welcome feedback: [lte@tealinsights.com](mailto:lte@tealinsights.com?subject=Q-CRAFT%20Explorer%20Feedback)
