# Netflix Ads Portfolio

Forecasts Netflix ad inventory and optimizes CPM pricing in a Streamlit dashboard.

**Status:** Portfolio prototype | **Stack:** Python, Streamlit, Prophet | **Run:** `streamlit run app.py`

[Core Capabilities](#core-capabilities) · [How It Works](#how-it-works) · [Quickstart](#quickstart) · [Project Structure](#project-structure)

## Core Capabilities

* **Inventory forecasting**: Trains a Prophet model on generated daily inventory and forecasts the days ahead with confidence intervals.
* **Pricing optimization**: Sets CPM prices from inventory levels, demand signals, and seasonal adjustments.
* **Scenario comparison**: Projects revenue under fixed pricing beside revenue under optimized pricing.
* **Dashboard views**: Presents forecasting, pricing, analytics, and model detail tabs in Streamlit with Plotly charts.

## How It Works

All data comes from the included synthetic generator. The project models the shape of an ads inventory problem and does not use Netflix data.

### Data generation

The generator builds daily inventory, sold and available impressions, CPM values, content demand curves, and advertiser segments. Seasonal patterns for holidays and summer are baked into the generated series.

### Forecasting

The forecaster wraps Prophet with train, forecast, and evaluate methods. Evaluation reports mean absolute error, mean absolute percentage error, and R squared on the generated series.

### Pricing

The optimizer searches for the CPM that maximizes projected revenue under demand elasticity and seasonal factors. A projection helper compares fixed and optimized price schedules week by week.

## Quickstart

Install the packages, then start the dashboard.

```bash
pip install -r requirements.txt
streamlit run app.py
```

The dashboard opens at `http://localhost:8501`. Sidebar controls adjust the forecast horizon and the base CPM.

## Project Structure

```text
data_generator.py      Synthetic inventory and demand data
forecasting_model.py   Prophet forecasting wrapper
pricing_optimizer.py   CPM optimization and revenue projection
app.py                 Streamlit dashboard
requirements.txt       Python dependencies
README.md              This file
```

## Limits And Next Steps

* **Synthetic inputs**: Forecast accuracy and revenue comparisons describe generated data, so they do not estimate real ad revenue.
* **Next step**: Record one full run with its settings and metrics in the repo so the dashboard numbers can be checked.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
