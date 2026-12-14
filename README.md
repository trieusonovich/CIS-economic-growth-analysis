# Economic Growth in Kyrgyzstan and Central Asian CIS Countries

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-time%20series-informational)
![linearmodels](https://img.shields.io/badge/linearmodels-panel%20data-4B8BBE)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

An econometrics project on **which parts of aggregate demand move with GDP** in Kyrgyzstan and four neighbouring CIS countries (Kazakhstan, Tajikistan, Turkmenistan, Uzbekistan) from 1992 to 2023. It combines a **time-series study of Kyrgyzstan** (ADF unit-root tests, ACF/PACF, Granger causality, a distributed-lag model) with a **five-country panel study** (Pooled OLS, one-way and two-way Fixed Effects, robust Driscoll-Kraay standard errors) and a growth-rate robustness check.

**Key findings**

- **Exports are the most robust driver.** They Granger-predict GDP growth in Kyrgyzstan (p = 0.001) and they are the only demand component that stays significant when the panel model is estimated in growth rates (elasticity ≈ 0.10, p = 0.03): a 10% rise in exports goes with about 1% higher GDP.
- **Kyrgyzstan:** GDP growth has no ARIMA structure of its own (no significant ACF/PACF lags), but a simple distributed-lag model with **household consumption and exports explains about 70% of year-to-year GDP changes** (R² = 0.70).
- **Panel:** country fixed effects are clearly needed (F-test p < 0.001), so Fixed Effects beats Pooled OLS. **Random Effects cannot be estimated** with only 5 countries and 5 regressors, so FE is the final model.
- **A high R² is not the same as a strong result.** The level model has a within R² of 0.98, but much of that is the accounting link between GDP and its own components. In growth rates, household and government consumption lose significance, while exports keep it.

![Real GDP of five Central Asian CIS countries](images/gdp_by_country.png)

---

## Table of Contents

- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results: Kyrgyzstan](#results-kyrgyzstan)
- [Results: Five-Country Panel](#results-five-country-panel)
- [What Was Corrected in This Version](#what-was-corrected-in-this-version)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Limitations and Next Steps](#limitations-and-next-steps)
- [Author](#author)

---

## Dataset

`data/cis_macro_panel.csv` - a balanced annual panel: **5 countries x 32 years (1992-2023) = 160 rows**, no missing values. All values are **millions of US dollars at constant prices**. The dataset was provided by the course instructor.

| Column | Description | Code in Part 1 |
|---|---|---|
| `country`, `year` | Panel identifiers | |
| `gdp` | Gross domestic product (**target**) | y |
| `final_consumption` | Final consumption expenditure (= household + government) | x1 |
| `household_consumption` | Household final consumption | x2 |
| `government_consumption` | General government final consumption | x3 |
| `gross_capital_formation` | Gross capital formation (investment) | x4 |
| `exports` | Exports of goods and services | x5 |
| `imports` | Imports of goods and services | x6 |

The variables are the expenditure components of GDP (Y = C + G + I + X - M), so the study asks how GDP co-moves with each component.

Average real GDP growth 1992-2023: Uzbekistan 5.3%, Turkmenistan 4.7%, Kazakhstan 3.6%, Tajikistan 3.6%, **Kyrgyzstan 2.7%** (the slowest of the five).

## Methodology

**Part 1 - Kyrgyzstan (time series, n = 32)**

1. **Unit-root tests (ADF)** on levels, first and second differences to find each variable's order of integration.
2. **ACF/PACF and Ljung-Box** on the GDP first difference to check for ARIMA structure.
3. **Granger causality** (bivariate VAR, 1 lag) between GDP growth and each stationary-transformed component, in both directions.
4. **Distributed-lag model** for GDP growth with the Granger-selected variables; five candidate specifications compared by AIC/BIC on the same sample, then residual diagnostics (Breusch-Godfrey, White, Jarque-Bera) and robust HC3 standard errors.

**Part 2 - Five-country panel (N = 5, T = 32)**

1. **Pooled OLS** with all six components, plus VIF check for multicollinearity.
2. **Fixed Effects** with country effects and with country + year effects; F-test for the effects.
3. **Random Effects** check: why it cannot be estimated here.
4. **Diagnostics:** Pesaran CD (cross-sectional dependence), residual AR(1), modified Wald test for groupwise heteroskedasticity.
5. **Driscoll-Kraay standard errors** for the final model (robust to all three problems).

**Part 3 - Robustness:** the two-way FE model re-estimated on **yearly log changes** (growth rates), which removes the common trend.

## Results: Kyrgyzstan

### Stationarity (ADF p-values)

| Variable | Level | 1st difference | 2nd difference | Order |
|---|---|---|---|---|
| GDP (y) | 0.998 | **0.0007** | | I(1) |
| Final consumption (x1) | 0.999 | 0.149 | **0.0001** | I(2) |
| Household consumption (x2) | 0.999 | **0.011** | | I(1) |
| Government consumption (x3) | 0.105 | 0.238 | **0.002** | I(2) |
| Investment (x4) | 1.000 | **0.002** | | I(1) |
| Exports (x5) | 0.423 | **< 0.001** | | I(1) |
| Imports (x6) | 0.989 | 0.609 | **0.008** | I(2) |

### Granger causality with GDP growth

![Granger p-values](images/granger_pvalues.png)

| Series | X → GDP growth (p) | GDP growth → X (p) | At 5% |
|---|---|---|---|
| Household consumption (d_x2) | **0.027** | 0.998 | X → GDP |
| Exports (d_x5) | **0.001** | **0.034** | two-way |
| Imports (d_d_x6) | 0.051 | **0.038** | GDP → X (X → GDP borderline) |
| Final consumption (d_d_x1) | 0.069 | **0.029** | GDP → X |
| Investment (d_x4) | 0.122 | 0.570 | none |
| Government consumption (d_d_x3) | 0.371 | 0.729 | none |

### Distributed-lag model (1994-2023, n = 30)

**d_GDP = 114.2 + 0.236·d_household + 0.106·d_household(t-1) + 0.342·d_exports**

| Term | Coefficient | p (OLS) | p (robust HC3) |
|---|---|---|---|
| Constant | 114.16 | 0.004 | 0.008 |
| Household consumption | 0.236 | 0.001 | **0.013** |
| Household consumption, lag 1 | 0.106 | 0.123 | 0.132 |
| Exports | 0.342 | 0.006 | 0.087 |

R² = 0.70, adjusted R² = 0.66, AIC = 399.7 (lowest of the five candidates). No residual autocorrelation (Breusch-Godfrey p = 0.43, DW = 1.51) and normal residuals (Jarque-Bera p = 0.44), but **heteroskedasticity is present** (White p = 0.009). With robust HC3 errors household consumption stays significant and exports become borderline, so the Kyrgyz export effect on its own is suggestive; the panel gives stronger evidence for it.

![Distributed-lag model fit](images/kyrgyzstan_dl_fit.png)

## Results: Five-Country Panel

| Variable | Pooled OLS | FE country | FE country + year | FE country + year, Driscoll-Kraay SE |
|---|---|---|---|---|
| Household consumption | 1.202*** | 1.245*** | 1.239*** | 1.239*** |
| Government consumption | 1.035*** | 1.082*** | 1.044*** | 1.044*** |
| Investment | 0.072 | -0.152** | -0.124 | -0.124 |
| Exports | 1.480*** | 1.880*** | 1.836*** | 1.836*** |
| Imports | -0.679*** | -0.628*** | -0.565*** | -0.565* |
| R² (within for FE) | 0.994 | 0.985 | 0.985 | 0.985 |

\*\*\* p < 0.01, \*\* p < 0.05, \* p < 0.1. Final consumption is dropped (it is the sum of household and government consumption; in the full Pooled OLS its coefficient is 0.001, p = 0.96).

**Model selection and diagnostics**

| Check | Result | Conclusion |
|---|---|---|
| F-test, country effects | F(4, 150) = 14.87, p < 0.001 | FE preferred over Pooled OLS |
| F-test, country + year effects | F(35, 119) = 3.23, p < 0.001 | Year effects also matter |
| Random Effects | Not estimable (5 countries, 5 regressors) | No Hausman test possible; FE is the model |
| Pesaran CD | z = -0.62, p = 0.53 | No cross-sectional dependence |
| Residual AR(1) | ρ = 0.60 | Strong autocorrelation |
| Groupwise heteroskedasticity (Wald) | χ²(5) = 17,098, p < 0.001 | Strong heteroskedasticity |

Because of the autocorrelation and heteroskedasticity, the final model uses **Driscoll-Kraay standard errors**. With them, imports lose significance at 5%; consumption and exports remain significant.

### Robustness: growth rates

![Panel coefficients: levels vs growth rates](images/panel_coefficients.png)

| Component (log change) | Elasticity | p (Driscoll-Kraay) |
|---|---|---|
| Household consumption | 0.053 | 0.178 |
| Government consumption | 0.057 | 0.154 |
| Investment | 0.020 | 0.326 |
| **Exports** | **0.098** | **0.032** |
| Imports | -0.076 | 0.187 |

In levels almost everything is significant; in growth rates only exports are. The export result is therefore the one this study supports with the most confidence, consistent with the export- and commodity-driven character of the region.

## What Was Corrected in This Version

The original study was done in Gretl (Russian report in `docs/`), with a partial Google Colab notebook. During the review the following was fixed:

- **Second differences were computed wrongly in Python.** `series.diff(2)` gives the 2-year change, not the second difference; replaced with `series.diff().diff()`. The old README reported the wrong values (e.g. final consumption 0.028 instead of 0.0001).
- **"Hausman test - RE rejected" was not true.** Random Effects cannot be estimated with 5 countries and 5 regressors, so no Hausman test was run (the Russian report itself says RE was skipped).
- **Normality of GDP was misread.** The report said the distribution is normal because p < 0.05; p < 0.05 rejects normality (Shapiro-Wilk p = 0.03).
- **Heteroskedasticity in the Kyrgyz model was not checked.** White's test rejects constant variance; robust HC3 p-values are now reported.
- **Panel standard errors ignored autocorrelation and heteroskedasticity** that the diagnostics found; Driscoll-Kraay standard errors added.
- **Added a growth-rate robustness check**, which shows that only the export effect survives.
- The notebook now covers the whole study (the Colab notebook had only part of it), runs end to end with relative paths, saves all charts and tables, and the data file was cleaned (English column names, fixed country names "Kazahstan" and "Tajikistan ").

## Project Structure

```
├── economic_growth_analysis.ipynb   # full analysis, executed with outputs
├── data/
│   └── cis_macro_panel.csv          # 5 countries x 1992-2023
├── images/                          # charts used in this README
├── results/                         # all test and model tables as CSV
│   ├── adf_tests_kyrgyzstan.csv
│   ├── granger_tests_kyrgyzstan.csv
│   ├── dl_model_comparison.csv
│   ├── kyrgyzstan_dl_model.csv
│   ├── panel_models.csv
│   └── panel_growth_model.csv
├── docs/
│   └── CIS_economic_growth_report_RU.pdf   # original report (Russian, Gretl)
└── requirements.txt
```

## How to Run

```bash
git clone https://github.com/trieusonovich/Research-on-economic-growth-in-Kyrgyzstan-and-CIS-member-states..git
cd Research-on-economic-growth-in-Kyrgyzstan-and-CIS-member-states.
pip install -r requirements.txt
jupyter notebook economic_growth_analysis.ipynb
```

Run all cells; charts are written to `images/` and tables to `results/`. Tested with Python 3.13, statsmodels 0.15 and linearmodels 7.1.

## Limitations and Next Steps

- **Small samples.** 32 years per country and only 5 countries limit the power of unit-root, Granger and panel tests; Random Effects is not estimable.
- **Accounting identity.** GDP is the sum of its demand components, so same-year coefficients describe co-movement, not causal effects. Granger tests show predictive power, not true causality.
- **Mixed integration orders** (I(1) and I(2)) and a level regression of trending series make the level panel results sensitive; the growth-rate model is the safer reading.
- **Data quality** for some countries (especially Turkmenistan) is known to be weak in international databases.
- **Next steps:** panel ARDL / Pooled Mean Group estimation for mixed integration orders, and structural-break tests around 2008-2009 and 2020.

## Author

**Nguyen Dinh Trieu** - [trieu31072004@gmail.com](mailto:trieu31072004@gmail.com)
