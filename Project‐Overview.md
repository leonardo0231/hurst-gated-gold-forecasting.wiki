Project Overview
Background

Financial markets are noisy, non-stationary systems in which predictive relationships can change over time.

Gold is particularly interesting because its behavior may depend on multiple regimes including trending markets, mean-reverting conditions, changing volatility, liquidity conditions, macroeconomic uncertainty, and shifts in investor behavior.

A forecasting system that assumes one stationary market regime may therefore fail when market dynamics change.

The HGE framework explores whether information about the statistical persistence of the gold price process—represented partly through the Hurst exponent—can complement conventional technical and volatility features.

Main Objective

The primary objective of the project is to develop and evaluate a reproducible machine-learning framework capable of studying several dimensions of future gold-market behavior without introducing future information into model development.

The project does not assume that a statistically accurate forecasting model automatically produces a profitable trading strategy.

Instead, predictive performance and economic performance are evaluated separately.

Research Questions

The project investigates the following questions:

RQ1 — Directional Predictability

Can causal gold-only features distinguish future upward, neutral, and downward price movements better than static majority-class baselines?

RQ2 — Multi-Horizon Behavior

Does predictive performance change across 1-, 5-, 10-, and 20-trading-day horizons?

RQ3 — Hurst-Regime Information

Can Hurst-based information provide useful regime context or support Hurst-gated forecasting candidates?

RQ4 — Return Predictability

Can machine-learning models improve future-return prediction relative to a historical-mean return baseline?

RQ5 — Volatility Predictability

Can causal features improve future realized-volatility forecasts relative to simple historical-variance approaches?

RQ6 — Economic Utility

Can statistically useful predictions generate economically useful trading signals after accounting for transaction costs and slippage?

Scope

The current MVP feature set is intentionally restricted to gold-only information.

Included information:

historical OHLCV data;
returns;
momentum;
moving-average relationships;
rolling volatility;
distributional statistics;
drawdown information;
Hurst-based regime features.

Currently excluded:

macroeconomic data;
COT data;
cross-market features;
safe-haven proxies;
live broker data;
live execution;
GARCH-derived features.

These restrictions reduce research flexibility but make causal availability substantially easier to audit.

Project Philosophy

The project prioritizes:

reproducibility > impressive headline metrics
causality > convenient preprocessing
locked evaluation > repeated test inspection
transparent limitations > unsupported claims
economic validation > classification accuracy alone

For this reason, unsuccessful or negative results are preserved rather than hidden.