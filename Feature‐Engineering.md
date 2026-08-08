Feature Engineering
Overview

Phase 3 generates a gold-only causal feature set.

Feature set identifier:

gold_only_mvp_feature_set_v1

All registered features are designed to avoid future and target information.

Technical Features
Rolling Mean Returns
ret_mean_5
ret_mean_10
ret_mean_20
ret_mean_63

These features summarize average recent return behavior.

Momentum
momentum_5
momentum_10
momentum_20
momentum_63

Momentum features estimate the strength and direction of recent price movement.

Moving-Average Distance
ma_distance_5
ma_distance_10
ma_distance_20
ma_distance_63

These measure the relative position of price compared with trailing averages.

Additional Technical Features
ret_lag_1
reversal_5
rolling_skew_20
rolling_kurtosis_20
rolling_drawdown_63
range_hl_1

Together they represent short-term return behavior, reversal effects, distribution shape, drawdown state, and daily price range.

Volatility Features
rolling_vol_5
rolling_vol_10
rolling_vol_20
rolling_vol_63
ewma_vol_20
realized_var_trailing_20
vol_zscore_252
vol_regime_label

These describe both local volatility and longer-term volatility regimes.

Hurst Features
hurst_rs_63
hurst_rs_126
hurst_zscore_252
hurst_delta_20
hurst_regime_label

These features attempt to describe persistence and changing long-memory characteristics of the observed series.

See [Hurst Exponent](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Hurst-Exponent) for more information.

No Global Statistical Preprocessing

The Phase 3 feature matrix does not perform full-sample:

normalization
statistical imputation
winsorization
ranking
target-based feature selection

Any learned preprocessing required by a model must be fitted inside its training fold.

Deferred Features

GARCH-derived features are currently:

DEFERRED

They are therefore not available to Phase 4 models.

Forbidden Feature Groups in the Current MVP

The following groups are intentionally excluded:

cross_market
COT
macro
safe_haven

This restriction ensures that the MVP is based only on information derived from the gold series itself.