# Exchange Rate Dynamics, Trade Balance and External Debt Repayment Capacity in Nigeria (2001–2022)

## Overview

This research examines the relationship between exchange rate movements, trade performance and external debt repayment capacity in Nigeria.

The study explores how exchange rate changes relate to trade balance movements and considers the implications of international trade performance for the country's ability to meet its external debt obligations.

Using annual macroeconomic data covering 2001–2022, the project applies time-series econometric techniques, particularly the Augmented Dickey-Fuller (ADF) unit root test and Autoregressive Distributed Lag (ARDL) modelling.

## Research Objectives

- Examine the relationship between exchange rate movements and Nigeria's trade balance.
- Analyse the relationship between macroeconomic indicators and trade performance.
- Explore the implications of trade performance for external debt repayment capacity.
- Investigate the time-series properties of key macroeconomic variables.

## Data

The study uses annual macroeconomic data for Nigeria, covering 2001–2022.

The datasets include:

| Dataset | Description |
|---|---|
| `exchange_rates.csv` | Exchange rate data |
| `trade_data.csv` | International trade data |
| `debt_data.csv` | External debt and debt service data |
| `macroeconomic_data.csv` | GDP, inflation and monetary policy indicators |

## Methodology

The empirical analysis involves:

1. Data cleaning, merging and preparation using Python.
2. Descriptive statistical analysis.
3. Augmented Dickey-Fuller (ADF) unit root testing.
4. Logarithmic transformations and differencing of time-series variables.
5. ARDL model selection using AIC and BIC criteria.
6. Estimation and interpretation of the selected ARDL specification.

## Preliminary Findings

The final estimated ARDL specification examines changes in the trade balance as the dependent variable.

The results indicate that:

- Exchange rate changes have a positive but statistically insignificant association with changes in the trade balance.
- GDP changes have a negative but statistically insignificant association.
- Inflation has a positive coefficient, with marginal statistical significance at the 10% level.
- The lagged trade balance coefficient is positive but statistically insignificant.

The findings do not establish a statistically significant relationship between exchange rate changes and trade balance movements in the estimated specification.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Statsmodels
- Time-series econometrics
- ARDL modelling
- Augmented Dickey-Fuller testing

## Repository Structure

```text
trade-balance-ardl/
│
├── Trade-ARDL.ipynb
├── debt_data.csv
├── exchange_rates.csv
├── macroeconomic_data.csv
├── trade_data.csv
└── README.md
```

## Limitations

The broader research question concerns external debt repayment capacity. However, the final ARDL specification currently models changes in the trade balance rather than external debt repayment capacity directly.

Exchange rate changes are also examined rather than a separately constructed measure of exchange rate volatility.

Further econometric analysis is required to establish the relationship between exchange rate volatility, trade performance and external debt sustainability.

## Research Scope

This project represents an applied econometric investigation of exchange rate dynamics, international trade and macroeconomic sustainability in Nigeria.
