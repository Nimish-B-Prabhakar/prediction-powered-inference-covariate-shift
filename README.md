# Prediction-Powered Inference (PPI & PPI++) under Covariate Shift

**Nimish Prabhakar** | Department of Statistics, Operations, and Data Science, Temple University

📄 **[Read the Full Report (PDF)](./PPI_Report_STAT_8003.pdf)**

## Overview
Prediction-Powered Inference (PPI) combines a small labeled sample ($n$) with machine learning predictions on a large unlabeled pool ($N \gg n$) to construct valid confidence intervals regardless of model bias. This project evaluates **Cross-PPI** and **PPI++** across two benchmarks, testing precision gains, estimating-equation slope recovery, and failure modes under cross-population covariate shift.

## Key Empirical Findings
* **Cross-PPI on Credit Default ($N = 30{,}000,\ n = 500$):** Using 5-fold cross-fitting with regularized XGBoost across 300 repeated draws, Cross-PPI maintained 93–96% empirical coverage with intervals 6–8% narrower than classical inference, and recovered the full-data logistic credit-limit slope ($-0.352$ vs. $-0.340$) where model-only inference covered the truth 4% of the time.
* **PPI++ on 2018 US Census ACS ($N \approx 330{,}000$ across CA & TX):** For income means and regression slopes, PPI++ produced 16–28% narrower intervals than classical inference; on population means, observed variance reduction matched the theoretical $1 - \rho^2$ factor within $0.01$.
* **Covariate Shift & Target-Domain Rectification:** Evaluating a California-trained predictor on Texas microdata showed that nominal ~95% coverage holds only when rectifier labels come from the target population (Texas). Using source-domain (California) labels drove coverage toward 0% as $n$ grew, closely tracking the theoretical bias-to-standard-error curve (41% predicted vs. 42% observed at $n = 100$).
* **Finite-Sample & Cross-Fitting Diagnostics:** Identified asymptotic under-coverage (~89%) for heavily skewed income at $n = 100$ and demonstrated how reusing training labels for rectification collapses the rectifier to zero without cross-fitting.

## Visual Results

### 1. Cross-PPI Interval Width & Coverage on Credit Default ($N = 30{,}000,\ n = 500$)
![Cross-PPI Monte Carlo Simulation on Credit Default](./figures/credit_default_cppi.png)

### 2. Precision Gain vs. Theoretical $n / (1 - \rho^2)$ Bound (2018 US Census)
![PPI++ Effective Sample Size on US Census](./figures/census_effective_labels.png)

### 3. Covariate Shift: Target vs. Source Rectifier Labels (California $\to$ Texas)
![Covariate Shift Coverage Collapse](./figures/covariate_shift_coverage.png)

## Repository Contents
* `PPI_Report_STAT_8003.pdf` — Complete 10-page methodology and empirical analysis report.
* `figures/` — High-resolution plots from the credit-default and US Census experiments.

*Note: Simulation and evaluation scripts are currently being refactored into standalone modules
