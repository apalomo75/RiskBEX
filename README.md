# RiskBEX

**An IBEX 35 market risk monitor and historical strategy explorer.**

[Open the public demo](https://riskbex.streamlit.app/) · [View the automated publication workflow](https://github.com/apalomo75/RiskBEX/actions/workflows/cloud-publication.yml)

RiskBEX started as Alejandro Palomo Morales's master's thesis on market regimes and downside risk. It turns that research into an interactive dashboard built around three questions: **What risk regime is the IBEX 35 in now? How might it change next session? How would adjusting exposure have behaved historically versus simply holding the index?**

[![RiskBEX Overview: from market indicators to adaptive exposure, with Expected Shortfall and drawdown illustrations](docs/screenshots/overview.jpg)](https://riskbex.streamlit.app/?view=Overview)

## What you can do in the demo

| Section | What to look for |
| --- | --- |
| **Overview** | Start with the index and the latest published market assessment. |
| **Risk Monitor** | Compare the current regime estimate with the next-session forecast and target exposures. Explore the history behind individual signals and check data freshness. |
| **Performance** | Compare adaptive strategies with Buy & Hold using cumulative returns, drawdowns and risk metrics. Distinguish gross results from results net of modeled costs. |
| **Investment Simulator** | Choose a starting amount, historical period and strategy. Compare the hypothetical capital path with Buy & Hold. |
| **Research & Methodology** | Explore model assumptions, regime transitions, tail-risk analysis and figures from the original thesis. |

## How it works

1. **Estimate today's regime.** A Markov-switching model uses information available through the latest market close to estimate the probabilities of low-, medium- and high-risk regimes.
2. **Forecast the next session.** A frozen XGBoost classifier uses 11 features that describe returns, volatility and downside risk to estimate the next session's regime probabilities. It does not retrain during daily updates.
3. **Translate risk into exposure.** A mapping based on training-sample Conditional Value at Risk (CVaR, also called Expected Shortfall) assigns index exposure to each regime. RiskBEX compares three rules: one based on the current regime, one based on the most likely next regime, and one that weights exposure by forecast probabilities. Signals formed at the close are evaluated against the **following** session, not the session that produced them.

**MAIN** is the production model. **ROBUST** is a separate academic reference and does not drive published signals. The MAIN training cutoff is December 31, 2020; later observations are used for out-of-sample evaluation and updates, not for daily model fitting.

## Model Validation & Backtesting

- **Chronological split.** The MAIN training information cutoff is December 31, 2020. The evaluation uses later observations. At the training boundary, rows whose next-session labels would reach beyond the cutoff are excluded from fitting.
- **Classification.** On 1,357 held-out predictions through April 23, 2026, the frozen MAIN classifier achieved **91.0% accuracy** and **78.7% balanced accuracy**. The report also includes the confusion matrix and **54.5% recall for the stress regime**. This matters because overall accuracy can hide missed stress sessions. These metrics measure agreement with regime labels, not the ability to predict prices or generate returns. [View the classification report](backend/experiments/sprint-1c-causal-v1/main/validation.json).
- **Look-ahead controls.** Rolling features use prices only through the signal date, Markov state probabilities are filtered rather than smoothed with future data, and the CVaR exposure mapping is fitted on training data only. The backtest applies each close's target to the next session's return exactly once.
- **Like-for-like comparison.** Buy & Hold and adaptive strategies are compared on the same realised sessions. The dashboard reports return, drawdown, tail risk and turnover on gross and modelled-cost bases, so lower risk can be weighed against missed gains and trading costs.

[![RiskBEX Performance: historical cumulative growth for Buy & Hold and three adaptive strategies](docs/screenshots/performance.jpg)](https://riskbex.streamlit.app/?view=Performance)

*Illustrative screenshot: gross historical backtest, January 2021 to December 2026. Not live investment performance.*

## Technologies

| Area | Tools and methods |
| --- | --- |
| Quantitative modelling | statsmodels, Markov switching, XGBoost |
| Data processing | Python, pandas, NumPy |
| Risk analytics | VaR, CVaR / Expected Shortfall, drawdown, backtesting |
| Application | Streamlit, FastAPI, Altair |
| Automation | GitHub Actions, Git |

## Engineering milestone: automated market-data publication

The public dashboard is backed by an automated GitHub Actions workflow scheduled **Monday through Friday**. It runs frozen-model regression checks, retrieves eligible IBEX 35 closing data, and publishes a new version only when a new session passes validation. If no new data passes, the last published version stays in place. The dashboard shows the date of the latest published session and its freshness status.

This is an end-of-day workflow, not an intraday feed or a promise to publish at a fixed hour. See the [production run history](https://github.com/apalomo75/RiskBEX/actions/workflows/cloud-publication.yml) and the [current approved data date](https://github.com/apalomo75/RiskBEX/blob/release/streamlit-rc1/cloud/approval.json).

## Repository and local use

The default branch contains the publication workflow and quantitative code; the [Streamlit release branch](https://github.com/apalomo75/RiskBEX/tree/release/streamlit-rc1) contains the public dashboard release and its approved data.

To reproduce a historical signal without downloading data or writing a public update, clone the repository and run the following from a **Python 3.11.14** environment:

```bash
cd backend
python -m pip install -r requirements-docker.lock
python scripts/run_main_offline.py \
  --package model_packages/main-v1 \
  --prices tests/fixtures/sprint2/extended_prices.csv.gz \
  --as-of 2026-05-15
```

The example prints a JSON signal using only prices up to the specified date. For local API and dashboard setup, see the [backend guide](backend/README.md).

- [MAIN model manifest and training cutoff](backend/model_packages/main-v1/manifest.json)
- [Offline engine, signal timing and historical validation](backend/docs/sprint-2.md)
- [Versioned data pipeline and regression checks](backend/docs/sprint-3.md)

## Limitations

Regime labels and model probabilities are estimates. Backtests and simulations are hypothetical; modeled costs do not capture all the frictions of trading a specific instrument. Lower exposure can soften losses, but it can also miss gains and rebounds. RiskBEX is a research and educational tool: it does not place trades or provide investment advice.
