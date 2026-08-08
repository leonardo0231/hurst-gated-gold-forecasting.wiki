Research Methodology
Overview

The HGE framework uses an audit-first experimental methodology designed for time-series machine learning.

The central requirement is that no model-selection decision may use information belonging to the locked final test period.

Temporal Causality

For every observation at time t, the available information set is restricted to information known at or before that timestamp.

Formally:

X_t may depend on information ≤ t
y_t,h depends on information > t

Therefore, target information cannot influence feature construction.

Chronological Splitting

Random train/test splitting is prohibited because neighboring financial observations are temporally dependent.

Instead, the project uses:

chronological development data;
purged walk-forward validation;
embargo-aware boundaries;
a globally locked final chronological test block.

The final 20% chronological block is reserved as the locked test set.

Walk-Forward Development

Development uses three outer walk-forward folds.

Conceptually:

Fold 1
TRAIN ────────── VALIDATE

Fold 2
TRAIN ───────────────── VALIDATE

Fold 3
TRAIN ─────────────────────── VALIDATE

Final
DEVELOPMENT ───────────────────────── LOCKED TEST

Training information expands through time while validation always occurs later than training.

Purging

Targets such as 20-day returns overlap multiple future observations.

Without purging, an observation close to a validation boundary could contain target information extending into the validation interval.

Purging removes observations whose label intervals overlap a future evaluation region.

Embargo

An additional temporal separation is used around boundaries where required.

This reduces the possibility of information being indirectly shared between development and evaluation observations.

Fold-Local Preprocessing

Operations that estimate parameters from data must be fitted using training observations only.

Examples include:

scaling;
normalization;
statistical imputation;
feature selection;
learned transformations.

The project does not perform full-sample normalization, winsorization, imputation, ranking, or target-informed feature selection before validation.

Model Selection

Candidate models are compared using aggregated validation metrics.

The locked test set is not used to:

choose model families;
tune hyperparameters;
choose features;
modify thresholds;
optimize trading strategies.

After validation is complete, the selected model map is frozen.

Locked Evaluation

Phase 4 generates predictions for the locked period without attaching true locked-test targets to the prediction artifact.

Only Phase 5 performs the authorized target join.

This design creates a technical separation between prediction and final truth inspection.

Statistical Testing

Final model-versus-baseline comparisons use a moving-block bootstrap.

Current evaluation configuration:

Bootstrap iterations: 5000
Bootstrap seed:       42
Block length:         20

Multiple-comparison control is performed using False Discovery Rate correction.

Economic Evaluation

Machine-learning metrics are not treated as evidence of profitability.

Trade-action predictions are additionally evaluated through a cost-aware backtest.

This distinction is central to the methodology:

Predictive Skill ≠ Trading Profitability