# PROTOCOL: Market-Risk VaR / ES Model Comparison
Version: v1.0.5 | Date: 2026-12-05 (IST) | Status: APPROVED AND LOCKED before any forecast or backtest result was produced (the in-sample first-window M4 fit of Section 4b was run after v1.0.2; v1.0.4 is a rendering-only fix and v1.0.5 an implementation clarification, both made after the forecast freezes and before any evaluation; see change log)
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
Log return of asset $`i`$ from Adj Close $`P`$:

```math
r_{i,t} = \ln\!\left(\frac{P_{i,t}}{P_{i,t-1}}\right)
```

Portfolio: equal weights $`w_i = 0.20`$, rebalanced daily:

```math
r_{p,t} = \ln\!\Big(1 + \sum_{i=1}^{5} w_i\,\big(e^{r_{i,t}} - 1\big)\Big)
```

Loss, with $`\mathcal{F}_{t-1}`$ the information available up to day $`t-1`$ (a forecast for day $`t`$ uses nothing later):

```math
L_t = -\,r_{p,t}
```

Value-at-Risk and Expected Shortfall, reported as positive losses:

```math
\mathrm{VaR}_\alpha = \inf\{x : \Pr(L_t \le x \mid \mathcal{F}_{t-1}) \ge \alpha\},\qquad
\mathrm{ES}_\alpha = \mathbb{E}\big[L_t \mid L_t \ge \mathrm{VaR}_\alpha,\ \mathcal{F}_{t-1}\big]
```

- Levels: VaR at $`\alpha = 0.99`$ (regulatory-style tests); the VaR/ES pair at $`\alpha = 0.975`$ (ES test, joint score).
- Horizon: one trading day. Primary series: PORTFOLIO. Single assets are secondary.

## 4. Candidate models
- M0 Historical simulation (benchmark): empirical quantile and tail mean of the last $`W`$ losses.
- M1 Normal: mean and standard deviation over the last $`W`$ days, with $`z_\alpha = \Phi^{-1}(\alpha)`$ and $`\mu_L = -\bar r`$:

```math
\mathrm{VaR}_\alpha = \hat\mu_L + \hat\sigma\, z_\alpha,\qquad
\mathrm{ES}_\alpha = \hat\mu_L + \hat\sigma\,\frac{\varphi(z_\alpha)}{1-\alpha}
```

- M2 Student-t: location, scale and degrees of freedom $`\nu`$ by MLE over the last $`W`$ days; $`\nu \in [2.5, 100]`$.
- M3a GARCH(1,1), constant mean, Student-t innovations (package: arch).
- M3b GARCH(1,1) with filtered historical simulation: empirical quantiles of the standardised residuals in the window, scaled by the one-day-ahead $`\sigma_t`$.
- M4 Two-state Markov-switching model (statsmodels MarkovRegression), regime-dependent mean and variance. Parameters are estimated by maximum likelihood (EM start, then direct optimisation) with the Hamilton filter. Fitting may use smoothing inside the training window. Forecasts use FILTERED state probabilities at $`t-1`$ pushed through the transition matrix $`P`$, giving a mixture of two normals for day $`t`$. Smoothed probabilities never enter a forecast. States are labelled by variance at each refit.

```math
\pi_{t\mid t-1} = P^{\top}\pi_{t-1\mid t-1},\qquad
F_t(x) = \sum_{k=1}^{2} \pi_{t\mid t-1,k}\;\Phi\!\left(\frac{x-\mu_k}{\sigma_k}\right)
```

VaR solves $`F_t(\mathrm{VaR}_\alpha) = \alpha`$ by root-finding (in loss space). With $`z_k = (\mathrm{VaR}_\alpha - \mu_k)/\sigma_k`$, the closed-form ES is:

```math
\mathrm{ES}_\alpha = \frac{1}{1-\alpha}\sum_{k=1}^{2} \pi_{t\mid t-1,k}\Big[\mu_k\big(1-\Phi(z_k)\big) + \sigma_k\,\varphi(z_k)\Big]
```

- Univariate models are fitted to the portfolio return series, not to a multivariate system.
- Build and evaluation order (fixed in v1.0.3): (1) M4 forecasts, integrity-checked and frozen; (2) M0, M1, M2 forecasts, integrity-checked and frozen; (3) evaluation engine, validated on simulated data; (4) M0, M1, M2 and M4 scored together by that engine; (5) M3a and M3b built, frozen and scored by the same engine.

## 5. Forecast design
- Uniform rolling estimation window of fixed length $`W = 750`$ trading days for all models, so every model is scored on the same dates. First forecast = day 751, roughly late 2007; $`N = 5539 - 750 = 4789`$ forecasts. A 1,000-day window was rejected because it would push the first forecast to about late 2008 and remove the Lehman period from the out-of-sample set.
- M0-M2 are re-estimated daily. M3 and M4 parameters are refit every 21 trading days, warm-started from the previous parameters and relabelled by variance. Between refits the parameters are fixed and the variance/state filter is updated daily with the new return.
- Failed or non-converged fits: keep the previous parameters, log the event, report the count.

### 5.1 Fit-acceptance rule for M4 (fixed before any real-data fit)
Each M4 refit is ACCEPTED only if all three conditions hold.

**Condition 1.** The optimiser reports convergence.

**Condition 2.** The fitted volatility ratio meets a data-dependent floor:

```math
\frac{\hat\sigma_{\text{stress}}}{\hat\sigma_{\text{calm}}} \;\ge\; X = \max(1.5,\; R),\qquad
R = \frac{Q_{75}\big(s^{(21)}_\tau\big)}{Q_{50}\big(s^{(21)}_\tau\big)},\qquad
s^{(21)}_\tau = \mathrm{sd}\big(r_{p,\tau-20},\dots,r_{p,\tau}\big)
```

Here $`Q_q`$ is the empirical quantile over all $`\tau`$ in the current 750-day training window. R uses training-window data only.

**Condition 3.** Each regime has a stationary probability of at least 5%, with $`p_{kk}`$ the fitted stay probabilities:

```math
\pi_{\text{calm}} = \frac{1-p_{11}}{(1-p_{00})+(1-p_{11})},\qquad
\pi_{\text{stress}} = \frac{1-p_{00}}{(1-p_{00})+(1-p_{11})}
```

If a refit is REJECTED, the previous accepted parameters are kept. If the very first fit is rejected, a single-regime normal (M1 estimated on the same window) is used for that refit period and flagged. Every fallback day is counted, and results are reported with and without fallback days.

Acceptance uses only training-window information and in-sample fit properties. Realised forecast errors are never used. The floor 1.5, the 5% bound, the 21-day horizon and the quantiles Q75 and Q50 are fixed here and are not tuned. An acceptance rule for M3 will be fixed in the protocol before any M3 forecast is produced.

### 5.2 Freeze-before-evaluation discipline (guards against overfitting the test period)
1. Forecasts for every day are produced sequentially from information up to the previous day only. No parameter is estimated from future data.
2. After a model's forecast file passes its integrity checks (no missing values, ES at least VaR, VaR99 at least VaR97.5, forecast dates strictly after the training window, expected count of 4,789), its SHA-256 hash is recorded in the manifest and committed to the repository BEFORE that model is evaluated.
3. After the freeze, no model setting, window, threshold or code path that produces forecasts may change. A change creates a new, separately logged version, and the results of the earlier version are still reported.
4. The evaluation engine (Section 6 tests) is validated on simulated data before it scores any real forecast.
5. Every model is scored on identical dates by the same engine. All results are reported, including negative ones.
6. One primary specification per model. Robustness variants (Section 8) are reported, never used to pick a winner.
7. Limitation, stated openly: the model set was motivated by full-sample diagnostics (Section 11), and there is only one historical path, so the out-of-sample period cannot be fully independent of the research process.

## 6. Evaluation
- VaR99: breach counts; Basel traffic light on rolling 250-day windows (green 0-4, yellow 5-9, red 10+) with the share of windows in each zone; Kupiec POF; Christoffersen independence and conditional coverage. Size 5%.
- ES97.5: let $`B = \{t : L_t > \mathrm{VaR}^{97.5}_t\}`$ be the breach days. The statistic is below (positive means ES too low), with a one-sided stationary block bootstrap p-value (block length 10, $`B_{\text{boot}} = 5000`$, fixed seed):

```math
Z = \frac{1}{|B|}\sum_{t\in B}\frac{L_t}{\mathrm{ES}_t} - 1
```

- Joint score at $`\alpha = 0.975`$, with $`V_t = \mathrm{VaR}_t`$ and $`E_t = \mathrm{ES}_t`$ (lower is better):

```math
S_t = \frac{\mathbf{1}\{L_t > V_t\}\,(L_t - V_t)}{(1-\alpha)\,E_t} + \frac{V_t}{E_t} + \ln E_t - 1
```

This is the Fissler-Ziegel FZ0 form written for losses; the formula must be checked against the source paper and unit-tested (minimised at the true values on simulated data) before use.

- Model comparison versus M0: Diebold-Mariano on the score difference with Newey-West errors, Holm correction across all comparisons against M0.

```math
d_t = S_t^{(m)} - S_t^{(\mathrm{M0})},\qquad
\mathrm{DM} = \frac{\bar d}{\sqrt{\hat\sigma^2_{\mathrm{NW}}/N}}
```

- Stress windows: 2008-09-01 to 2009-03-31; 2020-02-19 to 2020-06-30; 2022-01-01 to 2022-12-31. Report breaches and mean score in each.

### 6.1 Implementation clarifications (v1.0.5, fixed before any real forecast was scored)
These specify details that Section 6 left open. They were written after the evaluation engine was validated on simulated data and before any real forecast was evaluated.

- Breach: $`L_t > \mathrm{VaR}_t`$, strict inequality.
- Kupiec POF: likelihood ratio, chi-square with 1 degree of freedom. Christoffersen independence: first-order Markov transition counts over consecutive days, likelihood ratio, chi-square with 1 degree of freedom. Conditional coverage: the sum of the two statistics, chi-square with 2 degrees of freedom. All tests at 5% size.
- Traffic light: every 250-day rolling window of VaR99 breaches. Report the share of windows in each zone and the maximum breach count in any window.
- ES test: on breach days of VaR97.5, $`u_t = L_t/\mathrm{ES}_t - 1`$ and $`Z`$ is their mean. The null distribution is obtained by centring the $`u_t`$ and resampling them with a stationary block bootstrap in the time order of the breach days (mean block length 10, 5,000 resamples, seed 20261204). The one-sided p-value is $`(1 + \#\{Z^* \ge Z\})/(1 + 5000)`$.
- Diebold-Mariano: Bartlett-kernel Newey-West variance with lag $`\lfloor 4 (N/100)^{2/9} \rfloor`$ (9 for N = 4,789) and a standard normal reference. The one-sided p-value for the claim that model m scores better than M0 is $`\Phi(\mathrm{DM})`$, and the two-sided p-value is also reported. Holm adjustment is applied to the one-sided p-values across all comparisons against M0.
- M4 is reported on all days and again without the 105 fallback days. In the second version, fallback days are dropped from every statistic, Christoffersen transitions are counted only between consecutive trading days that are both kept, and all models are compared on the same kept days.
- Known limitation: with a 1% VaR and about 48 expected breaches, the Christoffersen independence and conditional coverage tests are conservative (simulated size about 2% and 3% at a 5% nominal level), so failing to reject is weaker evidence than for the Kupiec test.

## 7. Pre-specified definitions
- A model is ADEQUATE if Kupiec and Christoffersen conditional coverage are not rejected at 5% for VaR99 on the full out-of-sample period, and the ES statistic does not reject at 5%.
- A model SHOWS IMPROVEMENT over M0 only if (a) $`\bar S^{(m)} < \bar S^{(\mathrm{M0})}`$ with a Holm-adjusted DM p-value below 0.05, and (b) it is ADEQUATE. Otherwise: no demonstrated improvement.
- Conclusions rest on the primary specification only. Robustness runs are reported either way.

## 8. Pre-specified robustness runs
$`W = 500`$ and $`W = 1000`$ (the latter excludes most of 2008 from out-of-sample); refit every 5 and 63 days; performance-triggered refit (extra refit when recent breaches exceed a trigger, using only past breaches; the trigger value will be fixed in this protocol before the run starts); 3-state regime model; GJR-GARCH(1,1) FHS; rerun on Tiingo returns; individual assets as separate series.

## 9. Reproducibility
Global seed 20261204. Pinned package versions. Raw data not committed. Manifest, hashes, run ID. No parameter in this document is tuned on out-of-sample results. Any later change is logged below with a date and reason.

## 10. Known limitations
Univariate treatment of the portfolio; Yahoo and Tiingo likely share an upstream feed; ETF prices are market prices, not NAV; one portfolio and one weight scheme; few tail events (about 120 days beyond VaR97.5, about 48 beyond VaR99); overlapping stress windows; regime-model fit can be unstable; no transaction costs (not relevant to a risk-measurement study).

## 11. Disclosure and change log
- v0.1 (2026-12-04): draft. The Section 3 full-sample diagnostics (non-normality, volatility clustering) were viewed before this was written and motivated the model set. No model forecasts or backtest results had been seen.
- v1.0 (2026-12-04): approved by the project owner. Added W = 750 rolling window, refit schedule and estimation wording for M4, and 5/63-day refit robustness runs. Locked before any model forecast or backtest result.
- v1.0.1 (2026-12-04): formatting only. Equations typeset as GitHub math; the explicit M1 and M4 formulas and the DM and Z statistic definitions were written out as equations. No setting, rule, date or threshold changed. Still before any model forecast or backtest result.
- v1.0.2 (2026-12-04): added the M4 fit-acceptance and fallback rule (Section 5.1) and the performance-triggered refit robustness run (Section 8). Added after the simulated-data sanity test of M4 (Section 4a, simulated data only) and before any real-data model fit, forecast or backtest result. The thresholds were fixed without reference to any real-data fit.
- v1.0.3 (2026-12-04): fixed the build and evaluation order (Section 4; previously M4, M3, M0-M2, now M4, M0-M2, evaluation, M3) and added Section 5.2 (freeze-before-evaluation discipline). The order change alters no model setting or result. Disclosure: after v1.0.2, M4 was fitted once in-sample on the first 750-day window (2004-11-19 to 2007-11-12) as Section 4b. All 20 starts converged to one solution and the Section 5.1 rule accepted the fit (volatility ratio 1.98 against X = 1.5). No forecasts or backtest results existed at this point.
- v1.0.4 (2026-12-04): rendering fix only, made after the M4 forecast file was frozen (results/FREEZE_LOG.md, commit ef8318e) and before any breach count or score. In Section 5.1 the macro operatorname was replaced by mathrm because GitHub's math renderer rejects it, and the three acceptance conditions were reformatted as labelled paragraphs because the numbered list broke around the display equation. No setting, rule, threshold, date, model or forecast changed, and the frozen M4 hash is unaffected.
- v1.0.5 (2026-12-05): added Section 6.1, the implementation clarifications for the Section 6 tests. Made after the M4, M0, M1 and M2 forecast files were frozen (Freeze 1 and Freeze 2 in results/FREEZE_LOG.md) and after the evaluation engine passed its simulated-data validation (Kupiec size 5.3%, independence size 1.9%, conditional coverage size 3.4% at a 1% breach rate and all three near 5% at a 10% breach rate; ES test size 3.3% with full power against ES understated by 25%; Diebold-Mariano size 6.1%; FZ0 minimised at the true values; Holm matched statsmodels). No real forecast had been scored, and no breach count, test or score of any real forecast had been computed. No model, setting, threshold, window or forecast changed.
