# SCORING 1: M0, M1, M2 and M4 (first evaluation of real forecasts)

Recorded 2026-12-05 (IST), protocol v1.0.5, data run run_20261204T094208_IST. All numbers below are copied from the notebook output of the scoring cell. M3a and M3b have not been built, so the Holm adjustment is INTERIM (a family of 3 comparisons against M0; it becomes 5 when M3a and M3b are added).

## Inputs and checks

- Frozen forecast files were verified by SHA-256 against results/FREEZE_LOG.md immediately before scoring: M4 b81639bd..., M0 e9a2b90c..., M1 f43d6416..., M2 d1a77b81... (full hashes in FREEZE_LOG.md). All matched.
- 4,789 forecast days per model, identical dates and losses. 105 M4 fallback days confirmed.
- Evaluation engine validated on simulated data before scoring (Cells 4 and 5, all checks passed; see v1.0.5 in PROTOCOL.md).
- Transparency note: the first run of the scoring cell stopped at its own self-check, before any model was scored, because a helper function was missing from the notebook session. The helper was defined and the cell rerun unchanged. No result was seen before that.

## VaR99 backtest (all 4,789 days, expected breaches 47.9)

| Model | Breaches | Rate % | Kupiec p | Independence p | Cond. coverage p | Green / yellow / red share | Max in 250 days |
|---|---|---|---|---|---|---|---|
| M0 | 59 | 1.232 | 0.1195 | 7.149e-05 | 0.0001119 | 0.809 / 0.110 / 0.081 | 16 |
| M1 | 89 | 1.858 | 9.618e-08 | 5.453e-09 | 2.721e-14 | 0.686 / 0.182 / 0.132 | 25 |
| M2 | 62 | 1.295 | 0.04998 | 0.000129 | 9.617e-05 | 0.771 / 0.146 / 0.083 | 17 |
| M4 | 84 | 1.754 | 2.149e-06 | 0.0006866 | 4.178e-08 | 0.591 / 0.380 / 0.028 | 13 |

## ES 97.5% test (all days, expected VaR 97.5% breaches about 119.7)

| Model | Breaches | Z | One-sided p |
|---|---|---|---|
| M0 | 135 | 0.05388 | 0.2184 |
| M1 | 141 | 0.3011 | 0.003199 |
| M2 | 153 | 0.08324 | 0.1574 |
| M4 | 166 | 0.1050 | 0.07279 |

## FZ0 joint score (lower is better) versus M0, all days

| Model | Mean FZ0 | Difference vs M0 | DM | One-sided p (better) | Two-sided p | Holm p (interim) | Adequate | Shows improvement |
|---|---|---|---|---|---|---|---|---|
| M0 | -3.905 | n/a | n/a | n/a | n/a | n/a | No | n/a |
| M1 | -3.856 | +0.04906 | 1.553 | 0.9398 | 0.1205 | 1 | No | No |
| M2 | -3.870 | +0.03456 | 1.501 | 0.9333 | 0.1334 | 1 | No | No |
| M4 | -3.952 | -0.04764 | -1.189 | 0.1172 | 0.2344 | 0.3516 | No | No |

Adequate = Kupiec and conditional coverage not rejected at 5% for VaR99, and the ES test not rejected at 5% (Section 7). No model is adequate on the full period, so by Section 7 none shows improvement over M0.

## Stress windows (all days)

| Window | Days | Model | VaR99 breaches | VaR97.5 breaches | Mean FZ0 |
|---|---|---|---|---|---|
| 2008-09 to 2009-03 | 146 | M0 | 12 | 25 | -0.615 |
| 2008-09 to 2009-03 | 146 | M1 | 22 | 27 | 0.2609 |
| 2008-09 to 2009-03 | 146 | M2 | 14 | 29 | -0.1487 |
| 2008-09 to 2009-03 | 146 | M4 | 7 | 11 | -2.008 |
| 2020-02 to 2020-06 | 93 | M0 | 9 | 15 | 1.877 |
| 2020-02 to 2020-06 | 93 | M1 | 11 | 12 | 3.454 |
| 2020-02 to 2020-06 | 93 | M2 | 9 | 15 | 3.19 |
| 2020-02 to 2020-06 | 93 | M4 | 8 | 10 | 2.779 |
| 2022 | 251 | M0 | 3 | 10 | -3.856 |
| 2022 | 251 | M1 | 4 | 7 | -3.851 |
| 2022 | 251 | M2 | 2 | 11 | -3.857 |
| 2022 | 251 | M4 | 6 | 19 | -3.545 |

## Excluding the 105 M4 fallback days (4,684 days kept, same days for all models)

| Model | VaR99 breaches | Rate % | Kupiec p | Independence p | Cond. coverage p | ES breaches | ES Z | ES p | Mean FZ0 | Diff vs M0 | DM | One-sided p | Holm p (interim) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| M0 | 54 | 1.153 | 0.3047 | 2.788e-05 | 9.094e-05 | 129 | 0.04436 | 0.2583 | -3.920 | n/a | n/a | n/a | n/a |
| M1 | 83 | 1.772 | 1.679e-06 | 1.154e-09 | 9.464e-14 | 135 | 0.2916 | 0.002599 | -3.877 | +0.04334 | 1.356 | 0.9124 | 1 |
| M2 | 56 | 1.196 | 0.1919 | 4.337e-05 | 0.0001 | 147 | 0.0733 | 0.1918 | -3.888 | +0.03202 | 1.368 | 0.9144 | 1 |
| M4 | 82 | 1.751 | 3.051e-06 | 0.0005793 | 4.992e-08 | 163 | 0.09761 | 0.09498 | -3.963 | -0.04263 | -1.068 | 0.1427 | 0.4281 |

## Reading of the results (observations, not conclusions)

- Under Section 7, no model is adequate and none shows improvement over M0. This holds with and without the M4 fallback days.
- M4 has the lowest mean FZ0 but the difference from M0 is not significant (one-sided p 0.117 before Holm, 0.35 after interim Holm).
- Breach clustering is rejected for all four models. The independence and conditional coverage tests are known to be conservative at this breach rate (PROTOCOL.md Section 6.1), so these rejections are not weak.
- M1 (normal) is worst on VaR99 and the ES test, as expected for fat-tailed returns.
- In the three stress windows M4 is better than M0 in 2008-09 to 2009-03 and worse in 2020 (mean score) and 2022. This is an observation from three windows on one historical path. It has not been tested and is not a conclusion.
- All four models have VaR 97.5% breach counts above the nominal 2.5% (M0 135, M1 141, M2 153, M4 166 of 4,789). The protocol does not test this level, so any further test of it would be exploratory and must be logged before it is run.

## Limitations and disclosures

- Holm values are interim until M3a and M3b are scored.
- The Kupiec p-value for M2 (0.04998) is just under the 5% line; the classification is sensitive to it.
- The M3 acceptance rule required by PROTOCOL.md Section 5.1 will be written after these results were seen. It will use training-window information only and will be logged as a disclosure.
- No forecast, setting or test was changed after these results were seen.

## Scoring output files (SHA-256 of CSV files in the run folder scoring_v1)

| File | SHA-256 |
|---|---|
| es975_all.csv | 9ccf45c1baeb9d3ed9a7a9f672f575236c55d9ed77692dd4f86d6b926e0f9621 |
| es975_excl_fallback.csv | e23fa065564ff8f621fcbf97e769fdcda66335729edeeb4c1753db6c5386e529 |
| scores_all.csv | 27b875b1ac90d3ab25c62062373e85454742b2c5aabca3105b10f95bb585fb9d |
| scores_excl_fallback.csv | a3e13097261a03467c96d1046f66db05be4be0ee59abc5bd9633a6708b778288 |
| stress.csv | 0c1b728a4f658b6bf4516166deaec53adec27d7a426586984e27a2ef9b5f0e08 |
| var99_all.csv | d89d92f015df09f9cbb4719f174a908ca4ae8ef67555853e2ab3ece933d1e073 |
| var99_excl_fallback.csv | a5abf98ef09448b59f0ec27e62b7b547717d707833545e7ddbe1f5a739822c9c |
