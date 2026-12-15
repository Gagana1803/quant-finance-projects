# Quantitative finance projects

Four self-contained Jupyter notebooks covering portfolio construction, backtesting, risk and derivatives
pricing. Each one goes past the textbook version: an out-of-sample check, a test of the model's assumptions,
or a numerical validation.

| Notebook | Topic | What it adds beyond the basic model |
|---|---|---|
| [`01_portfolio_optimiser`](01_portfolio_optimiser.ipynb) | Markowitz mean-variance optimisation (PyPortfolioOpt) | Ledoit–Wolf covariance shrinkage; max-Sharpe vs min-volatility vs equal weight (1/N) held out of sample from 2024 |
| [`02_backtester`](02_backtester.ipynb) | Event-driven SMA-crossover backtest (Backtrader) | Transaction costs, buy-and-hold benchmark, parameter sweep with in-sample / out-of-sample split to measure overfitting |
| [`03_monte_carlo_var`](03_monte_carlo_var.ipynb) | Monte Carlo Value at Risk and Expected Shortfall | GBM vs Student-t shocks vs historical bootstrap; normality tests (kurtosis, QQ plot) |
| [`04_option_pricing`](04_option_pricing.ipynb) | Black–Scholes vs Monte Carlo option pricing | 95% confidence intervals, antithetic variates, put–call parity check, analytic vs finite-difference Greeks |

## Running

```bash
pip install -r requirements.txt
jupyter notebook
```

Price data comes from Yahoo Finance through `yfinance`. If the download fails (no internet), notebooks 01–03
fall back to simulated prices and print a warning, so the code still runs but the numbers are not real.

## Author

Gagana A — MSc Financial Economics, Manipal Academy of Higher Education. B.Sc. background in computer science
and physics.

See also: [Hawkes order flow in reinforcement-learning execution](https://github.com/<your-username>/hawkes-ppo-execution)
(MSc thesis).
