Market risk var and expected shortfall validation (nifty 50 and usdinr)

Independent model risk management validation of 1 day 99% historical simulation and parametric var and expected shortfall models for a portfolio of 80% nifty 50 and 20% usdinr from 2023 to 2026.

Repository contents

• nifty_usdinr_var_backtest.ipynb: Validation notebook covering data cleaning, rolling var and expected shortfall calculation, basel traffic light backtesting, kupiec pof testing, cholesky monte carlo stress testing, and charts.
• mrm_var_governance.db: Sqlite governance database saving validation summary metrics in var_backtest_summary and individual breach days in var_breach_events.

Key validation findings

• Currency hedge and volatility: An inverse correlation of 0.10 between nifty 50 and usdinr lowered annualized portfolio volatility from 12.47% to 9.92%.
• Backtesting and basel zone: Across 783 out of sample trading days using a lagged 250 day rolling window, both models had 15 breaches (1.92% actual vs 1.00% expected) and 6 breaches in the trailing 250 days, placing them in the basel yellow zone (5 to 9 breaches).
• Kupiec pof test: Both models failed at the 95% confidence level (lr = 5.2292 > 3.841, p = 0.0222 < 0.05), showing that a 250 day window reacts slowly to sudden market shocks like the june 2024 election drop of 4.83%.
• Cholesky monte carlo stress test: Simulating 100,000 correlated crisis paths (1.75x equity volatility, 1.50x fx volatility, and 0.35 inverse correlation) increased 99% var from 1.72% to 2.48% (1.44x multiplier) and 99% expected shortfall from 2.03% to 2.84%.

Governance recommendations

• Apply a temporary 1.44x stressed capital multiplier until trailing 250 day breaches drop back into the basel green zone (0 to 4 breaches).
• Test an exponentially weighted moving average (ewma) volatility model or a longer multi regime lookback window so risk estimates adjust faster during volatility spikes.
