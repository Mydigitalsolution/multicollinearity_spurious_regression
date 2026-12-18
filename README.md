# Multicollinearity and Spurious Regression in Financial Time Series

An econometrics study of two classic traps in financial time series: **multicollinearity** in level regressions, and **spurious regression** when a trending price index is regressed on time. It uses Robert Shiller's monthly S&P 500 dataset (1980–2025).

**Author:** Delight Marumani

![Out-of-sample forecasts](images/fig_b3_forecast.png)

## Questions

1. **Task 1:** Is multicollinearity a real concern when one financial time series is regressed on others?
2. **Task 2:** What happens when the S&P 500 is regressed on the calendar year, and does the result make sense?

## Key findings

**Task 1: Multicollinearity**
- In **levels**, price, dividends, earnings, CPI and the 10-year yield are all non-stationary (joint ADF + KPSS tests). Correlations reach 0.94, three of four VIFs exceed 10, and the coefficients swing widely between sub-samples (the yield coefficient moves from about −4 to +38).
- The levels model also fails residual diagnostics (Durbin-Watson 0.06, non-stationary residuals), which suggests it is spurious as well as collinear.
- In **growth rates**, every VIF falls to about 1.05 and the condition number drops from 11.7 to 1.3.
- AR(3) lags of log prices have VIFs of about 780–1,900, but their sum is estimated precisely at 0.998, which is the unit root showing through.
- A **Monte Carlo** study (2,000 independent pairs) shows that random walks with drift have a median correlation of 0.85, and t-tests wrongly find a relationship about 99% of the time.

> High VIFs in time series are mostly a symptom of shared trends. The fix is to handle non-stationarity through differencing or cointegration, not to drop variables.

**Task 2: Spurious regression on Year**
- OLS of the annual S&P 500 on Year gives R² = 0.75 and t > 11, but Durbin-Watson is only 0.14. That fits the Granger & Newbold (1974) warning sign, and the fitted value for 1980 is a negative index level (−634).
- On annual log returns, Year explains nothing (p = 0.81, R² ≈ 0.001).
- ARIMA(0,1,0) with drift (a random walk with drift of about 8.6% a year) is selected by BIC. From 2021 to 2025 it beats the linear trend out of sample (**RMSE 830 vs 2,469**), and every actual value falls inside its 95% interval.

## Methods

ADF and KPSS unit root tests (combined into a joint verdict) · VIF and condition numbers · OLS with Newey-West (HAC) standard errors · Residual diagnostics: Durbin-Watson, Ljung-Box, ARCH LM, Jarque-Bera, Ramsey RESET · Sub-sample stability · Monte Carlo simulation · ACF/PACF · ARIMA selection by AIC and BIC · Out-of-sample forecast evaluation

## Figures

| | |
|---|---|
| ![Levels vs growth](images/fig_a1_levels_vs_growth.png) | ![VIF comparison](images/fig_a2_vif.png) |
| Levels trend together; growth rates do not | VIFs: levels vs growth rates |
| ![Monte Carlo](images/fig_a3_montecarlo.png) | ![Regression on Year](images/fig_b1_regression.png) |
| Correlation between independent series | Spurious regression on Year and its residuals |

## Repository structure

```
├── multicollinearity_spurious_regression.ipynb   # full analysis with outputs
├── images/                                       # figures used in this README
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook multicollinearity_spurious_regression.ipynb
```

The data loads directly from the [datasets/s-and-p-500](https://github.com/datasets/s-and-p-500) repository on GitHub, so you don't need to download anything. When you run the notebook, it saves its figures to an `out/` folder. Because the source dataset is updated over time, recent values may differ slightly from the saved outputs.

## References

- Fama, E. F. (1970). Efficient capital markets: A review of theory and empirical work. *Journal of Finance*, 25(2), 383–417.
- Granger, C. W. J., & Newbold, P. (1974). Spurious regressions in econometrics. *Journal of Econometrics*, 2(2), 111–120.
- Working, H. (1960). Note on the correlation of first differences of averages in a random chain. *Econometrica*, 28(4), 916–918.
- Shiller, R. J. Online data: U.S. stock markets 1871–present. Yale University.
