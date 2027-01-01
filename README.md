# FinSight Allocation Lab

**Multi-Asset Portfolio Risk & Analytics | Python · Streamlit · NumPy · Pandas**

<p align="center">
  <img src="assets/dashboard-preview.svg" alt="Illustrative FinSight Allocation Lab dashboard preview" width="95%">
</p>

## About

FinSight Allocation Lab is a quantitative portfolio analytics application that examines how multiple asset classes behave as one portfolio. It combines allocation controls, covariance-based risk measurement, correlation analysis and asset-level risk attribution in an interactive dashboard.

The project demonstrates portfolio construction concepts relevant to investment research, asset management and market risk analysis. Users can explore reproducible synthetic data or upload their own historical asset-price series, change portfolio weights and inspect how each asset contributes to total portfolio volatility.

*The dashboard graphic above is an illustrative preview, not a screenshot captured from a running application.*

## Key features

- Upload historical prices for multiple assets using CSV.
- Adjust target portfolio weights with 100% allocation validation.
- Calculate annualised portfolio volatility using the covariance matrix.
- Measure marginal and component volatility contribution for each asset.
- Attribute total portfolio risk using Euler decomposition.
- Visualise portfolio growth, drawdown and asset-return correlations.
- Calculate diversification ratio and Herfindahl–Hirschman Index (HHI) concentration.
- Export asset-level risk attribution as CSV.
- Validate inputs and test core risk calculations with Pytest.

## Dashboard metrics

| Metric | Description |
|---|---|
| Annualised return | Compounded portfolio return scaled to the selected annualisation period |
| Annualised volatility | Standard deviation of portfolio returns, annualised |
| Sharpe ratio | Annualised mean return divided by annualised return volatility |
| Maximum drawdown | Largest peak-to-trough decline in portfolio growth |
| Risk contribution | Each asset's share of total portfolio volatility |
| Diversification ratio | Weighted standalone volatility divided by portfolio volatility |
| HHI concentration | Sum of squared portfolio weights |

## Technology

- **Python** — core application and analytics
- **Pandas / NumPy** — time-series processing and numerical calculations
- **Streamlit** — interactive dashboard
- **Plotly** — interactive charts
- **Pytest** — automated unit tests

## Run locally

```bash
git clone https://github.com/VeerPol/finsight-allocation-lab.git
cd finsight-allocation-lab
python -m venv .venv
```

Activate the environment:

```powershell
.venv\Scripts\Activate.ps1
```

```bash
source .venv/bin/activate
```

Install dependencies and launch the dashboard:

```bash
pip install -r requirements.txt
streamlit run app.py
```

Run the test suite:

```bash
pytest -q
```

## CSV input format

Provide one row per date, a `date` column, and one positive price column for each asset.

```csv
date,US_Equity,Gov_Bonds,Gold,REITs
2024-01-02,100.00,100.00,100.00,100.00
2024-01-03,101.20,100.10,100.55,101.10
```

At least two assets and three valid price observations are required. Dates must be unique, and prices must be positive and complete.

A sample input file is included as [sample_prices.csv](sample_prices.csv).

## Methodology

Let **w** represent the vector of portfolio weights and **Σ** the annualised covariance matrix of asset returns.

- Portfolio variance: **wᵀΣw**
- Portfolio volatility: **σp = √(wᵀΣw)**
- Marginal contribution to volatility: **(Σw)i / σp**
- Component contribution: **wi × (Σw)i / σp**
- Percentage risk contribution: component contribution divided by portfolio volatility
- Diversification ratio: weighted average standalone asset volatility divided by portfolio volatility
- HHI concentration: sum of squared portfolio weights

Euler risk contributions reconcile to 100%, subject to floating-point rounding.

## Repository structure

```text
finsight-allocation-lab/
├── app.py
├── risk_engine.py
├── requirements.txt
├── sample_prices.csv
├── README.md
├── assets/
│   └── dashboard-preview.svg
├── tests/
│   └── test_risk_engine.py
└── .github/
    └── workflows/
        └── python-tests.yml
```

## Limitations

- Demonstration data is synthetic and is not a market-data feed.
- Historical covariance and volatility can change across market regimes.
- The application does not perform currency conversion, corporate-action adjustment or missing-data imputation.
- Results are sensitive to the selected sample period and input quality.
- This educational project does not provide investment advice or trading recommendations.

## Roadmap

- [x] Multi-asset portfolio risk engine
- [x] Euler volatility risk attribution
- [x] Correlation and drawdown analytics
- [x] Interactive allocation dashboard
- [ ] Rolling correlation and factor exposure analysis
- [ ] Historical stress testing and scenario analysis
- [ ] Constrained portfolio optimisation and efficient frontier

## Disclaimer

FinSight Allocation Lab is an educational software project. It is not investment advice and should not be used as the sole basis for investment decisions.

## License

MIT License.
