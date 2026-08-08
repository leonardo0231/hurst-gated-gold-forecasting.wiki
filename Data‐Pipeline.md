Data Pipeline
Current Data Source

The default project execution uses a deterministic, non-confidential sample OHLCV dataset.

The sample represents a GC-like continuous gold-futures series for software verification.

Configured asset:

Primary asset: COMEX Gold Futures continuous front-month
Symbol:        GC
Price field:   close
Mode:          MVP / offline

The sample dataset is not exchange-certified or paper-grade market evidence.

Required CSV Schema

A custom source must contain:

date
open
high
low
close
volume

Example:

date,open,high,low,close,volume
2026-01-02,2000,2020,1990,2010,1000
Validation Rules

The source contract checks that:

dates are ordered;
dates are unique;
prices are positive;
volume is non-negative;
values are finite;
OHLC relationships are internally valid.

Typical OHLC consistency requires:

low ≤ open ≤ high
low ≤ close ≤ high
Temporal Availability

Phase 1 assigns causal availability timestamps.

The MVP configuration uses an assumed decision timestamp of:

22:00 UTC

This is an explicit implementation assumption rather than an exchange-certified settlement timestamp.

Trading Calendar

Rather than assuming that every weekday is necessarily valid, the pipeline builds an empirical calendar from the validated source.

Future target horizons therefore follow observed trading observations.

Data Provenance

The framework records metadata describing:

source type;
asset;
assumptions;
dataset status;
processing decisions;
paper-grade readiness.
Paper-Grade Status

The default sample execution is marked:

paper_grade_status: NOT_READY

This distinction is intentional.

A successful software run proves that the pipeline executes correctly. It does not prove that the same result exists in real financial markets.

Using Your Own CSV

Run:

uv run hge-gold run \
  --config configs/pipeline.yaml \
  --source-csv /absolute/path/gold.csv

Before treating outputs as research evidence, the real data source should additionally provide auditable documentation of:

data vendor;
instrument definition;
timestamps;
continuous-contract construction;
roll methodology;
missing observations;
corrections and adjustments.