Research Pipeline

The repository implements a research lifecycle divided into Phases 0–11.

Phase 0 — Research Protocol

Goal: Freeze the fundamental research rules before modeling.

Defines:

research scope;
allowed information;
leakage rules;
evaluation philosophy;
evidence requirements.
Phase 1 — Data Design and Validation

Goal: Create an auditable market dataset.

Produces:

validated OHLCV data;
causal timestamps;
empirical trading calendar;
label interval templates;
provenance metadata;
data-quality decisions.
Phase 2 — Target Engineering

Goal: Construct forecasting targets.

Targets include:

forward returns;
statistical direction;
economic trade action;
realized variance;
realized volatility.

Horizons:

1, 5, 10, 20 trading days
Phase 3 — Feature Engineering

Goal: Build causal features.

Feature groups:

technical;
volatility;
Hurst/regime.

The phase also performs feature-leakage auditing.

Phase 4 — Modeling

Goal: Train and select models without accessing locked-test truth.

Includes:

chronological splitting;
purged walk-forward validation;
fold-local preprocessing;
baseline candidates;
regularized linear candidates;
tree ensembles;
Hurst-gated candidates;
deterministic model selection;
final refit;
locked-test prediction generation.
Phase 5 — Final Evaluation

Goal: Evaluate frozen models exactly once.

Includes:

locked-target join;
task-specific metrics;
static baseline comparison;
moving-block bootstrap;
FDR correction;
cost-aware backtesting;
limitation registry;
claim registry.
Phase 6 — Manuscript Generation

Goal: Convert validated evidence into a controlled manuscript draft.

Generated research statements must remain traceable to repository artifacts.

Phase 7 — Submission Package

Goal: Build a generic research submission package.

The repository can prepare files but does not fabricate journal submission events.

Phase 8 — Submission Execution Governance

External submission is allowed only when explicitly authorized and journal information is available.

The default implementation remains blocked.

Phase 9 — Editorial Workflow Governance

Tracks possible editorial events such as:

communications;
reviewer requests;
revision actions;
status transitions.

No fake review event is generated.

Phase 10 — Research Lifecycle Governance

Maintains final lifecycle decisions and operating-mode registries.

Phase 11 — Continuation or Closure

The final phase determines whether work should continue or close without silently reopening already locked evidence.

Dependency Direction
Phase 0
   ↓
Phase 1
   ↓
Phase 2
   ↓
Phase 3
   ↓
Phase 4
   ↓
Phase 5
   ↓
Phase 6
   ↓
Phase 7
   ↓
Phases 8–11

Later phases may consume validated artifacts from earlier phases, but earlier scientific decisions must not be retroactively modified based on final outcomes.