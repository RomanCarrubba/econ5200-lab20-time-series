# econ5200-lab20-time-series

## Time Series Diagnostics and Decomposition

### Objective
I fixed and extended a set of time series analyses on U.S. retail sales and real GDP so they give correct, defensible results.

### Methodology
- Repaired an STL decomposition of U.S. retail sales (FRED series RSXFSN, 2000 to June 2026). The problem was that the analyst's code wasn't accounting for the increasing trend when looking at the swing. I compared the size of the 2025 seasonal swing to the 2000 one before and after the fix.
- Repaired a paired ADF and KPSS test on log real GDP (FRED series GDPC1, from 1960). The problem was that the tests were missing the constant and linear trend, so they were incorrectly treating an upward trend as non-stationarity.
- Used MSTL to separate two overlapping cycles in simulated hourly demand data.
- Put a moving block bootstrap confidence band on the trend of log GDP.
- Used PELT to find structural breaks in GDP growth after 1983-10-01 and 2000-01-01, and wrote a function that tests each regime between breaks.
- Packaged the work as a reusable module, `decompose.py`.

### Key Findings
- **Retail sales seasonality:** After the fix, the ratio of the 2025 seasonal swing to the 2000 one changed from 2.18 to 0.9.
- **GDP stationarity:** With the tests fixed, ADF and KPSS read log real GDP as non-stationary.
- **Multiple cycles:** MSTL separated the two cycles in the simulated hourly demand.
- **Trend uncertainty:** The block bootstrap gave an uncertainty band around the log GDP trend.
- **Regimes in GDP growth:** PELT found breaks after 1983 and 2000. The regime tests showed that all three periods were stationary.
