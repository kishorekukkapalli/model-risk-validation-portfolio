# Quantitative Risk & Model Validation Portfolio
**Author:** Kukkapalli Kishore | GARP FRM Part 1 (Passed) &bull; FRM Part 2 (Appeared)

This repository contains end-to-end model validation, backtesting, and governance workflows built in **Python (NumPy, Pandas, SciPy, Statsmodels)** and **SQL (SQLite / JupySQL)** aligned with regulatory Model Risk Management (MRM) standards.

---

## Repository Structure

### 1. Market Risk VaR Backtesting & Stress Testing (`01_Market_Risk_VaR_Backtesting/`) — *In Progress*
* **Objective:** Independent backtesting of 99% Historical VaR, Parametric Normal VaR, and Expected Shortfall (ES) on NIFTY 50 & USD/INR exposures.
* **Methods:** SQLite data hygiene pipelines, 250-day rolling VaR windows, Basel Traffic-Light exception classification, Kupiec POF test, and Cholesky-correlated Monte Carlo stress simulations.

### 2. Retail Credit Scorecard Validation (`02_Retail_Credit_Scorecard_Validation/`) — *In Progress*
* **Objective:** Out-of-time validation of retail Probability of Default (PD) scorecards.
* **Methods:** SQL borrower cohort extraction, discriminatory power testing (KS Statistic, Gini, AUROC), Population Stability Index (PSI), and PD calibration analysis.

### 3. Automated SQL Model Governance & Risk Audits (`03_SQL_MRM_Governance_Pipelines/`) — *Live*
* **Objective:** Relational database validation suites eliminating manual checks across Market Risk, Counterparty Credit Risk (CCR/PFE), and Liquidity Coverage Ratio (LCR) workflows.
* **Methods:** Multi-table `LEFT JOIN` coverage audits, `NULL`-aware exception counts, `ROW_NUMBER()` CTE peak-breach detection, and `LAG()` / `ROWS BETWEEN` rolling exposure windows.
