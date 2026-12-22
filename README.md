# equity-pairs-trading
Quantitative research comparing Static OLS, Rolling OLS and Kalman Filter hedge-ratio models for equity pairs trading.
Equity Pairs Trading: Static OLS vs Rolling OLS vs Kalman Filter
A quantitative research project comparing three hedge-ratio estimation methods in a market-neutral pairs-trading framework, using Coca-Cola (KO) and PepsiCo (PEP) as the case study.

The central question is whether a more adaptive hedge-ratio model improves the risk and return characteristics of a pairs-trading strategy relative to a static OLS benchmark.
Research outcome: None of the three models generated a positive net return in the 2023–2025 out-of-sample test. The Kalman Filter had the smallest loss and maximum drawdown, but also the highest turnover and transaction costs. The statistical tests did not confirm cointegration for KO–PEP at the 5% significance level. These results are reported as observed, not presented as a profitable trading system.

Project overview
Pairs trading is a relative-value strategy that takes opposing positions in two related securities when their price relationship deviates from an estimated equilibrium. The strategy depends on the quality and stability of the hedge ratio, the behaviour of the spread, and the costs of entering, maintaining, and exiting positions.

This project implements and compares:
1. Static OLS — estimates one hedge ratio using the training sample.
2. Rolling OLS — re-estimates the hedge ratio using a rolling 126-trading-day window.
3. Kalman Filter — updates the hedge-ratio parameters recursively through a state-space model.
All three models use a common signal framework and are evaluated on chronological training, validation, and test periods.
Research design
Item	Specification
Market	US equities
Universe	Historical S&P 500 constituents
Case-study pair	Coca-Cola (KO) and PepsiCo (PEP)
Frequency	Daily
Price series	Adjusted prices
Research period	2015–2025
Training	2015–2020
Validation	2021–2022
Out-of-sample test	2023–2025
Random seed	42
The notebook uses a historical S&P 500 price dataset distributed as a Parquet file by Johnbrick123/sp500-data. The notebook retrieves the dataset directly, inspects its schema and coverage, and performs data-quality checks before the strategy analysis.

Historical index membership helps reduce survivorship bias compared with using only current constituents. It does not eliminate all potential biases or data limitations, including provider coverage, ticker changes, delistings, corporate actions, and historical constituent-record quality.
Methodology
1. Data engineering and screening
The research workflow includes:
- Inspecting source schema, date coverage, and provider coverage.
- Checking duplicate ticker-date records.
- Checking missing or non-positive prices and invalid OHLC/volume observations.
- Building a historical security universe and applying minimum-observation requirements.
- Measuring pairwise return correlations to narrow the candidate set.
- Separating training, validation, and test periods chronologically.
The broad universe screen is used to identify candidate relationships. The detailed model comparison focuses on KO–PEP.
2. Statistical assessment
Before backtesting, the notebook evaluates the time-series properties of the two price series and their proposed long-run relationship. Tests include:
- Augmented Dickey–Fuller (ADF)
- KPSS
- Engle–Granger cointegration
- Johansen cointegration
For KO–PEP, the Engle–Granger tests and Johansen rank tests did not reject the null of no cointegration at the 5% level. The ADF and KPSS results for the individual log-price series also provided conflicting evidence about stationarity.

Interpretation: KO–PEP is treated as an exploratory modelling case study. The available tests do not establish a statistically confirmed cointegrating relationship, so the pair should not be described as a validated mean-reverting pair.
3. Hedge-ratio models
Static OLS

The log-price relationship is estimated as:
\[
\log(P_{KO,t}) = \alpha + \beta\log(P_{PEP,t}) + \epsilon_t
\]
The estimated intercept and hedge ratio remain fixed after fitting on the training sample.

Rolling OLS

The same regression is re-estimated over a 126-trading-day rolling window. The estimated parameters are lagged by one day before being used, so the current observation is not used to estimate the hedge ratio applied to that observation.

Kalman Filter

The intercept and hedge ratio are treated as time-varying state variables and updated recursively. The implementation uses the prior-state estimate for the current innovation and carries the state and covariance forward through the filter.
4. Signal construction and portfolio rules
The models use a shared signal framework:
Parameter	Rule
Spread	Model-specific residual from the log-price relationship
Z-score lookback	60 trading days
Entry: long spread	Z-score at or below −2
Entry: short spread	Z-score at or above +2
Exit: long spread	Z-score at or above −0.5
Exit: short spread	Z-score at or below +0.5
Execution	Signal shifted by one trading day
Position eligibility	Positive hedge ratio required
Portfolio sizing	Weights scaled by (1 +
Transaction-cost assumption	0.10% per unit of gross turnover
The rolling mean and standard deviation used in the z-score are shifted by one day. Signals are also shifted by one day for next-day execution.

Portfolio weights are normalized by \(1+|\beta|\). This is a gross-exposure normalization; it should not be interpreted as a guarantee of strict dollar neutrality.

Validation and test portfolios start flat at their respective period boundaries. Dynamic hedge-ratio changes contribute to turnover and therefore to estimated transaction costs.
Out-of-sample results: 2023–2025
The following are the notebook's reported final test results after the assumed transaction costs.
Metric	Static OLS	Rolling OLS	Kalman Filter
Total net return	−12.94%	−12.74%	−8.23%
Annualized return	−4.54%	−4.46%	−2.84%
Annualized volatility	5.99%	4.29%	2.44%
Sharpe ratio	−0.7457	−1.0424	−1.1676
Maximum drawdown	−20.67%	−14.73%	−9.24%
Transaction costs*	2.60%	2.24%	7.00%
Turnover	26.00	22.41	70.05
*Transaction costs are the sum of daily cost deductions in the backtest. Returns are compounded, so the cost figure should not be treated as a simple arithmetic difference between compounded gross and net returns.
Trade activity in the test period
Diagnostic	Static OLS	Rolling OLS	Kalman Filter
Entries	13	10	35
Exits	13	10	35
Days invested	466	283	88
Market exposure	61.97%	37.63%	11.70%
Average holding period	35.85 days	28.30 days	2.51 days
Gross return	−10.65%	−10.76%	−1.57%
Net return	−12.94%	−12.74%	−8.23%
What the results suggest
- None of the models produced a positive net return in the out-of-sample period.
- The Kalman Filter recorded the smallest absolute loss and the lowest maximum drawdown.
- The Kalman model also traded much more frequently, with substantially higher turnover and transaction costs.
- The Rolling OLS model reduced drawdown relative to Static OLS, but did not improve the test-period Sharpe ratio.
- A more adaptive hedge ratio did not automatically translate into better risk-adjusted performance.
These findings are specific to this pair, sample, signal specification, and cost assumption. They do not establish that one model is universally superior.
Repository structure
A suggested repository layout:
equity-pairs-trading/
├── README.md
├── notebooks/
│   └── Project_1_equity_pair_trading.ipynb
├── reports/
│   └── Equity_Pairs_Trading_Research_Report_5pg_shadcn.pdf
└── .gitignore
Update the filenames above if your uploaded files use different names.
How to run
The analysis was developed in Google Colab. To reproduce it:
1. Open the notebook in Google Colab.
2. Run the environment and import cells.
3. Allow the notebook to retrieve the historical Parquet dataset from the source repository.
4. Run the cells in order, from data inspection and screening through statistical tests, model estimation, signals, and backtesting.
5. Review the printed diagnostics, tables, and plots.
The notebook installs or uses the following main Python packages:
- pandas
- numpy
- yfinance
- matplotlib
- seaborn
- statsmodels
- scipy
- scikit-learn
- pyarrow
- duckdb
- requests
- tqdm
- plotly
The notebook includes a package-installation cell. A separate requirements.txt can be added if you want to run the project outside Colab.
Limitations and next steps
This is a research and backtesting exercise, not a live trading system. Important limitations include:
- The KO–PEP cointegration tests do not confirm a cointegrating relationship at the 5% level.
- The backtest uses a simplified transaction-cost assumption and does not fully model bid-ask spreads, slippage, market impact, borrow availability and fees, or financing.
- Historical index membership and third-party data may contain coverage and classification limitations.
- Results can be sensitive to the pair, estimation window, z-score lookback, entry/exit thresholds, and cost assumptions.
- The notebook defines a stop-loss z-score parameter of 4.0, but the executed position logic does not currently implement a stop-loss rule.
- The reported results are historical and do not imply future performance.
Potential extensions include testing a larger set of economically justified pairs, applying multiple-testing controls to candidate selection, evaluating parameter sensitivity, modelling more realistic execution costs, and testing robustness across market regimes.
Disclaimer
This repository is for educational and quantitative research purposes only. It is not investment advice, a recommendation to trade KO or PEP, or a claim that the strategy is profitable. Backtested performance is hypothetical and depends on the assumptions and data described above.
Author
Ahad.

If you find this project useful or have suggestions for improving the methodology, feel free to open an issue or start a discussion.
