# Ashish Pandey

**Energy systems optimization engineer: battery storage, German power markets, forecasting**

Munich, Germany · [LinkedIn](https://www.linkedin.com/in/reachashish/) · [connectashish28@gmail.com](mailto:connectashish28@gmail.com)

I build Python software that forecasts power prices and load, and decides when a battery or a flexible site should buy, store or sell power.

- **Now:** Energy Systems Optimization Engineer at EnopAI in Munich. I work on behind-the-meter optimization: solar power, batteries and EV charging as assets in one optimization problem.
- **Exploring:** [MiSpeL](https://www.bundesnetzagentur.de/DE/Fachthemen/ElektrizitaetundGas/ErneuerbareEnergien/EEG_Aufsicht/MiSpeL/artikel.html), the German rules for storage and EV charging points in the power market, and what they mean for behind-the-meter assets.
- **Before:** analytics for grid-scale batteries at Entrix, machine learning research at TH Ulm, and R&D at DENSO.
- **Degree:** Master's in Energy Science, Ulm University.

## Selected projects

### [German day-ahead forecast](https://github.com/connectashish028/german-day-ahead-forecast)

Forecasts tomorrow's German power load and price every day, with a P10–P90 band.

- The new price model has a **21 % lower average error** than "same price as the day before" (32.6 against 41.5 EUR/MWh). This is a replay of 197 days in 2026, with only the data that was public before the auction.
- A daily job updates the data, scores the last day and fails visibly when a forecast is missing or old.
- XGBoost · TensorFlow · FastAPI · GitHub Actions · **[Interactive chart](https://connectashish028.github.io/german-day-ahead-forecast/)**

### [Battery and industrial energy optimizer](https://github.com/connectashish028/industrial-energy-optimiser)

Plans a 10 MW battery, or a large industrial consumer, against German power prices.

- Battery: linear program with state-of-charge limits, for day-ahead, FCR and aFRR capacity. It compares the income from a forecast with the best possible income. The reserve prices are representative values, not live data.
- Industrial site: mixed-integer program (MILP) that moves a flexible process to the cheapest hours.
- Also has rolling re-optimization (MPC), a risk measure (CVaR) and a battery wear cost.
- linopy · HiGHS · FastAPI · React/TypeScript · MLflow

### [Redispatch in Schleswig-Holstein](https://github.com/connectashish028/redispatch-forecast)

Shows where and when the grid operator tells power plants to change their output, and which conditions drive it.

- Covers 175 substations, with a data update every day.
- LightGBM models for the next 1, 6 and 24 hours. SHAP values explain each day.
- LightGBM · SHAP · Streamlit · GitHub Actions · **[Live app](https://redispatch-forecast-project.streamlit.app/)**

### [Home battery fleet diagnostics](https://github.com/connectashish028/lfp-residential-fleet)

Measures battery aging from years of field data: 10 home storage systems with LFP and NMC-family cells, from an open research dataset.

- Publishes an aging result only when it passes a reliability check. LFP cells often fail it, because their voltage curve is very flat.
- DuckDB · Parquet · Streamlit · pytest

**Also:** [state-of-charge estimation](https://github.com/connectashish028/BMS_SOC_Estimation) on measured data from a 14 kWh LFP battery.

## Skills

| Area | Tools and topics |
|---|---|
| Optimization | MILP and LP, MPC, linopy, HiGHS, PuLP |
| Forecasting | XGBoost, LightGBM, LSTM, quantile forecasts, backtests without future data |
| Energy | Day-ahead and intraday markets, FCR, aFRR, redispatch, behind-the-meter sites, EV charging, battery dispatch, state of charge and aging |
| Software and data | Python, SQL, pytest, CI/CD, Docker, FastAPI, AWS (ECS, S3, Athena), DuckDB, InfluxDB |
| Dashboards | Grafana, Superset, Streamlit, Plotly |

## Contact

I like to talk about battery optimization, power trading and energy forecasts. Write to me on [LinkedIn](https://www.linkedin.com/in/reachashish/) or by [email](mailto:connectashish28@gmail.com).
