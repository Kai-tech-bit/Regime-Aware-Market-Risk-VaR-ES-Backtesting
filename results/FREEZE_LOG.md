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

## Freeze 2: M0 historical simulation, M1 normal, M2 Student-t forecasts

| Item | Value |
|---|---|
| Frozen on | 2026-12-05 (IST), before any breach count, test or score was computed for any model |
| Protocol version | v1.0.4 (rules identical to v1.0.3) |
| Data run | run_20261204T094208_IST |
| Window | W = 750 rolling, re-estimated daily, one-day-ahead, portfolio series |
| Forecasts per model | 4,789, from 2007-11-13 to 2026-11-25, same dates and same losses as the frozen M4 file |
| M0 file / SHA-256 | m0_forecasts.csv / e9a2b90c49f3d3b533890d4f8651e1cc35bca11bb7ba1f1f6cb0cbea2a651416 |
| M1 file / SHA-256 | m1_forecasts.csv / f43d64160fab927945c735792b934061a31caa382e7129e39cc46bed3d3fafaa |
| M2 file / SHA-256 | m2_forecasts.csv / d1a77b81403be451c2a6d78a684f4c82f4a9e3f8ab111279d543907bed54bf0d |
| Columns M0, M1 | loss, var975, es975, var99 |
| Columns M2 | loss, var975, es975, var99, nu, fit_ok, nu_at_upper_bound |

### Estimation conventions

- M0: VaR is the order statistic at position ceil(alpha x 750) of the window losses; ES is the mean of window losses at or above VaR.
- M1: window mean and sample standard deviation (ddof = 1); VaR and ES from the closed-form normal formulas in the protocol.
- M2: Student-t location, scale and degrees of freedom by maximum likelihood on the window losses, with nu bounded to [2.5, 100]; closed-form t VaR and ES. Optimiser: L-BFGS-B, started from the previous day's solution and from nu = 3, 6 and 20, keeping the best likelihood. If a fit fails, the previous parameters are kept.

### Integrity checks (all passed for M0, M1, M2)

Row count equals 4,789; no missing or non-finite values in loss, VaR 97.5%, ES 97.5%, VaR 99%; ES 97.5% at least VaR 97.5% on every day; VaR 99% at least VaR 97.5% on every day; dates strictly increasing; first forecast date after the training window; dates identical to the frozen M4 file; losses identical to the frozen M4 file. A no-lookahead test (replacing all returns from the forecast day onward with random values leaves M0 and M1 forecasts unchanged) passed on 4 random days.

### M2 fit diagnostics

| Item | Value |
|---|---|
| Failed fits (previous parameters kept) | 0 of 4,789 |
| nu minimum / median / maximum | 2.5 / 4.6 / 11.08 |
| Days with nu at the lower bound (2.5) | 60 |
| Days with nu below 3 | 979 |
| Days with nu at the upper bound (100) | 0 |
| Independent check | VaR 97.5% against a separate profile-likelihood fit on 60 random windows: median relative gap 1.2e-6, maximum 2.6e-4 |

### Disclosure: discarded first M2 run

A first M2 run (SHA-256 e91bc233219b45b501b3fcf7c50ed1d802f4184244e16b299bc311b6421f64c4) used a single starting value for nu. A pre-freeze optimiser check on simulated data showed that this could stop at a worse likelihood on some windows, so the starting values were extended to nu = 3, 6 and 20 and M2 was rerun. The first run was never evaluated and no breach count or score had been computed for any model. The M0 and M1 files from both runs have identical hashes.

### Reproducibility note

As for Freeze 1, a rerun reproduces these forecasts numerically but the hash identifies the exact files that will be scored.

### Status at time of freeze

No breach counts, coverage tests, scores or other performance evaluation of M0, M1 or M2 had been computed when this entry was committed.
