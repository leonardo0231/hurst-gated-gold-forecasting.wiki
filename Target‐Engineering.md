Target Engineering

The project constructs several target families for each forecast horizon.

Current horizons are:

h ∈ {1, 5, 10, 20}

where h represents future trading days.

Forward Return

Future return is represented using forward log returns.

Conceptually:

r_{t,h} = \log\left(\frac{P_{t+h}}{P_t}\right)

This target is used for the return-regression task and also contributes to classification labels.

Direction Classification

The direction task uses three classes:

DOWN
NEUTRAL
UP

Rather than labeling every positive return as UP and every negative return as DOWN, the framework uses a volatility-aware threshold.

The current target policy uses:

Volatility window:        63 observations
Direction scale k:        0.5
Minimum threshold floor:  5 bps

This creates a neutral region for small movements.

The intention is to avoid treating tiny price changes as economically or statistically meaningful directional moves.

Trade Action Classification

The economic-action target also uses three states:

SHORT
FLAT
LONG

The action definition is connected to an economic threshold rather than merely the mathematical sign of the future return.

The configured round-trip cost components are:

Transaction cost: 3 bps
Slippage:          2 bps
Total convention:  round-trip
Future Variance

The project additionally estimates future realized variance over each forecast horizon.

This produces the target for volatility-regression models.

Future Volatility

Future realized volatility is derived from future return variation.

This task allows the framework to investigate a different market property from directional forecasting.

A model may fail to predict returns while still extracting useful information about future risk.

Target Isolation

Targets are never stored inside the general feature matrix.

The feature matrix and target artifacts remain separated until an explicitly authorized modeling/evaluation stage.

Target Policy

The active target policy identifier is:

final_mvp_v1

This identifier allows outputs to be tied to the exact target-construction convention used during an experiment.