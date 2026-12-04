# FREEZE LOG

This file records forecast files that were frozen BEFORE any evaluation, as required by PROTOCOL.md Section 5.2 (v1.0.3). Entries are append-only.

## Freeze 1: M4 two-state Markov-switching forecasts

| Item | Value |
|---|---|
| Frozen on | 2026-12-04 (IST), before any breach count, test or score was computed |
| Protocol version | v1.0.3 |
| Data run | run_20261204T094208_IST |
| File | m4_forecasts.csv |
| SHA-256 | b81639bdfb929ca1f78f988fccbe62c40bd05cb8919c75e0063fa5e5f8b3709e |
| Forecasts | 4,789 (one-day-ahead, portfolio) |
| First forecast date | 2007-11-13 |
| Last forecast date | 2026-11-25 |
| Window / refit | W = 750 rolling, refit every 21 trading days (229 refits) |
| Columns | loss, var975, es975, var99, p_stress_pred, refit_id, mode, params_from_refit, fallback_day |

### Refit outcomes (Section 5.1 acceptance rule)

| Outcome | Count |
|---|---|
| Refits accepted (new fit used) | 224 |
| Refits rejected, previous parameters kept | 5 (all failed condition 3: a regime stationary probability below 5%) |
| Refits rejected, single-regime normal fallback | 0 |
| Refits with no converged fit | 0 |
| Refits failing condition 2 (volatility ratio) | 0 |
| Fallback days (kept-previous or normal) | 105 of 4,789 |
| Warm start chosen / random start chosen | 60 / 169 |

Results will be reported with and without the 105 fallback days, as the protocol requires.

### Integrity checks (all passed)

Row count equals 4,789; no missing or non-finite values in loss, VaR 97.5%, ES 97.5%, VaR 99%; ES 97.5% at least VaR 97.5% on every day; VaR 99% at least VaR 97.5% on every day; dates strictly increasing; first forecast date after the training window; predicted stress probability within [0, 1] on all regime-model days.

### Reproducibility note

Environment: statsmodels 0.15.0, numpy 2.4.6, scipy 1.16.3. Refitting the same window with the same seed reproduces the VaR forecasts to about 3e-6 of the average VaR, not bit for bit. The hash above identifies the exact file that will be scored; a rerun will match numerically but not byte for byte.

### Status at time of freeze

No breach counts, coverage tests, scores or other performance evaluation of this file had been computed when this entry was committed.
