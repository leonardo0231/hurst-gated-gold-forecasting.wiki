Evaluation
Overview

Phase 5 is the first stage authorized to combine locked predictions with locked-test truth.

Each forecasting task uses a metric appropriate to its objective.

Direction Classification

Primary metric:

Macro-F1

Secondary metric:

Balanced Accuracy

Macro-F1 gives equal importance to each class rather than allowing the largest class to dominate the result.

Trade Action Classification

The trade-action task also uses:

Macro-F1
Balanced Accuracy

The classes correspond to economic action states such as long, flat, and short.

Return Regression

Primary metric:

RMSE

Secondary metrics:

MAE
Directional Sign Accuracy

RMSE penalizes larger prediction errors more strongly than MAE.

Volatility Regression

Primary metric:

QLIKE

Additional metrics:

RMSE of variance
MAE of variance
Static Baselines

Final models are compared with pre-registered static baselines.

Examples:

Direction → majority-class baseline
Return    → historical mean return
Action    → flat/majority baseline
Variance  → historical variance

Baselines are selected before locked-test evaluation.

Bootstrap Inference

Time-series observations are dependent, so ordinary IID resampling is inappropriate.

The framework uses a moving-block bootstrap.

Configuration:

Iterations: 5000
Seed:       42
Block:      20 observations
Multiple Comparisons

Several horizons and tasks are evaluated simultaneously.

False Discovery Rate correction is therefore applied to produce adjusted q values.

This reduces the probability of declaring a result meaningful merely because many statistical tests were performed.

Interpretation

The framework separates three questions:

1. Is the predictive metric numerically better?
2. Is the improvement statistically supported?
3. Does the prediction produce economic value?

A model may satisfy one criterion while failing the others.