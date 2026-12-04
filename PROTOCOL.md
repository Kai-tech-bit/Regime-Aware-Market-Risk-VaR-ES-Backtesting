# PROTOCOL: Market-Risk VaR / ES Model Comparison
Version: v1.0 | Date: 2026-12-04 (IST) | Status: APPROVED AND LOCKED before any model forecast or backtest result was produced
Data run: run_20261204T094208_IST

## 1. Question
Do regime-switching and conditional-volatility models give better one-day VaR and Expected Shortfall forecasts for a diversified ETF portfolio than simple unconditional methods, out of sample, after accounting for estimation uncertainty and multiple testing? A finding of "no demonstrated improvement" is an acceptable result.

## 2. Data (fixed facts from Sections 1-3)
- Assets: SPY, TLT, GLD, EEM, LQD. Yahoo Finance (yfinance), Adj Close, daily.
- Common window: 2004-11-18 to 2026-11-25 (END_CAP 2026-11-26). 5,540 prices, 5,539 returns.
- Cross-check: Tiingo EOD adjusted close, same window. No date missing in either source. 56 dates differ by more than 25 bp; these are documented, not corrected.
- Flagged tail days (LQD 2008-09-29/30, EEM 2008-10-13/15, GLD 2026-01-30) were confirmed by both sources and are kept. No outlier is removed anywhere.
- Index = exchange trading date; run IDs and timestamps in IST.

## 3. Definitions
- Return: r_t = ln(P_t / P_{t-1}) of Adj Close.
- Portfolio: equal weights 20%, rebalanced daily: r_p = ln(1 + sum_i w_i (exp(r_i) - 1)).
- Loss L_t = -r_p,t. A forecast for day t uses data up to day t-1 only.
- VaR_a = a-quantile of L; ES_a = E[L | L >= VaR_a]. Reported as positive losses.
- Levels: VaR at 99% (regulatory-style tests); the VaR/ES pair at 97.5% (ES test, joint score).
- Horizon: one trading day. Primary series: PORTFOLIO. Single assets are secondary.

## 4. Candidate models
- M0 Historical simulation (benchmark): empirical quantile and tail mean of the last W losses.
- M1 Normal: mean and sd over the last W days; closed-form VaR and ES.
- M2 Student-t: location, scale, df by MLE over the last W days; df in [2.5, 100].
- M3a GARCH(1,1), constant mean, Student-t innovations (package: arch).
- M3b GARCH(1,1) with filtered historical simulation: empirical quantiles of the standardised residuals in the window, scaled by the one-day-ahead sigma.
- M4 Two-state Markov-switching model (statsmodels MarkovRegression), regime-dependent mean and variance. Parameters are estimated by maximum likelihood (EM start, then direct optimisation) with the Hamilton filter. Fitting may use smoothing inside the training window. Forecasts use FILTERED state probabilities at t-1 pushed through the transition matrix, giving a mixture of two normals for day t. Smoothed probabilities never enter a forecast. Quantile by root-finding; ES by the closed-form normal-mixture expression. States are labelled by variance at each refit.
- Univariate models are fitted to the portfolio return series, not to a multivariate system.
- Implementation order: M4 first, then M3a/M3b, then M0-M2.

## 5. Forecast design
- Uniform rolling estimation window of fixed length W = 750 trading days for all models, so every model is scored on the same dates. First forecast = day 751, roughly late 2007; about 4,789 forecasts. A 1,000-day window was rejected because it would push the first forecast to about late 2008 and remove the Lehman period from the out-of-sample set.
- M0-M2 are re-estimated daily. M3 and M4 parameters are refit every 21 trading days, warm-started from the previous parameters and relabelled by variance. Between refits the parameters are fixed and the variance/state filter is updated daily with the new return.
- Failed or non-converged fits: keep the previous parameters, log the event, report the count.

## 6. Evaluation
- VaR99: breach counts; Basel traffic light on rolling 250-day windows (green 0-4, yellow 5-9, red 10+) with the share of windows in each zone; Kupiec POF; Christoffersen independence and conditional coverage. Size 5%.
- ES97.5: on days with L_t > VaR97.5, statistic Z = mean(L_t / ES_t) - 1 (positive = ES too low), with a one-sided stationary block bootstrap p-value (block length 10, B = 5000, fixed seed).
- Joint score at alpha = 0.975, with tau = 1 - alpha, V = VaR, E = ES (lower is better): S_t = 1{L_t > V_t} (L_t - V_t) / (tau E_t) + V_t / E_t + ln E_t - 1. This is the Fissler-Ziegel FZ0 form written for losses; the formula must be checked against the source paper and unit-tested (minimised at the true values on simulated data) before use.
- Model comparison: mean S_t difference versus M0, Diebold-Mariano with Newey-West errors, Holm correction across all comparisons against M0.
- Stress windows: 2008-09-01 to 2009-03-31; 2020-02-19 to 2020-06-30; 2022-01-01 to 2022-12-31. Report breaches and mean score in each.

## 7. Pre-specified definitions
- A model is ADEQUATE if Kupiec and Christoffersen conditional coverage are not rejected at 5% for VaR99 on the full out-of-sample period, and the ES statistic does not reject at 5%.
- A model SHOWS IMPROVEMENT over M0 only if (a) its mean score is lower than M0's with a Holm-adjusted DM p-value below 0.05, and (b) it is ADEQUATE. Otherwise: no demonstrated improvement.
- Conclusions rest on the primary specification only. Robustness runs are reported either way.

## 8. Pre-specified robustness runs
W = 500 and W = 1000 (the latter excludes most of 2008 from out-of-sample); refit every 5 and 63 days; 3-state regime model; GJR-GARCH(1,1) FHS; rerun on Tiingo returns; individual assets as separate series.

## 9. Reproducibility
Global seed 20261204. Pinned package versions. Raw data not committed. Manifest, hashes, run ID. No parameter in this document is tuned on out-of-sample results. Any later change is logged below with a date and reason.

## 10. Known limitations
Univariate treatment of the portfolio; Yahoo and Tiingo likely share an upstream feed; ETF prices are market prices, not NAV; one portfolio and one weight scheme; few tail events (about 120 days beyond VaR97.5, about 48 beyond VaR99); overlapping stress windows; regime-model fit can be unstable; no transaction costs (not relevant to a risk-measurement study).

## 11. Disclosure and change log
- v0.1 (2026-12-04): draft. The Section 3 full-sample diagnostics (non-normality, volatility clustering) were viewed before this was written and motivated the model set. No model forecasts or backtest results had been seen.
- v1.0 (2026-12-04): approved by the project owner. Added W = 750 rolling window, refit schedule and estimation wording for M4, and 5/63-day refit robustness runs. Locked before any model forecast or backtest result.
