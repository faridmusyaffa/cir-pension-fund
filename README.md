# Cox-Ingersoll-Ross (CIR) Stochastic Interest Rate Model for Pension Fund Valuation

A stochastic interest rate model calibrated on historical Bank Indonesia (BI) rate data and used to forecast long-horizon interest rates — directly applicable to discounting pension fund liabilities under realistic, time-varying rate assumptions.

## Background

This project is extracted and cleaned up from my undergraduate thesis: *"Determination of Normal Cost and Actuarial Liability of Pension Funds Using the Individual Level Premium Method with Cox-Ingersoll-Ross Interest Rate"* (Universitas Brawijaya, Actuarial Science).

Traditional pension fund valuation often assumes a constant discount rate over the entire liability horizon — sometimes 50+ years. This understates risk: real interest rates fluctuate, and that fluctuation materially affects the present value of long-dated obligations. The CIR model addresses this by modeling interest rates as a mean-reverting stochastic process that (under the right conditions) always stays non-negative — a more realistic and risk-aware foundation for actuarial valuation.

## What's in this notebook

1. **Parameter estimation** — calibrating $k$ (mean reversion speed), $\theta$ (long-run mean), and $\sigma$ (volatility) from 10 years of historical BI-rate data using discretized regression
2. **Feller condition check** — validating that the calibrated parameters guarantee a non-negative rate process
3. **In-sample validation** — simulating the historical period and comparing to actual data via MAPE (achieved **9.16%** MAPE)
4. **Long-horizon forecast (2024–2090)** — projecting interest rates over a pension-relevant time horizon
5. **Actuarial interpretation** — connecting the model output back to its implication for Normal Cost and Actuarial Liability estimation

## Key Result

The calibrated CIR model reproduces historical BI-rate movements with a **Mean Absolute Percentage Error of 9.16%**, validating its use for forward-looking liability discounting. The long-run mean reversion level (θ) calibrated from the data is consistent with observed historical rate behavior.

## Tech Stack

- Python (NumPy, Pandas, Matplotlib, SciPy, statsmodels)
- Jupyter Notebook

## Repository Structure

```
cir-pension-fund/
├── notebooks/
│   └── cir_interest_rate_model.ipynb
├── outputs/
│   ├── cir_validation.png
│   └── cir_forecast_2024_2090.png
└── README.md
```

## How to Run

```bash
pip install numpy pandas matplotlib scipy statsmodels jupyter
jupyter notebook notebooks/cir_interest_rate_model.ipynb
```

## Limitations & Future Work

- The forecast shown is a single simulated path; a production actuarial valuation would run a full Monte Carlo simulation (thousands of paths) to capture the distribution of outcomes, not a single trajectory
- Parameter estimation here uses 10 annual observations — more granular (e.g. monthly) historical data would improve calibration precision
- Could be extended to directly compute Normal Cost and Actuarial Liability under the Individual Level Premium method, as done in the full thesis

---

**Author:** Farid Ahmad Musyaffa — Actuarial Science, Universitas Brawijaya
