Validation Strategy
Why Random Validation Is Inappropriate

Financial time series contain temporal dependence.

A random split can place future observations inside training while earlier observations appear in validation.

This can create unrealistic estimates of performance.

HGE therefore uses chronological validation only.

Global Locked Test

The final:

20%

of the chronological dataset is globally reserved as the locked test block.

It is not available during model development.

Development Validation

Configuration:

Walk-forward folds:  3
Validation fraction: 0.15
Minimum train rows:  160
Walk-Forward Structure

A conceptual representation:

TIME ───────────────────────────────────────────────>

Fold 1
[ TRAIN                    ][ VALID ]

Fold 2
[ TRAIN                           ][ VALID ]

Fold 3
[ TRAIN                                  ][ VALID ]

Final
[             DEVELOPMENT                     ][ LOCKED ]

The training region always occurs before validation.

Purged Validation

Prediction targets extend into the future.

For example, a 20-day target attached to date t contains information extending to approximately t+20.

Observations whose target interval overlaps the evaluation region are removed from the corresponding training boundary.

Embargo

Where applicable, an additional temporal gap reduces potential boundary contamination.

Fold-Local Processing

Model preprocessing is learned independently inside each training fold.

This prevents information such as future feature means or variances from affecting earlier predictions.

Validation Aggregation

Candidate models are evaluated across outer validation folds.

Model selection is based on aggregated task-specific primary metrics.

Freeze Point

Once selected models are chosen, the selected-model map is frozen.

From that point onward, the locked test cannot legitimately be used to redesign:

models;
features;
thresholds;
preprocessing;
strategy parameters.

This distinction is critical for interpreting the final test as unseen evidence.