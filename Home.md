<html>
<body>
<!--StartFragment--><h1><span>FILE: Home.md</span></h1><h1><span>HGE — Hurst-Gated Gold Forecasting Framework</span></h1><p class="isSelectedEnd"><span>Welcome to the documentation for </span><strong><span>HGE — Hurst-Gated Gold Forecasting Framework</span></strong><span>, an audit-first machine-learning research framework for studying multi-horizon forecasting of gold-market behavior.</span></p><p class="isSelectedEnd"><span>The project investigates whether causal information extracted from historical gold OHLCV data—including technical, volatility, and Hurst-exponent features—can provide statistically meaningful information about future market direction, returns, trading actions, and volatility.</span></p><p class="isSelectedEnd"><span>The framework is intentionally designed around </span><strong><span>research reproducibility, temporal causality, leakage prevention, locked evaluation, and explicit separation between statistical performance and economic usefulness</span></strong><span>.</span></p><blockquote><p class="isSelectedEnd"><strong><span>Important:</span></strong><span> The default repository execution uses deterministic sample data for software verification. It is not paper-grade market evidence and must not be interpreted as an investment or trading system.</span></p></blockquote><h2><span>Main Research Tasks</span></h2><p class="isSelectedEnd"><span>The framework evaluates four prediction tasks:</span></p>
Task | Description
-- | --
Direction Classification | Predict upward, neutral, or downward future price direction
Return Regression | Predict future log return
Trade Action Classification | Predict long, flat, or short economic action
Volatility Regression | Predict future realized variance/volatility

<p class="isSelectedEnd"><span>The 1-, 5-, and 10-day comparisons remain statistically supported after FDR correction.</span></p><p class="isSelectedEnd"><span>The 20-day result does not meet the conventional 5% corrected threshold.</span></p><h2><span>Volatility Regression</span></h2><p class="isSelectedEnd"><span>Selected volatility models produce valid forecasts across all horizons.</span></p><p class="isSelectedEnd"><span>However, under the registered QLIKE comparison, the selected models do not outperform the historical-variance static baseline.</span></p><p class="isSelectedEnd"><span>This means that statistical difference alone should not be interpreted as improvement.</span></p><h2><span>Economic Backtest</span></h2><p class="isSelectedEnd"><span>The primary 1-day trade-action strategy remains negative under every tested transaction-cost scenario.</span></p><p class="isSelectedEnd"><span>At the main 5 bps cost level:</span></p><pre dir="ltr"><code dir="ltr"><span>Net return:     -33.24%
Sharpe ratio:   -3.57
Max drawdown:   -35.34%</span></code></pre><p class="isSelectedEnd"><span>The current implementation therefore does not demonstrate economic profitability.</span></p><h2><span>Overall Conclusion</span></h2><p class="isSelectedEnd"><span>The sample execution supports several engineering conclusions:</span></p><p class="isSelectedEnd"><strong><span>Supported</span></strong></p><ul data-spread="false"><li><span>causal end-to-end pipeline execution;</span></li><li><span>leakage controls;</span></li><li><span>chronological model selection;</span></li><li><span>locked-test isolation;</span></li><li><span>direction models outperform static baselines numerically;</span></li><li><span>strongest direction evidence appears at 5- and 10-day horizons;</span></li><li><span>trade-action classification contains measurable predictive information in several horizons.</span></li></ul><p class="isSelectedEnd"><strong><span>Not Supported</span></strong></p><ul data-spread="false"><li><span>reliable continuous return prediction;</span></li><li><span>superior volatility prediction against the historical-variance baseline;</span></li><li><span>profitable trading performance;</span></li><li><span>live-market performance claims;</span></li><li><span>paper-grade scientific claims from the default sample dataset.</span></li></ul><p class="isSelectedEnd"><span>The central conclusion is therefore:</span></p><blockquote><p class="isSelectedEnd"><span>The current framework demonstrates a rigorous and reproducible forecasting research architecture, but the default execution does not demonstrate a financially exploitable trading edge.</span></p></blockquote><div contenteditable="false"><hr></div><h1><span>FILE: Architecture.md</span></h1><h1><span>Architecture</span></h1><h2><span>System Philosophy</span></h2><p class="isSelectedEnd"><span>The project uses a forward-only research dependency structure.</span></p><pre dir="ltr"><code dir="ltr"><span>audited data
     ↓
targets
     ↓
causal features
     ↓
purged modeling
     ↓
locked evaluation
     ↓
manuscript
     ↓
submission package
     ↓
lifecycle governance</span></code></pre><p class="isSelectedEnd"><span>A later phase must not silently redefine scientific choices made by an earlier locked phase.</span></p><h2><span>Core Package</span></h2><p class="isSelectedEnd"><span>Main source code is located under:</span></p><pre dir="ltr"><code dir="ltr"><span>src/hge_gold/</span></code></pre><p class="isSelectedEnd"><span>Core scientific modules include:</span></p><h3><code dir="ltr"><span>data</span></code></h3><p class="isSelectedEnd"><span>Responsible for:</span></p><ul data-spread="false"><li><span>source loading;</span></li><li><span>schema validation;</span></li><li><span>timestamps;</span></li><li><span>calendars;</span></li><li><span>provenance;</span></li><li><span>Phase 1 artifacts.</span></li></ul><h3><code dir="ltr"><span>targets</span></code></h3><p class="isSelectedEnd"><span>Responsible for:</span></p><ul data-spread="false"><li><span>forward returns;</span></li><li><span>direction labels;</span></li><li><span>action labels;</span></li><li><span>realized variance;</span></li><li><span>target leakage audits.</span></li></ul><h3><code dir="ltr"><span>features</span></code></h3><p class="isSelectedEnd"><span>Responsible for:</span></p><ul data-spread="false"><li><span>technical features;</span></li><li><span>volatility features;</span></li><li><span>Hurst features;</span></li><li><span>feature registries;</span></li><li><span>causal feature auditing.</span></li></ul><h3><code dir="ltr"><span>modeling</span></code></h3><p class="isSelectedEnd"><span>Responsible for:</span></p><ul data-spread="false"><li><span>temporal splits;</span></li><li><span>purged walk-forward folds;</span></li><li><span>candidate training;</span></li><li><span>validation metrics;</span></li><li><span>model selection;</span></li><li><span>final refit;</span></li><li><span>locked predictions.</span></li></ul><h3><code dir="ltr"><span>evaluation</span></code></h3><p class="isSelectedEnd"><span>Responsible for:</span></p><ul data-spread="false"><li><span>locked-test truth join;</span></li><li><span>final metrics;</span></li><li><span>static baseline comparison;</span></li><li><span>bootstrap inference;</span></li><li><span>FDR correction;</span></li><li><span>economic backtesting.</span></li></ul><h3><code dir="ltr"><span>pipeline</span></code></h3><p class="isSelectedEnd"><span>Coordinates execution across project phases.</span></p><h3><code dir="ltr"><span>artifacts</span></code></h3><p class="isSelectedEnd"><span>Provides artifact creation and status handling.</span></p><h3><code dir="ltr"><span>config</span></code></h3><p class="isSelectedEnd"><span>Loads and validates experiment configuration.</span></p><h3><code dir="ltr"><span>governance</span></code></h3><p class="isSelectedEnd"><span>Controls manuscript/submission lifecycle states and prevents unauthorized external behavior.</span></p><h3><code dir="ltr"><span>api</span></code></h3><p class="isSelectedEnd"><span>Provides the small ASGI service.</span></p><h2><span>Artifact-First Design</span></h2><p class="isSelectedEnd"><span>The project uses the filesystem as its authoritative research store.</span></p><p class="isSelectedEnd"><span>No database is required by the locked research specification.</span></p><p class="isSelectedEnd"><span>Outputs are written as:</span></p><pre dir="ltr"><code dir="ltr"><span>JSON
CSV
Parquet
Joblib
Markdown
SHA-256 metadata</span></code></pre><h2><span>Decision Hashing</span></h2><p class="isSelectedEnd"><span>Important decisions are serialized deterministically and associated with hashes.</span></p><p class="isSelectedEnd"><span>This makes it easier to detect accidental changes to frozen research decisions.</span></p><h2><span>Artifact Status Vocabulary</span></h2><p class="isSelectedEnd"><span>Generated artifacts may use statuses such as:</span></p><pre dir="ltr"><code dir="ltr"><span>CREATED
NOT_REQUIRED
DEFERRED
MISSING_REQUIRED
INVALID</span></code></pre><p class="isSelectedEnd"><span>This is preferable to fabricating missing results.</span></p><p class="isSelectedEnd"><span>For example, an external journal receipt that does not exist should be represented as absent/blocked rather than generating a fake successful submission.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: Installation-and-Usage.md</span></h1><h1><span>Installation and Usage</span></h1><h2><span>Requirements</span></h2><p class="isSelectedEnd"><span>Recommended environment:</span></p><pre dir="ltr"><code dir="ltr"><span>Python: 3.11–3.13
uv:     0.8+
RAM:    approximately 1 GB free for the default run</span></code></pre><h2><span>Clone Repository</span></h2><pre dir="ltr"><code dir="ltr"><span>git clone https://github.com/leonardo0231/hurst-gated-gold-forecasting.git
cd hurst-gated-gold-forecasting</span></code></pre><h2><span>Install Dependencies</span></h2><pre dir="ltr"><code dir="ltr"><span>uv sync --extra dev</span></code></pre><p class="isSelectedEnd"><span>The committed:</span></p><pre dir="ltr"><code dir="ltr"><span>uv.lock</span></code></pre><p class="isSelectedEnd"><span>is authoritative for reproducible dependency resolution.</span></p><h2><span>Run the Complete Pipeline</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run hge-gold run --config configs/pipeline.yaml</span></code></pre><p class="isSelectedEnd"><span>The default command uses local deterministic sample data.</span></p><p class="isSelectedEnd"><span>No external market feed is automatically downloaded.</span></p><h2><span>Run with Custom Data</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run hge-gold run \
  --config configs/pipeline.yaml \
  --source-csv /absolute/path/gold.csv</span></code></pre><p class="isSelectedEnd"><span>Required columns:</span></p><pre dir="ltr"><code dir="ltr"><span>date
open
high
low
close
volume</span></code></pre><h2><span>Start API</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run uvicorn hge_gold.api:app \
  --host 127.0.0.1 \
  --port 8000</span></code></pre><p class="isSelectedEnd"><span>Test:</span></p><pre dir="ltr"><code dir="ltr"><span>curl http://127.0.0.1:8000/health</span></code></pre><p class="isSelectedEnd"><span>and:</span></p><pre dir="ltr"><code dir="ltr"><span>curl http://127.0.0.1:8000/status</span></code></pre><h2><span>Docker</span></h2><p class="isSelectedEnd"><span>Build:</span></p><pre dir="ltr"><code dir="ltr"><span>docker compose build</span></code></pre><p class="isSelectedEnd"><span>Start:</span></p><pre dir="ltr"><code dir="ltr"><span>docker compose up -d</span></code></pre><p class="isSelectedEnd"><span>Test:</span></p><pre dir="ltr"><code dir="ltr"><span>curl http://localhost:8000/health</span></code></pre><h2><span>Configuration</span></h2><p class="isSelectedEnd"><span>Main configuration:</span></p><pre dir="ltr"><code dir="ltr"><span>configs/pipeline.yaml</span></code></pre><p class="isSelectedEnd"><span>The configuration controls:</span></p><ul data-spread="false"><li><span>execution mode;</span></li><li><span>data policy;</span></li><li><span>target horizons;</span></li><li><span>transaction costs;</span></li><li><span>feature windows;</span></li><li><span>Hurst windows;</span></li><li><span>validation;</span></li><li><span>model families;</span></li><li><span>bootstrap settings;</span></li><li><span>governance permissions.</span></li></ul><p class="isSelectedEnd"><span>Research parameters should not be changed after examining locked-test results and then presented as if they had been pre-specified.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: API.md</span></h1><h1><span>API</span></h1><p class="isSelectedEnd"><span>The project includes a deliberately small ASGI API.</span></p><p class="isSelectedEnd"><span>It is designed for status inspection and data-contract validation—not trading.</span></p><h2><span>Start Server</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run uvicorn hge_gold.api:app \
  --host 127.0.0.1 \
  --port 8000</span></code></pre><h2><code dir="ltr"><span>GET /health</span></code></h2><p class="isSelectedEnd"><span>Returns service health information and current non-live operating mode.</span></p><p class="isSelectedEnd"><span>Example:</span></p><pre dir="ltr"><code dir="ltr"><span>curl http://127.0.0.1:8000/health</span></code></pre><h2><code dir="ltr"><span>GET /status</span></code></h2><p class="isSelectedEnd"><span>Returns information from the latest pipeline execution.</span></p><p class="isSelectedEnd"><span>Example:</span></p><pre dir="ltr"><code dir="ltr"><span>curl http://127.0.0.1:8000/status</span></code></pre><p class="isSelectedEnd"><span>If no execution report exists, the API reports that the pipeline has not yet executed.</span></p><h2><code dir="ltr"><span>POST /validate-data</span></code></h2><p class="isSelectedEnd"><span>Validates an in-memory OHLCV payload against the Phase 1 source contract.</span></p><p class="isSelectedEnd"><span>Example:</span></p><pre dir="ltr"><code dir="ltr"><span>curl -X POST http://127.0.0.1:8000/validate-data \
  -H "Content-Type: application/json" \
  -d '{
    "rows": <span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[
      {
        "date": "2026-01-02",
        "open": 2000,
        "high": 2020,
        "low": 1990,
        "close": 2010,
        "volume": 1000
      }
    ]</span>
  }'</span></code></pre><p class="isSelectedEnd"><span>The endpoint:</span></p><ul data-spread="false"><li><span>validates the payload;</span></li><li><span>does not persist it;</span></li><li><span>does not start training;</span></li><li><span>does not execute trades.</span></li></ul><h2><span>Intentionally Missing Endpoints</span></h2><p class="isSelectedEnd"><span>The API intentionally provides no endpoints for:</span></p><pre dir="ltr"><code dir="ltr"><span>live order execution
broker authentication
credential storage
journal submission
model selection
automatic retraining</span></code></pre><p class="isSelectedEnd"><span>These omissions are part of the project safety boundary.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: Testing-and-Reproducibility.md</span></h1><h1><span>Testing and Reproducibility</span></h1><h2><span>Testing Philosophy</span></h2><p class="isSelectedEnd"><span>A research pipeline must validate both software behavior and research invariants.</span></p><p class="isSelectedEnd"><span>A green application that silently leaks target information is not scientifically valid.</span></p><p class="isSelectedEnd"><span>The automated test suite therefore covers both conventional software behavior and financial-ML research constraints.</span></p><h2><span>Pytest</span></h2><p class="isSelectedEnd"><span>Run:</span></p><pre dir="ltr"><code dir="ltr"><span>uv run pytest</span></code></pre><p class="isSelectedEnd"><span>Full coverage execution:</span></p><pre dir="ltr"><code dir="ltr"><span>uv run pytest \
  --junitxml=artifacts/test-results/pytest-junit.xml \
  --cov=hge_gold \
  --cov-report=term-missing \
  --cov-report=html:artifacts/test-results/htmlcov</span></code></pre><h2><span>Ruff</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run ruff check .</span></code></pre><h2><span>Mypy</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run mypy src/hge_gold</span></code></pre><h2><span>Bandit</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run bandit \
  -q \
  -r src/hge_gold \
  -f json \
  -o artifacts/test-results/bandit.json</span></code></pre><h2><span>Dependency Audit</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run pip-audit \
  --format json \
  --output artifacts/test-results/pip-audit.json</span></code></pre><h2><span>Research Tests</span></h2><p class="isSelectedEnd"><span>The suite checks important invariants including:</span></p><pre dir="ltr"><code dir="ltr"><span>data schema validation
OHLC edge cases
target formulas
threshold conversion
target leakage
feature leakage
Hurst bounds
feature/target separation
chronological splitting
locked-test isolation
prediction probability validity
selected-model coverage
Phase 5 truth join
transaction cost accounting
artifact statuses
decision hashes
API behavior
end-to-end execution</span></code></pre><h2><span>Failure Policy</span></h2><p class="isSelectedEnd"><span>A failing test must not simply be removed or skipped to make the build appear successful.</span></p><p class="isSelectedEnd"><span>Likewise, unavailable integrations should be reported as blocked or simulated.</span></p><p class="isSelectedEnd"><span>The default offline project intentionally does not claim successful testing against:</span></p><pre dir="ltr"><code dir="ltr"><span>real brokers
paid data vendors
journal portals
live order execution
external credentials</span></code></pre><h2><span>Reproducibility</span></h2><p class="isSelectedEnd"><span>Reproducibility is supported through:</span></p><ul data-spread="false"><li><span>deterministic random seed;</span></li><li><span>configuration-controlled execution;</span></li><li><code dir="ltr"><span>uv.lock</span></code><span>;</span></li><li><span>frozen model-selection artifacts;</span></li><li><span>artifact hashes;</span></li><li><span>explicit data provenance;</span></li><li><span>stored evaluation reports.</span></li></ul><p class="isSelectedEnd"><span>The default project seed is:</span></p><pre dir="ltr"><code dir="ltr"><span>42</span></code></pre><div contenteditable="false"><hr></div><h1><span>FILE: Artifacts-and-Outputs.md</span></h1><h1><span>Artifacts and Outputs</span></h1><p class="isSelectedEnd"><span>The project generates explicit artifacts at every major stage.</span></p><h2><span>Processed Targets</span></h2><pre dir="ltr"><code dir="ltr"><span>data/processed/targets/gold_multitask_targets.parquet</span></code></pre><p class="isSelectedEnd"><span>Contains constructed forecasting targets.</span></p><h2><span>Feature Matrix</span></h2><pre dir="ltr"><code dir="ltr"><span>data/processed/features/gold_feature_matrix.parquet</span></code></pre><p class="isSelectedEnd"><span>Contains causal model features without target columns.</span></p><h2><span>Modeling Base</span></h2><pre dir="ltr"><code dir="ltr"><span>data/processed/modeling_base/phase3_modeling_base_gold_only.parquet</span></code></pre><p class="isSelectedEnd"><span>Provides the registered modeling dataset under the current target policy.</span></p><h2><span>Locked Predictions</span></h2><pre dir="ltr"><code dir="ltr"><span>data/predictions/phase4/phase4_locked_test_predictions.parquet</span></code></pre><p class="isSelectedEnd"><span>Contains predictions produced before final locked truth is attached.</span></p><h2><span>Selected Model Map</span></h2><pre dir="ltr"><code dir="ltr"><span>artifacts/metadata/phase4_selected_model_map.json</span></code></pre><p class="isSelectedEnd"><span>Records the frozen selected model for every task and horizon.</span></p><h2><span>Final Metrics</span></h2><pre dir="ltr"><code dir="ltr"><span>artifacts/metadata/phase5_locked_test_metrics_report.csv</span></code></pre><p class="isSelectedEnd"><span>Contains final task-level locked-test metrics.</span></p><h2><span>Baseline Comparison</span></h2><pre dir="ltr"><code dir="ltr"><span>artifacts/metadata/phase5_baseline_comparison_report.csv</span></code></pre><p class="isSelectedEnd"><span>Compares selected models against registered baselines.</span></p><h2><span>Statistical Significance</span></h2><pre dir="ltr"><code dir="ltr"><span>artifacts/metadata/phase5_statistical_significance_report.csv</span></code></pre><p class="isSelectedEnd"><span>Contains bootstrap tests and FDR-adjusted q-values.</span></p><h2><span>Trade Ledger</span></h2><pre dir="ltr"><code dir="ltr"><span>data/backtests/phase5/phase5_trade_ledger.parquet</span></code></pre><p class="isSelectedEnd"><span>Stores execution-aligned simulated trades.</span></p><h2><span>Backtest Performance</span></h2><pre dir="ltr"><code dir="ltr"><span>data/backtests/phase5/phase5_backtest_performance_report.csv</span></code></pre><p class="isSelectedEnd"><span>Contains net return, Sharpe ratio, drawdown, turnover, and cost scenarios.</span></p><h2><span>Manuscript</span></h2><pre dir="ltr"><code dir="ltr"><span>reports/phase6/manuscript/full_manuscript_draft.md</span></code></pre><p class="isSelectedEnd"><span>Generated evidence-controlled manuscript draft.</span></p><h2><span>Submission Package</span></h2><pre dir="ltr"><code dir="ltr"><span>reports/phase7/submission/phase7_generic_submission_package.zip</span></code></pre><p class="isSelectedEnd"><span>Generic submission package.</span></p><p class="isSelectedEnd"><span>Creation of this package does not imply that an external journal submission occurred.</span></p><h2><span>Execution Report</span></h2><pre dir="ltr"><code dir="ltr"><span>reports/execution_report.json</span></code></pre><p class="isSelectedEnd"><span>Contains high-level information about the most recent pipeline run.</span></p><h2><span>Artifact Metadata</span></h2><p class="isSelectedEnd"><span>Many phases additionally produce:</span></p><pre dir="ltr"><code dir="ltr"><span>artifact manifests
decision JSON files
registries
SHA-256 sidecars
audit reports</span></code></pre><p class="isSelectedEnd"><span>These files form part of the project's audit trail rather than being disposable intermediate outputs.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: Limitations.md</span></h1><h1><span>Limitations</span></h1><p class="isSelectedEnd"><span>The project deliberately records limitations instead of hiding them behind model metrics.</span></p><h2><span>Sample Data</span></h2><p class="isSelectedEnd"><span>The default execution uses deterministic sample data.</span></p><p class="isSelectedEnd"><span>It is suitable for:</span></p><pre dir="ltr"><code dir="ltr"><span>software testing
pipeline verification
artifact verification
reproducibility testing</span></code></pre><p class="isSelectedEnd"><span>It is not suitable for making claims about real gold-market predictability.</span></p><h2><span>Paper-Grade Data</span></h2><p class="isSelectedEnd"><span>The current default source does not provide fully verified:</span></p><ul data-spread="false"><li><span>exchange timestamps;</span></li><li><span>settlement data;</span></li><li><span>open interest;</span></li><li><span>contract rolls;</span></li><li><span>vendor provenance.</span></li></ul><p class="isSelectedEnd"><span>Therefore paper-grade readiness remains unavailable under the default run.</span></p><h2><span>Gold-Only Feature Set</span></h2><p class="isSelectedEnd"><span>Current models do not use:</span></p><pre dir="ltr"><code dir="ltr"><span>macroeconomic variables
interest rates
USD indices
real yields
COT positioning
cross-market relationships
safe-haven proxies
news sentiment</span></code></pre><p class="isSelectedEnd"><span>Some of these variables may contain relevant information about gold.</span></p><h2><span>GARCH</span></h2><p class="isSelectedEnd"><span>GARCH-derived features are currently deferred.</span></p><p class="isSelectedEnd"><span>Volatility modeling is therefore intentionally incomplete relative to what could be explored in an expanded study.</span></p><h2><span>Market Non-Stationarity</span></h2><p class="isSelectedEnd"><span>Relationships discovered in historical samples may disappear when market regimes change.</span></p><p class="isSelectedEnd"><span>This limitation applies even to statistically significant results.</span></p><h2><span>Hurst Estimation</span></h2><p class="isSelectedEnd"><span>Rolling Hurst estimates may be unstable in finite samples and sensitive to estimation methodology.</span></p><p class="isSelectedEnd"><span>Hurst should not be interpreted as a guaranteed trend/mean-reversion detector.</span></p><h2><span>Return Forecasting</span></h2><p class="isSelectedEnd"><span>Current locked-test return-regression models do not improve on the historical-mean baseline.</span></p><h2><span>Volatility Forecasting</span></h2><p class="isSelectedEnd"><span>Current selected models do not outperform the historical-variance baseline under the registered primary QLIKE comparison.</span></p><h2><span>Trading Performance</span></h2><p class="isSelectedEnd"><span>The primary cost-aware backtest is negative under every tested cost scenario.</span></p><p class="isSelectedEnd"><span>The project therefore provides no current evidence of a profitable trading strategy.</span></p><h2><span>External Validation</span></h2><p class="isSelectedEnd"><span>The default results have not been validated using multiple independent institutional-quality market datasets.</span></p><h2><span>Live Execution</span></h2><p class="isSelectedEnd"><span>No live trading infrastructure is included in the validated research scope.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: Safety-and-Scope.md</span></h1><h1><span>Safety and Scope</span></h1><h2><span>Operating Modes</span></h2><p class="isSelectedEnd"><span>Permitted modes are intentionally non-live:</span></p><pre dir="ltr"><code dir="ltr"><span>offline
simulation
sandbox
paper</span></code></pre><p class="isSelectedEnd"><span>The default configuration uses:</span></p><pre dir="ltr"><code dir="ltr"><span>offline</span></code></pre><h2><span>No Live Trading</span></h2><p class="isSelectedEnd"><span>The repository does not:</span></p><pre dir="ltr"><code dir="ltr"><span>connect to a live broker
send live market orders
manage production trading credentials
autonomously risk capital</span></code></pre><h2><span>No Investment Advice</span></h2><p class="isSelectedEnd"><span>Outputs are research artifacts.</span></p><p class="isSelectedEnd"><span>Predictions, classifications, backtests, and generated reports must not be interpreted as personalized investment advice.</span></p><h2><span>No Hidden External Data</span></h2><p class="isSelectedEnd"><span>The default run does not silently download or substitute undocumented data sources.</span></p><p class="isSelectedEnd"><span>Real data must be explicitly supplied and audited.</span></p><h2><span>No Automatic Research Claim Upgrade</span></h2><p class="isSelectedEnd"><span>A successful software execution cannot automatically change:</span></p><pre dir="ltr"><code dir="ltr"><span>MVP evidence</span></code></pre><p class="isSelectedEnd"><span>into:</span></p><pre dir="ltr"><code dir="ltr"><span>paper-grade evidence</span></code></pre><p class="isSelectedEnd"><span>Scientific readiness requires the appropriate underlying data and audits.</span></p><h2><span>No Fake Submission</span></h2><p class="isSelectedEnd"><span>Phases 6–11 can prepare or govern research artifacts.</span></p><p class="isSelectedEnd"><span>They do not fabricate:</span></p><ul data-spread="false"><li><span>journal receipts;</span></li><li><span>reviewer messages;</span></li><li><span>editorial decisions;</span></li><li><span>publication events.</span></li></ul><h2><span>API Boundary</span></h2><p class="isSelectedEnd"><span>The ASGI API intentionally excludes endpoints capable of:</span></p><ul data-spread="false"><li><span>submitting orders;</span></li><li><span>providing broker credentials;</span></li><li><span>changing selected models;</span></li><li><span>automatically retraining models;</span></li><li><span>externally submitting manuscripts.</span></li></ul><h2><span>Research Integrity</span></h2><p class="isSelectedEnd"><span>If required evidence is unavailable, the correct state is:</span></p><pre dir="ltr"><code dir="ltr"><span>DEFERRED
MISSING_REQUIRED
NOT_READY</span></code></pre><p class="isSelectedEnd"><span>rather than pretending that the missing step succeeded.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: Roadmap.md</span></h1><h1><span>Roadmap</span></h1><p class="isSelectedEnd"><span>This roadmap describes possible research extensions rather than guaranteed deliverables.</span></p><h2><span>Stage 1 — Paper-Grade Market Data</span></h2><p class="isSelectedEnd"><span>Replace the deterministic sample fixture with audited historical gold data.</span></p><p class="isSelectedEnd"><span>Required improvements include:</span></p><pre dir="ltr"><code dir="ltr"><span>verified vendor provenance
exchange-aware timestamps
settlement information
continuous-contract documentation
roll methodology
missing-data audit</span></code></pre><h2><span>Stage 2 — Extended Volatility Modeling</span></h2><p class="isSelectedEnd"><span>Implement and validate deferred GARCH-family features.</span></p><p class="isSelectedEnd"><span>Possible areas:</span></p><pre dir="ltr"><code dir="ltr"><span>GARCH
EGARCH
GJR-GARCH
volatility regime comparison</span></code></pre><p class="isSelectedEnd"><span>Any new feature set should be evaluated under a new research experiment rather than retroactively modifying the current locked result.</span></p><h2><span>Stage 3 — Cross-Market Research</span></h2><p class="isSelectedEnd"><span>After availability timing is audited, evaluate information such as:</span></p><pre dir="ltr"><code dir="ltr"><span>USD
interest rates
real yields
equity volatility
other precious metals</span></code></pre><h2><span>Stage 4 — Macroeconomic Features</span></h2><p class="isSelectedEnd"><span>Potential expansion:</span></p><pre dir="ltr"><code dir="ltr"><span>inflation
policy rates
labor-market indicators
economic surprises
monetary-policy events</span></code></pre><p class="isSelectedEnd"><span>Release timing must be modeled carefully to avoid look-ahead bias.</span></p><h2><span>Stage 5 — Alternative Regime Detection</span></h2><p class="isSelectedEnd"><span>Compare Hurst-based regimes with alternatives such as:</span></p><pre dir="ltr"><code dir="ltr"><span>volatility regimes
change-point detection
hidden-state models
trend-strength regimes</span></code></pre><h2><span>Stage 6 — Model Expansion</span></h2><p class="isSelectedEnd"><span>Potential candidates may include:</span></p><pre dir="ltr"><code dir="ltr"><span>gradient boosting
specialized time-series models
probabilistic forecasting
carefully validated neural architectures
ensembles</span></code></pre><p class="isSelectedEnd"><span>Model complexity should only be introduced when validation evidence justifies it.</span></p><h2><span>Stage 7 — External Validation</span></h2><p class="isSelectedEnd"><span>Replicate the experiment across:</span></p><pre dir="ltr"><code dir="ltr"><span>different historical periods
different data vendors
different contract constructions
out-of-sample future data</span></code></pre><h2><span>Stage 8 — Economic Strategy Research</span></h2><p class="isSelectedEnd"><span>Only after forecasting evidence becomes sufficiently stable should strategy-level research consider:</span></p><pre dir="ltr"><code dir="ltr"><span>position sizing
confidence thresholds
risk controls
trade filtering
portfolio constraints</span></code></pre><p class="isSelectedEnd"><span>These parameters must be developed without optimizing against the current locked test.</span></p><h2><span>Stage 9 — Paper Trading</span></h2><p class="isSelectedEnd"><span>A future system may expose predictions to a separate paper-trading integration.</span></p><p class="isSelectedEnd"><span>This should remain architecturally separated from the scientific training/evaluation pipeline.</span></p><h2><span>Stage 10 — Publication</span></h2><p class="isSelectedEnd"><span>When paper-grade evidence exists:</span></p><pre dir="ltr"><code dir="ltr"><span>select target journal
update manuscript
complete compliance checks
submit with explicit human authorization
archive external receipts</span></code></pre><div contenteditable="false"><hr></div><h1><span>FILE: FAQ.md</span></h1><h1><span>Frequently Asked Questions</span></h1><h2><span>Is this a trading bot?</span></h2><p class="isSelectedEnd"><span>No.</span></p><p class="isSelectedEnd"><span>The current repository is a forecasting research framework.</span></p><p class="isSelectedEnd"><span>It does not place live orders.</span></p><h2><span>Does the model predict gold prices directly?</span></h2><p class="isSelectedEnd"><span>The framework studies multiple targets rather than only future price level.</span></p><p class="isSelectedEnd"><span>These include:</span></p><pre dir="ltr"><code dir="ltr"><span>direction
return
trade action
realized volatility</span></code></pre><h2><span>Why are there four forecast horizons?</span></h2><p class="isSelectedEnd"><span>Different market effects may exist at different temporal scales.</span></p><p class="isSelectedEnd"><span>The project therefore evaluates:</span></p><pre dir="ltr"><code dir="ltr"><span>1
5
10
20</span></code></pre><p class="isSelectedEnd"><span>trading-day horizons separately.</span></p><h2><span>What does HGE mean?</span></h2><p class="isSelectedEnd"><span>HGE refers to the project's Hurst-gated forecasting concept.</span></p><p class="isSelectedEnd"><span>Hurst-based information is used as part of the regime representation and in dedicated rule-based candidates.</span></p><h2><span>Does Hurst guarantee whether price will trend?</span></h2><p class="isSelectedEnd"><span>No.</span></p><p class="isSelectedEnd"><span>The Hurst exponent is a statistical estimator, not a deterministic market predictor.</span></p><h2><span>Why not use a random train/test split?</span></h2><p class="isSelectedEnd"><span>Because future and past financial observations are temporally related.</span></p><p class="isSelectedEnd"><span>Random splitting can create unrealistic information sharing.</span></p><p class="isSelectedEnd"><span>The project instead uses chronological walk-forward validation.</span></p><h2><span>What is a locked test set?</span></h2><p class="isSelectedEnd"><span>It is a final period whose true outcomes are not used during feature selection, model selection, or hyperparameter development.</span></p><p class="isSelectedEnd"><span>It provides a more credible final estimate of generalization.</span></p><h2><span>Are the current results profitable?</span></h2><p class="isSelectedEnd"><span>No.</span></p><p class="isSelectedEnd"><span>The current default cost-aware backtest is negative.</span></p><h2><span>But some classification results beat the baseline. Isn't that enough?</span></h2><p class="isSelectedEnd"><span>No.</span></p><p class="isSelectedEnd"><span>Classification skill and economic profitability are different questions.</span></p><p class="isSelectedEnd"><span>A model can classify certain regimes better than a baseline while still losing money after execution.</span></p><h2><span>Why are the results still useful?</span></h2><p class="isSelectedEnd"><span>Because the project demonstrates:</span></p><pre dir="ltr"><code dir="ltr"><span>research architecture
causal feature construction
leakage control
time-series validation
locked evaluation
statistical testing
economic testing
artifact governance</span></code></pre><p class="isSelectedEnd"><span>Negative results are scientifically informative when the methodology is valid.</span></p><h2><span>Can I supply real gold data?</span></h2><p class="isSelectedEnd"><span>Yes.</span></p><p class="isSelectedEnd"><span>A properly structured CSV can be passed using </span><code dir="ltr"><span>--source-csv</span></code><span>.</span></p><p class="isSelectedEnd"><span>However, simply providing real prices does not automatically make the dataset paper-grade.</span></p><p class="isSelectedEnd"><span>Data provenance and timestamp assumptions should also be audited.</span></p><h2><span>Does the project use macroeconomic data?</span></h2><p class="isSelectedEnd"><span>Not in the current MVP.</span></p><h2><span>Does it use GARCH?</span></h2><p class="isSelectedEnd"><span>Not currently.</span></p><p class="isSelectedEnd"><span>GARCH features are explicitly deferred.</span></p><h2><span>Can it connect to a broker?</span></h2><p class="isSelectedEnd"><span>Live broker connectivity is outside the current validated scope.</span></p><h2><span>Is this financial advice?</span></h2><p class="isSelectedEnd"><span>No.</span></p><p class="isSelectedEnd"><span>The repository is intended for software engineering and research purposes.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: References.md</span></h1><h1><span>References</span></h1><p class="isSelectedEnd"><span>This page collects background references relevant to the statistical and methodological ideas used by the project.</span></p><h2><span>Hurst Exponent and Long-Range Dependence</span></h2><p class="isSelectedEnd"><span>Hurst, H. E. (1951).</span><br><strong><span>Long-Term Storage Capacity of Reservoirs.</span></strong><br><span>Transactions of the American Society of Civil Engineers, 116, 770–799.</span></p><p class="isSelectedEnd"><span>This classical work introduced the rescaled-range analysis that later became strongly associated with the Hurst exponent.</span></p><p class="isSelectedEnd"><span>Mandelbrot, B. B., &amp; Wallis, J. R. (1969).</span><br><strong><span>Robustness of the Rescaled Range R/S in the Measurement of Noncyclic Long Run Statistical Dependence.</span></strong><br><span>Water Resources Research.</span></p><p class="isSelectedEnd"><span>This work further developed the interpretation and use of rescaled-range statistics for persistent time-series behavior.</span></p><h2><span>Financial Machine Learning</span></h2><p class="isSelectedEnd"><span>López de Prado, M. (2018).</span><br><strong><span>Advances in Financial Machine Learning.</span></strong><br><span>Wiley.</span></p><p class="isSelectedEnd"><span>Relevant concepts include:</span></p><ul data-spread="false"><li><span>leakage-aware financial ML;</span></li><li><span>purged validation;</span></li><li><span>embargo concepts;</span></li><li><span>backtest overfitting;</span></li><li><span>financial labeling.</span></li></ul><h2><span>Statistical Evaluation</span></h2><p class="isSelectedEnd"><span>Benjamini, Y., &amp; Hochberg, Y. (1995).</span><br><strong><span>Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing.</span></strong><br><span>Journal of the Royal Statistical Society: Series B.</span></p><p class="isSelectedEnd"><span>The project uses False Discovery Rate correction to control multiple statistical comparisons.</span></p><h2><span>Reproducibility</span></h2><p class="isSelectedEnd"><span>The repository additionally relies on reproducible software practices including:</span></p><pre dir="ltr"><code dir="ltr"><span>version-controlled configuration
locked dependencies
deterministic seeds
artifact manifests
hash-based decision tracking
explicit provenance</span></code></pre><h2><span>Project-Specific Source of Truth</span></h2><p class="isSelectedEnd"><span>For exact implementation details, the primary references are the version-controlled repository artifacts:</span></p><pre dir="ltr"><code dir="ltr"><span>configs/pipeline.yaml
docs/
src/hge_gold/
artifacts/metadata/
reports/</span></code></pre><p class="isSelectedEnd"><span>When documentation and executable behavior differ, the specific repository version used for an experiment should be archived and reported.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: Citation.md</span></h1><h1><span>Citation</span></h1><h2><span>Repository Citation</span></h2><p class="isSelectedEnd"><span>Until an associated peer-reviewed paper or DOI is available, the recommended approach is to cite the repository and the exact version or commit used in the experiment.</span></p><p class="isSelectedEnd"><span>Suggested format:</span></p><pre dir="ltr"><code dir="ltr"><span>HGE — Hurst-Gated Gold Forecasting Framework.
GitHub repository:
https://github.com/leonardo0231/hurst-gated-gold-forecasting</span></code></pre><p class="isSelectedEnd"><span>For reproducible academic work, also report:</span></p><pre dir="ltr"><code dir="ltr"><span>repository commit SHA
experiment configuration
data-source version
execution date
target-policy ID
feature-set ID</span></code></pre><p class="isSelectedEnd"><span>Current policy identifiers include:</span></p><pre dir="ltr"><code dir="ltr"><span>Target policy:
final_mvp_v1

Feature set:
gold_only_mvp_feature_set_v1</span></code></pre><h2><span>BibTeX Template</span></h2><p class="isSelectedEnd"><span>Replace the author information as appropriate before using this entry in a publication.</span></p><pre dir="ltr"><code dir="ltr"><span>@software{hge_gold_forecasting,
  title        = {HGE: Hurst-Gated Gold Forecasting Framework},
  author       = {Repository Authors},
  year         = {2026},
  url          = {https://github.com/leonardo0231/hurst-gated-gold-forecasting},
  note         = {Audit-first multi-horizon gold forecasting research framework}
}</span></code></pre><h2><span>Future Paper Citation</span></h2><p class="isSelectedEnd"><span>If a paper associated with this project is published, this page should be updated so that the paper becomes the primary scientific citation while the repository remains the software citation.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: _Sidebar.md</span></h1><h1><span>HGE Wiki</span></h1><h3><span>Start Here</span></h3><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki"><span>Home</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Project-Overview"><span>Project Overview</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Research-Methodology"><span>Research Methodology</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Research-Pipeline"><span>Research Pipeline</span></a></p><div contenteditable="false"><hr></div><h3><span>Research</span></h3><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Data-Pipeline"><span>Data Pipeline</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Target-Engineering"><span>Target Engineering</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Feature-Engineering"><span>Feature Engineering</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Hurst-Exponent"><span>Hurst Exponent</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Modeling"><span>Modeling</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Validation-Strategy"><span>Validation Strategy</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Evaluation"><span>Evaluation</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Backtesting"><span>Backtesting</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Results"><span>Results</span></a></p><div contenteditable="false"><hr></div><h3><span>Development</span></h3><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Architecture"><span>Architecture</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Installation-and-Usage"><span>Installation and Usage</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/API"><span>API</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Testing-and-Reproducibility"><span>Testing and Reproducibility</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Artifacts-and-Outputs"><span>Artifacts and Outputs</span></a></p><div contenteditable="false"><hr></div><h3><span>Project</span></h3><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Limitations"><span>Limitations</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Safety-and-Scope"><span>Safety and Scope</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Roadmap"><span>Roadmap</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/FAQ"><span>FAQ</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/References"><span>References</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Citation"><span>Citation</span></a></p><div contenteditable="false"><hr></div><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting"><span>GitHub Repository</span></a></p><div contenteditable="false"><hr></div><h1><span>FILE: _Footer.md</span></h1><p class="isSelectedEnd"><strong><span>HGE — Hurst-Gated Gold Forecasting Framework</span></strong></p><p class="isSelectedEnd"><span>Research software for reproducible financial time-series experimentation.</span></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting"><span>Repository</span></a><span> · </span><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki"><span>Home</span></a><span> · </span><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Results"><span>Results</span></a><span> · </span><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Citation"><span>Citation</span></a></p><p><em><span>Research use only. No live trading or investment advice.</span></em></p><!--EndFragment-->
</body>
</html>FILE: Home.md
HGE — Hurst-Gated Gold Forecasting Framework

Welcome to the documentation for HGE — Hurst-Gated Gold Forecasting Framework, an audit-first machine-learning research framework for studying multi-horizon forecasting of gold-market behavior.

The project investigates whether causal information extracted from historical gold OHLCV data—including technical, volatility, and Hurst-exponent features—can provide statistically meaningful information about future market direction, returns, trading actions, and volatility.

The framework is intentionally designed around research reproducibility, temporal causality, leakage prevention, locked evaluation, and explicit separation between statistical performance and economic usefulness.

Important: The default repository execution uses deterministic sample data for software verification. It is not paper-grade market evidence and must not be interpreted as an investment or trading system.

Main Research Tasks

The framework evaluates four prediction tasks:

Task	Description
Direction Classification	Predict upward, neutral, or downward future price direction
Return Regression	Predict future log return
Trade Action Classification	Predict long, flat, or short economic action
Volatility Regression	Predict future realized variance/volatility

All tasks are evaluated over four forecast horizons:

1 trading day
5 trading days
10 trading days
20 trading days
Core Design Principles

The project follows several strict principles:

Causal features
Every feature available at time t must be computable using only information available at or before t.

Chronological validation
Random train/test splitting is prohibited. Development uses purged walk-forward validation.

Locked test set
The final chronological test block is isolated from model selection and inspected only during final evaluation.

Auditability
Decisions, artifacts, configurations, model selections, and scientific claims are explicitly recorded.

Economic realism
Predictive performance is evaluated separately from trading performance, including transaction costs and slippage.

Safety-first execution
The default project never connects to a broker, sends live orders, stores trading credentials, or performs external journal submissions.

High-Level Pipeline
Research Protocol
      ↓
Audited Market Data
      ↓
Target Construction
      ↓
Causal Feature Engineering
      ↓
Purged Walk-Forward Modeling
      ↓
Frozen Model Selection
      ↓
Locked Test Evaluation
      ↓
Cost-Aware Backtesting
      ↓
Evidence-Controlled Manuscript
      ↓
Submission & Research Governance
Documentation

Start with:

[Project Overview](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Project-Overview)
[Research Methodology](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Research-Methodology)
[Research Pipeline](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Research-Pipeline)
[Results](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Results)

Technical documentation:

[Data Pipeline](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Data-Pipeline)
[Target Engineering](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Target-Engineering)
[Feature Engineering](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Feature-Engineering)
[Hurst Exponent](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Hurst-Exponent)
[Modeling](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Modeling)
[Validation Strategy](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Validation-Strategy)
[Evaluation](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Evaluation)
[Backtesting](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Backtesting)
[Architecture](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Architecture)

Developer documentation:

[Installation and Usage](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Installation-and-Usage)
[API](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/API)
[Testing and Reproducibility](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Testing-and-Reproducibility)
[Artifacts and Outputs](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Artifacts-and-Outputs)

Project governance:

[Limitations](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Limitations)
[Safety and Scope](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Safety-and-Scope)
[Roadmap](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Roadmap)
[FAQ](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/FAQ)
[References](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/References)
[Citation](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Citation)
FILE: Project-Overview.md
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

FILE: Research-Methodology.md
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
FILE: Research-Pipeline.md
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

FILE: Data-Pipeline.md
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
FILE: Target-Engineering.md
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

FILE: Feature-Engineering.md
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

FILE: Hurst-Exponent.md
Hurst Exponent
What Is the Hurst Exponent?

The Hurst exponent is a statistical measure commonly used to study long-range dependence and persistence in time series.

It is generally represented by:

H

with values commonly interpreted within the interval from approximately 0 to 1.

Basic Interpretation

A simplified interpretation is:

Hurst Value	Interpretation
H < 0.5	Anti-persistent / mean-reverting tendency
H ≈ 0.5	Behavior closer to an uncorrelated random process
H > 0.5	Persistent / trending tendency

This interpretation must be used carefully.

The Hurst exponent does not prove that a market will trend or reverse in the future.

It is a statistical description of observed behavior and can be unstable in finite financial samples.

Why Use Hurst in This Project?

Many forecasting systems implicitly assume that the same predictive relationship applies under every market regime.

HGE investigates a different idea:

Model behavior may depend on the current statistical regime.

A persistent environment may respond differently to momentum information than an anti-persistent environment.

Hurst-related features therefore provide additional context describing the recent structure of the series.

Current Hurst Features

The implementation contains:

hurst_rs_63
hurst_rs_126
hurst_zscore_252
hurst_delta_20
hurst_regime_label
Rolling Hurst Estimates

Two principal windows are used:

63 trading observations
126 trading observations

Using rolling windows allows the estimate to evolve through time.

Hurst Z-Score

hurst_zscore_252 provides context relative to the longer-term distribution of recent Hurst estimates.

Rather than considering only the absolute value of H, the system can therefore identify whether the current estimate is unusually high or low relative to recent history.

Hurst Change

hurst_delta_20 measures changes in Hurst behavior over time.

A changing Hurst estimate may indicate a transition between regimes.

Hurst Regime

hurst_regime_label converts continuous persistence information into a categorical regime representation.

The exact implementation remains part of the registered feature-generation logic and should not be modified after model-selection results are known.

Hurst-Gated Candidates

The project includes rule-based Hurst-gated candidate models.

The purpose is not to assume that Hurst gating must outperform conventional models.

Instead, it creates a testable candidate architecture whose performance can be compared with simpler baselines and machine-learning models.

Important Limitation

Hurst estimates can be sensitive to:

sample size;
estimator choice;
structural breaks;
non-stationarity;
volatility clustering;
market microstructure.

Therefore, Hurst information is treated as a feature and regime hypothesis—not as a deterministic trading rule.

FILE: Modeling.md
Modeling
Overview

Phase 4 performs model development while maintaining complete isolation from locked-test truth.

Candidate families include:

baseline
linear_regularized
tree_ensemble
Hurst-gated rule-based candidates
Baseline Models

Baselines provide the minimum reference level that a more complex model must justify.

Examples include:

majority-class prediction;
historical mean return;
historical variance;
flat/majority economic action.

A complex model is not considered useful merely because its raw metric appears reasonable. It must also be compared with an appropriate simple baseline.

Regularized Linear Models

Linear candidates provide an interpretable middle ground between static baselines and nonlinear models.

Regularization helps reduce overfitting when several correlated technical features exist.

Tree Ensembles

Tree-based ensembles model nonlinear interactions among features.

They are particularly useful when relationships depend on combinations such as:

momentum × volatility regime
Hurst regime × recent return
drawdown × volatility

without requiring those interactions to be manually specified.

Hurst-Gated Candidates

HGE rule-based models use Hurst-related regime information to alter prediction behavior.

They provide a direct test of the hypothesis that persistence information can help distinguish market regimes.

Model Selection

Model selection uses development validation only.

The frozen selected-model map explicitly records:

selection_uses_locked_test: false
immutable_after_frozen: true
Currently Selected Models
Direction Classification
Horizon	Selected Family
1	HGE rule-based
5	Tree ensemble
10	Tree ensemble
20	Tree ensemble
Return Regression
Horizon	Selected Family
1	Baseline
5	Baseline
10	Tree ensemble
20	Baseline
Trade Action Classification
Horizon	Selected Family
1	Tree ensemble
5	Tree ensemble
10	Tree ensemble
20	HGE rule-based
Volatility Regression
Horizon	Selected Family
1	HGE rule-based
5	Tree ensemble
10	Tree ensemble
20	HGE rule-based
Final Refit

After model selection is frozen, the selected candidate may be refitted using the allowed development observations.

The locked test remains excluded.

Locked Predictions

Phase 4 finally writes predictions for the locked period.

The true locked targets are deliberately excluded from this artifact.

Evaluation occurs later in Phase 5.

FILE: Validation-Strategy.md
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

FILE: Evaluation.md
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

FILE: Backtesting.md
Backtesting
Purpose

The backtest determines whether trade-action predictions can produce useful economic behavior after execution costs.

Backtesting is intentionally performed after model selection.

It is never used to choose the predictive model.

Primary Backtest

The configured primary trading horizon is:

1 trading day

The selected model is:

trade_action_classification_h1_tree_ensemble

The execution convention is:

daily_rebalanced_next_period
Transaction Costs

Sensitivity analysis is performed under:

1 bps
3 bps
5 bps
10 bps

The configured main round-trip convention consists of:

3 bps transaction cost
2 bps slippage
---------------------
5 bps total
Performance Metrics

Backtest outputs include:

Net Return
Sharpe Ratio
Maximum Drawdown
Turnover
Current Sample-Execution Result
Cost	Net Return	Sharpe	Max Drawdown
1 bps	-30.33%	-3.19	-32.59%
3 bps	-31.80%	-3.38	-33.98%
5 bps	-33.24%	-3.57	-35.34%
10 bps	-36.72%	-4.03	-38.62%

Turnover was:

107

in each evaluated cost scenario.

Interpretation

The current sample execution does not demonstrate a usable trading edge.

In fact, the economic evaluation is clearly negative.

This result is intentionally retained because the project separates scientific forecasting experiments from claims of profitability.

Important Context

The default execution uses deterministic sample data.

Therefore, these values must not be interpreted as estimates of expected live-market performance.

The backtest primarily demonstrates that:

signals can be translated into positions;
execution timing is explicit;
transaction costs are applied;
performance metrics are generated;
economic failure is reported rather than hidden.
Main Output Files
data/backtests/phase5/phase5_trade_signal_dataset.parquet
data/backtests/phase5/phase5_trade_ledger.parquet
data/backtests/phase5/phase5_backtest_performance_report.csv
data/backtests/phase5/phase5_transaction_cost_robustness_report.csv
FILE: Results.md
Results
Important Interpretation Notice

These results come from the repository's default deterministic sample execution.

They validate the experimental and software pipeline but are not paper-grade market evidence.

Direction Classification

Locked-test Macro-F1:

Horizon	Model	Macro-F1	Majority Baseline
1	HGE rule-based	0.294	0.206
5	Tree ensemble	0.421	0.176
10	Tree ensemble	0.414	0.163
20	Tree ensemble	0.396	0.170

All four selected direction models numerically outperform their static majority-class baseline.

The largest absolute improvements appear at the 5- and 10-day horizons.

Statistical Significance

FDR-adjusted q-values:

Horizon	q-value
1	0.0944
5	0.0000
10	0.0000
20	0.0948

Under a conventional 5% threshold, the 5- and 10-day direction improvements remain statistically supported after correction.

The 1- and 20-day results do not.

Return Regression

Locked-test RMSE:

Horizon	RMSE
1	0.01058
5	0.02652
10	0.04086
20	0.06204

None of the selected return models outperform the registered historical-mean return baseline on locked-test RMSE.

This is an important negative result.

It suggests that the current feature/model configuration does not provide convincing continuous-return forecasting value.

Trade Action Classification

Macro-F1:

Horizon	Model	Macro-F1	Baseline
1	Tree ensemble	0.255	0.204
5	Tree ensemble	0.412	0.235
10	Tree ensemble	0.350	0.220
20	HGE rule-based	0.329	0.201

The 1-, 5-, and 10-day comparisons remain statistically supported after FDR correction.

The 20-day result does not meet the conventional 5% corrected threshold.

Volatility Regression

Selected volatility models produce valid forecasts across all horizons.

However, under the registered QLIKE comparison, the selected models do not outperform the historical-variance static baseline.

This means that statistical difference alone should not be interpreted as improvement.

Economic Backtest

The primary 1-day trade-action strategy remains negative under every tested transaction-cost scenario.

At the main 5 bps cost level:

Net return:     -33.24%
Sharpe ratio:   -3.57
Max drawdown:   -35.34%

The current implementation therefore does not demonstrate economic profitability.

Overall Conclusion

The sample execution supports several engineering conclusions:

Supported

causal end-to-end pipeline execution;
leakage controls;
chronological model selection;
locked-test isolation;
direction models outperform static baselines numerically;
strongest direction evidence appears at 5- and 10-day horizons;
trade-action classification contains measurable predictive information in several horizons.

Not Supported

reliable continuous return prediction;
superior volatility prediction against the historical-variance baseline;
profitable trading performance;
live-market performance claims;
paper-grade scientific claims from the default sample dataset.

The central conclusion is therefore:

The current framework demonstrates a rigorous and reproducible forecasting research architecture, but the default execution does not demonstrate a financially exploitable trading edge.

FILE: Architecture.md
Architecture
System Philosophy

The project uses a forward-only research dependency structure.

audited data
     ↓
targets
     ↓
causal features
     ↓
purged modeling
     ↓
locked evaluation
     ↓
manuscript
     ↓
submission package
     ↓
lifecycle governance

A later phase must not silently redefine scientific choices made by an earlier locked phase.

Core Package

Main source code is located under:

src/hge_gold/

Core scientific modules include:

data

Responsible for:

source loading;
schema validation;
timestamps;
calendars;
provenance;
Phase 1 artifacts.
targets

Responsible for:

forward returns;
direction labels;
action labels;
realized variance;
target leakage audits.
features

Responsible for:

technical features;
volatility features;
Hurst features;
feature registries;
causal feature auditing.
modeling

Responsible for:

temporal splits;
purged walk-forward folds;
candidate training;
validation metrics;
model selection;
final refit;
locked predictions.
evaluation

Responsible for:

locked-test truth join;
final metrics;
static baseline comparison;
bootstrap inference;
FDR correction;
economic backtesting.
pipeline

Coordinates execution across project phases.

artifacts

Provides artifact creation and status handling.

config

Loads and validates experiment configuration.

governance

Controls manuscript/submission lifecycle states and prevents unauthorized external behavior.

api

Provides the small ASGI service.

Artifact-First Design

The project uses the filesystem as its authoritative research store.

No database is required by the locked research specification.

Outputs are written as:

JSON
CSV
Parquet
Joblib
Markdown
SHA-256 metadata
Decision Hashing

Important decisions are serialized deterministically and associated with hashes.

This makes it easier to detect accidental changes to frozen research decisions.

Artifact Status Vocabulary

Generated artifacts may use statuses such as:

CREATED
NOT_REQUIRED
DEFERRED
MISSING_REQUIRED
INVALID

This is preferable to fabricating missing results.

For example, an external journal receipt that does not exist should be represented as absent/blocked rather than generating a fake successful submission.

FILE: Installation-and-Usage.md
Installation and Usage
Requirements

Recommended environment:

Python: 3.11–3.13
uv:     0.8+
RAM:    approximately 1 GB free for the default run
Clone Repository
git clone https://github.com/leonardo0231/hurst-gated-gold-forecasting.git
cd hurst-gated-gold-forecasting
Install Dependencies
uv sync --extra dev

The committed:

uv.lock

is authoritative for reproducible dependency resolution.

Run the Complete Pipeline
uv run hge-gold run --config configs/pipeline.yaml

The default command uses local deterministic sample data.

No external market feed is automatically downloaded.

Run with Custom Data
uv run hge-gold run \
  --config configs/pipeline.yaml \
  --source-csv /absolute/path/gold.csv

Required columns:

date
open
high
low
close
volume
Start API
uv run uvicorn hge_gold.api:app \
  --host 127.0.0.1 \
  --port 8000

Test:

curl http://127.0.0.1:8000/health

and:

curl http://127.0.0.1:8000/status
Docker

Build:

docker compose build

Start:

docker compose up -d

Test:

curl http://localhost:8000/health
Configuration

Main configuration:

configs/pipeline.yaml

The configuration controls:

execution mode;
data policy;
target horizons;
transaction costs;
feature windows;
Hurst windows;
validation;
model families;
bootstrap settings;
governance permissions.

Research parameters should not be changed after examining locked-test results and then presented as if they had been pre-specified.

FILE: API.md
API

The project includes a deliberately small ASGI API.

It is designed for status inspection and data-contract validation—not trading.

Start Server
uv run uvicorn hge_gold.api:app \
  --host 127.0.0.1 \
  --port 8000
GET /health

Returns service health information and current non-live operating mode.

Example:

curl http://127.0.0.1:8000/health
GET /status

Returns information from the latest pipeline execution.

Example:

curl http://127.0.0.1:8000/status

If no execution report exists, the API reports that the pipeline has not yet executed.

POST /validate-data

Validates an in-memory OHLCV payload against the Phase 1 source contract.

Example:

curl -X POST http://127.0.0.1:8000/validate-data \
  -H "Content-Type: application/json" \
  -d '{
    "rows": [
      {
        "date": "2026-01-02",
        "open": 2000,
        "high": 2020,
        "low": 1990,
        "close": 2010,
        "volume": 1000
      }
    ]
  }'

The endpoint:

validates the payload;
does not persist it;
does not start training;
does not execute trades.
Intentionally Missing Endpoints

The API intentionally provides no endpoints for:

live order execution
broker authentication
credential storage
journal submission
model selection
automatic retraining

These omissions are part of the project safety boundary.

FILE: Testing-and-Reproducibility.md
Testing and Reproducibility
Testing Philosophy

A research pipeline must validate both software behavior and research invariants.

A green application that silently leaks target information is not scientifically valid.

The automated test suite therefore covers both conventional software behavior and financial-ML research constraints.

Pytest

Run:

uv run pytest

Full coverage execution:

uv run pytest \
  --junitxml=artifacts/test-results/pytest-junit.xml \
  --cov=hge_gold \
  --cov-report=term-missing \
  --cov-report=html:artifacts/test-results/htmlcov
Ruff
uv run ruff check .
Mypy
uv run mypy src/hge_gold
Bandit
uv run bandit \
  -q \
  -r src/hge_gold \
  -f json \
  -o artifacts/test-results/bandit.json
Dependency Audit
uv run pip-audit \
  --format json \
  --output artifacts/test-results/pip-audit.json
Research Tests

The suite checks important invariants including:

data schema validation
OHLC edge cases
target formulas
threshold conversion
target leakage
feature leakage
Hurst bounds
feature/target separation
chronological splitting
locked-test isolation
prediction probability validity
selected-model coverage
Phase 5 truth join
transaction cost accounting
artifact statuses
decision hashes
API behavior
end-to-end execution
Failure Policy

A failing test must not simply be removed or skipped to make the build appear successful.

Likewise, unavailable integrations should be reported as blocked or simulated.

The default offline project intentionally does not claim successful testing against:

real brokers
paid data vendors
journal portals
live order execution
external credentials
Reproducibility

Reproducibility is supported through:

deterministic random seed;
configuration-controlled execution;
uv.lock;
frozen model-selection artifacts;
artifact hashes;
explicit data provenance;
stored evaluation reports.

The default project seed is:

42
FILE: Artifacts-and-Outputs.md
Artifacts and Outputs

The project generates explicit artifacts at every major stage.

Processed Targets
data/processed/targets/gold_multitask_targets.parquet

Contains constructed forecasting targets.

Feature Matrix
data/processed/features/gold_feature_matrix.parquet

Contains causal model features without target columns.

Modeling Base
data/processed/modeling_base/phase3_modeling_base_gold_only.parquet

Provides the registered modeling dataset under the current target policy.

Locked Predictions
data/predictions/phase4/phase4_locked_test_predictions.parquet

Contains predictions produced before final locked truth is attached.

Selected Model Map
artifacts/metadata/phase4_selected_model_map.json

Records the frozen selected model for every task and horizon.

Final Metrics
artifacts/metadata/phase5_locked_test_metrics_report.csv

Contains final task-level locked-test metrics.

Baseline Comparison
artifacts/metadata/phase5_baseline_comparison_report.csv

Compares selected models against registered baselines.

Statistical Significance
artifacts/metadata/phase5_statistical_significance_report.csv

Contains bootstrap tests and FDR-adjusted q-values.

Trade Ledger
data/backtests/phase5/phase5_trade_ledger.parquet

Stores execution-aligned simulated trades.

Backtest Performance
data/backtests/phase5/phase5_backtest_performance_report.csv

Contains net return, Sharpe ratio, drawdown, turnover, and cost scenarios.

Manuscript
reports/phase6/manuscript/full_manuscript_draft.md

Generated evidence-controlled manuscript draft.

Submission Package
reports/phase7/submission/phase7_generic_submission_package.zip

Generic submission package.

Creation of this package does not imply that an external journal submission occurred.

Execution Report
reports/execution_report.json

Contains high-level information about the most recent pipeline run.

Artifact Metadata

Many phases additionally produce:

artifact manifests
decision JSON files
registries
SHA-256 sidecars
audit reports

These files form part of the project's audit trail rather than being disposable intermediate outputs.

FILE: Limitations.md
Limitations

The project deliberately records limitations instead of hiding them behind model metrics.

Sample Data

The default execution uses deterministic sample data.

It is suitable for:

software testing
pipeline verification
artifact verification
reproducibility testing

It is not suitable for making claims about real gold-market predictability.

Paper-Grade Data

The current default source does not provide fully verified:

exchange timestamps;
settlement data;
open interest;
contract rolls;
vendor provenance.

Therefore paper-grade readiness remains unavailable under the default run.

Gold-Only Feature Set

Current models do not use:

macroeconomic variables
interest rates
USD indices
real yields
COT positioning
cross-market relationships
safe-haven proxies
news sentiment

Some of these variables may contain relevant information about gold.

GARCH

GARCH-derived features are currently deferred.

Volatility modeling is therefore intentionally incomplete relative to what could be explored in an expanded study.

Market Non-Stationarity

Relationships discovered in historical samples may disappear when market regimes change.

This limitation applies even to statistically significant results.

Hurst Estimation

Rolling Hurst estimates may be unstable in finite samples and sensitive to estimation methodology.

Hurst should not be interpreted as a guaranteed trend/mean-reversion detector.

Return Forecasting

Current locked-test return-regression models do not improve on the historical-mean baseline.

Volatility Forecasting

Current selected models do not outperform the historical-variance baseline under the registered primary QLIKE comparison.

Trading Performance

The primary cost-aware backtest is negative under every tested cost scenario.

The project therefore provides no current evidence of a profitable trading strategy.

External Validation

The default results have not been validated using multiple independent institutional-quality market datasets.

Live Execution

No live trading infrastructure is included in the validated research scope.

FILE: Safety-and-Scope.md
Safety and Scope
Operating Modes

Permitted modes are intentionally non-live:

offline
simulation
sandbox
paper

The default configuration uses:

offline
No Live Trading

The repository does not:

connect to a live broker
send live market orders
manage production trading credentials
autonomously risk capital
No Investment Advice

Outputs are research artifacts.

Predictions, classifications, backtests, and generated reports must not be interpreted as personalized investment advice.

No Hidden External Data

The default run does not silently download or substitute undocumented data sources.

Real data must be explicitly supplied and audited.

No Automatic Research Claim Upgrade

A successful software execution cannot automatically change:

MVP evidence

into:

paper-grade evidence

Scientific readiness requires the appropriate underlying data and audits.

No Fake Submission

Phases 6–11 can prepare or govern research artifacts.

They do not fabricate:

journal receipts;
reviewer messages;
editorial decisions;
publication events.
API Boundary

The ASGI API intentionally excludes endpoints capable of:

submitting orders;
providing broker credentials;
changing selected models;
automatically retraining models;
externally submitting manuscripts.
Research Integrity

If required evidence is unavailable, the correct state is:

DEFERRED
MISSING_REQUIRED
NOT_READY

rather than pretending that the missing step succeeded.

FILE: Roadmap.md
Roadmap

This roadmap describes possible research extensions rather than guaranteed deliverables.

Stage 1 — Paper-Grade Market Data

Replace the deterministic sample fixture with audited historical gold data.

Required improvements include:

verified vendor provenance
exchange-aware timestamps
settlement information
continuous-contract documentation
roll methodology
missing-data audit
Stage 2 — Extended Volatility Modeling

Implement and validate deferred GARCH-family features.

Possible areas:

GARCH
EGARCH
GJR-GARCH
volatility regime comparison

Any new feature set should be evaluated under a new research experiment rather than retroactively modifying the current locked result.

Stage 3 — Cross-Market Research

After availability timing is audited, evaluate information such as:

USD
interest rates
real yields
equity volatility
other precious metals
Stage 4 — Macroeconomic Features

Potential expansion:

inflation
policy rates
labor-market indicators
economic surprises
monetary-policy events

Release timing must be modeled carefully to avoid look-ahead bias.

Stage 5 — Alternative Regime Detection

Compare Hurst-based regimes with alternatives such as:

volatility regimes
change-point detection
hidden-state models
trend-strength regimes
Stage 6 — Model Expansion

Potential candidates may include:

gradient boosting
specialized time-series models
probabilistic forecasting
carefully validated neural architectures
ensembles

Model complexity should only be introduced when validation evidence justifies it.

Stage 7 — External Validation

Replicate the experiment across:

different historical periods
different data vendors
different contract constructions
out-of-sample future data
Stage 8 — Economic Strategy Research

Only after forecasting evidence becomes sufficiently stable should strategy-level research consider:

position sizing
confidence thresholds
risk controls
trade filtering
portfolio constraints

These parameters must be developed without optimizing against the current locked test.

Stage 9 — Paper Trading

A future system may expose predictions to a separate paper-trading integration.

This should remain architecturally separated from the scientific training/evaluation pipeline.

Stage 10 — Publication

When paper-grade evidence exists:

select target journal
update manuscript
complete compliance checks
submit with explicit human authorization
archive external receipts
FILE: FAQ.md
Frequently Asked Questions
Is this a trading bot?

No.

The current repository is a forecasting research framework.

It does not place live orders.

Does the model predict gold prices directly?

The framework studies multiple targets rather than only future price level.

These include:

direction
return
trade action
realized volatility
Why are there four forecast horizons?

Different market effects may exist at different temporal scales.

The project therefore evaluates:

1
5
10
20

trading-day horizons separately.

What does HGE mean?

HGE refers to the project's Hurst-gated forecasting concept.

Hurst-based information is used as part of the regime representation and in dedicated rule-based candidates.

Does Hurst guarantee whether price will trend?

No.

The Hurst exponent is a statistical estimator, not a deterministic market predictor.

Why not use a random train/test split?

Because future and past financial observations are temporally related.

Random splitting can create unrealistic information sharing.

The project instead uses chronological walk-forward validation.

What is a locked test set?

It is a final period whose true outcomes are not used during feature selection, model selection, or hyperparameter development.

It provides a more credible final estimate of generalization.

Are the current results profitable?

No.

The current default cost-aware backtest is negative.

But some classification results beat the baseline. Isn't that enough?

No.

Classification skill and economic profitability are different questions.

A model can classify certain regimes better than a baseline while still losing money after execution.

Why are the results still useful?

Because the project demonstrates:

research architecture
causal feature construction
leakage control
time-series validation
locked evaluation
statistical testing
economic testing
artifact governance

Negative results are scientifically informative when the methodology is valid.

Can I supply real gold data?

Yes.

A properly structured CSV can be passed using --source-csv.

However, simply providing real prices does not automatically make the dataset paper-grade.

Data provenance and timestamp assumptions should also be audited.

Does the project use macroeconomic data?

Not in the current MVP.

Does it use GARCH?

Not currently.

GARCH features are explicitly deferred.

Can it connect to a broker?

Live broker connectivity is outside the current validated scope.

Is this financial advice?

No.

The repository is intended for software engineering and research purposes.

FILE: References.md
References

This page collects background references relevant to the statistical and methodological ideas used by the project.

Hurst Exponent and Long-Range Dependence

Hurst, H. E. (1951).
Long-Term Storage Capacity of Reservoirs.
Transactions of the American Society of Civil Engineers, 116, 770–799.

This classical work introduced the rescaled-range analysis that later became strongly associated with the Hurst exponent.

Mandelbrot, B. B., & Wallis, J. R. (1969).
Robustness of the Rescaled Range R/S in the Measurement of Noncyclic Long Run Statistical Dependence.
Water Resources Research.

This work further developed the interpretation and use of rescaled-range statistics for persistent time-series behavior.

Financial Machine Learning

López de Prado, M. (2018).
Advances in Financial Machine Learning.
Wiley.

Relevant concepts include:

leakage-aware financial ML;
purged validation;
embargo concepts;
backtest overfitting;
financial labeling.
Statistical Evaluation

Benjamini, Y., & Hochberg, Y. (1995).
Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing.
Journal of the Royal Statistical Society: Series B.

The project uses False Discovery Rate correction to control multiple statistical comparisons.

Reproducibility

The repository additionally relies on reproducible software practices including:

version-controlled configuration
locked dependencies
deterministic seeds
artifact manifests
hash-based decision tracking
explicit provenance
Project-Specific Source of Truth

For exact implementation details, the primary references are the version-controlled repository artifacts:

configs/pipeline.yaml
docs/
src/hge_gold/
artifacts/metadata/
reports/

When documentation and executable behavior differ, the specific repository version used for an experiment should be archived and reported.

FILE: Citation.md
Citation
Repository Citation

Until an associated peer-reviewed paper or DOI is available, the recommended approach is to cite the repository and the exact version or commit used in the experiment.

Suggested format:

HGE — Hurst-Gated Gold Forecasting Framework.
GitHub repository:
https://github.com/leonardo0231/hurst-gated-gold-forecasting

For reproducible academic work, also report:

repository commit SHA
experiment configuration
data-source version
execution date
target-policy ID
feature-set ID

Current policy identifiers include:

Target policy:
final_mvp_v1

Feature set:
gold_only_mvp_feature_set_v1
BibTeX Template

Replace the author information as appropriate before using this entry in a publication.

@software{hge_gold_forecasting,
  title        = {HGE: Hurst-Gated Gold Forecasting Framework},
  author       = {Repository Authors},
  year         = {2026},
  url          = {https://github.com/leonardo0231/hurst-gated-gold-forecasting},
  note         = {Audit-first multi-horizon gold forecasting research framework}
}
Future Paper Citation

If a paper associated with this project is published, this page should be updated so that the paper becomes the primary scientific citation while the repository remains the software citation.

FILE: _Sidebar.md
HGE Wiki
Start Here

[Home](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki)

[Project Overview](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Project-Overview)

[Research Methodology](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Research-Methodology)

[Research Pipeline](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Research-Pipeline)

Research

[Data Pipeline](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Data-Pipeline)

[Target Engineering](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Target-Engineering)

[Feature Engineering](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Feature-Engineering)

[Hurst Exponent](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Hurst-Exponent)

[Modeling](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Modeling)

[Validation Strategy](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Validation-Strategy)

[Evaluation](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Evaluation)

[Backtesting](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Backtesting)

[Results](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Results)

Development

[Architecture](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Architecture)

[Installation and Usage](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Installation-and-Usage)

[API](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/API)

[Testing and Reproducibility](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Testing-and-Reproducibility)

[Artifacts and Outputs](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Artifacts-and-Outputs)

Project

[Limitations](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Limitations)

[Safety and Scope](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Safety-and-Scope)

[Roadmap](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Roadmap)

[FAQ](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/FAQ)

[References](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/References)

[Citation](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Citation)

[GitHub Repository](https://github.com/leonardo0231/hurst-gated-gold-forecasting)

FILE: _Footer.md

HGE — Hurst-Gated Gold Forecasting Framework

Research software for reproducible financial time-series experimentation.

[Repository](https://github.com/leonardo0231/hurst-gated-gold-forecasting) · [Home](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki) · [Results](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Results) · [Citation](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Citation)

Research use only. No live trading or investment advice.<html>
<body>
<!--StartFragment--><h1><span>FILE: Home.md</span></h1><h1><span>HGE — Hurst-Gated Gold Forecasting Framework</span></h1><p class="isSelectedEnd"><span>Welcome to the documentation for </span><strong><span>HGE — Hurst-Gated Gold Forecasting Framework</span></strong><span>, an audit-first machine-learning research framework for studying multi-horizon forecasting of gold-market behavior.</span></p><p class="isSelectedEnd"><span>The project investigates whether causal information extracted from historical gold OHLCV data—including technical, volatility, and Hurst-exponent features—can provide statistically meaningful information about future market direction, returns, trading actions, and volatility.</span></p><p class="isSelectedEnd"><span>The framework is intentionally designed around </span><strong><span>research reproducibility, temporal causality, leakage prevention, locked evaluation, and explicit separation between statistical performance and economic usefulness</span></strong><span>.</span></p><blockquote><p class="isSelectedEnd"><strong><span>Important:</span></strong><span> The default repository execution uses deterministic sample data for software verification. It is not paper-grade market evidence and must not be interpreted as an investment or trading system.</span></p></blockquote><h2><span>Main Research Tasks</span></h2><p class="isSelectedEnd"><span>The framework evaluates four prediction tasks:</span></p>
Task | Description
-- | --
Direction Classification | Predict upward, neutral, or downward future price direction
Return Regression | Predict future log return
Trade Action Classification | Predict long, flat, or short economic action
Volatility Regression | Predict future realized variance/volatility

<p class="isSelectedEnd"><span>The 1-, 5-, and 10-day comparisons remain statistically supported after FDR correction.</span></p><p class="isSelectedEnd"><span>The 20-day result does not meet the conventional 5% corrected threshold.</span></p><h2><span>Volatility Regression</span></h2><p class="isSelectedEnd"><span>Selected volatility models produce valid forecasts across all horizons.</span></p><p class="isSelectedEnd"><span>However, under the registered QLIKE comparison, the selected models do not outperform the historical-variance static baseline.</span></p><p class="isSelectedEnd"><span>This means that statistical difference alone should not be interpreted as improvement.</span></p><h2><span>Economic Backtest</span></h2><p class="isSelectedEnd"><span>The primary 1-day trade-action strategy remains negative under every tested transaction-cost scenario.</span></p><p class="isSelectedEnd"><span>At the main 5 bps cost level:</span></p><pre dir="ltr"><code dir="ltr"><span>Net return:     -33.24%
Sharpe ratio:   -3.57
Max drawdown:   -35.34%</span></code></pre><p class="isSelectedEnd"><span>The current implementation therefore does not demonstrate economic profitability.</span></p><h2><span>Overall Conclusion</span></h2><p class="isSelectedEnd"><span>The sample execution supports several engineering conclusions:</span></p><p class="isSelectedEnd"><strong><span>Supported</span></strong></p><ul data-spread="false"><li><span>causal end-to-end pipeline execution;</span></li><li><span>leakage controls;</span></li><li><span>chronological model selection;</span></li><li><span>locked-test isolation;</span></li><li><span>direction models outperform static baselines numerically;</span></li><li><span>strongest direction evidence appears at 5- and 10-day horizons;</span></li><li><span>trade-action classification contains measurable predictive information in several horizons.</span></li></ul><p class="isSelectedEnd"><strong><span>Not Supported</span></strong></p><ul data-spread="false"><li><span>reliable continuous return prediction;</span></li><li><span>superior volatility prediction against the historical-variance baseline;</span></li><li><span>profitable trading performance;</span></li><li><span>live-market performance claims;</span></li><li><span>paper-grade scientific claims from the default sample dataset.</span></li></ul><p class="isSelectedEnd"><span>The central conclusion is therefore:</span></p><blockquote><p class="isSelectedEnd"><span>The current framework demonstrates a rigorous and reproducible forecasting research architecture, but the default execution does not demonstrate a financially exploitable trading edge.</span></p></blockquote><div contenteditable="false"><hr></div><h1><span>FILE: Architecture.md</span></h1><h1><span>Architecture</span></h1><h2><span>System Philosophy</span></h2><p class="isSelectedEnd"><span>The project uses a forward-only research dependency structure.</span></p><pre dir="ltr"><code dir="ltr"><span>audited data
     ↓
targets
     ↓
causal features
     ↓
purged modeling
     ↓
locked evaluation
     ↓
manuscript
     ↓
submission package
     ↓
lifecycle governance</span></code></pre><p class="isSelectedEnd"><span>A later phase must not silently redefine scientific choices made by an earlier locked phase.</span></p><h2><span>Core Package</span></h2><p class="isSelectedEnd"><span>Main source code is located under:</span></p><pre dir="ltr"><code dir="ltr"><span>src/hge_gold/</span></code></pre><p class="isSelectedEnd"><span>Core scientific modules include:</span></p><h3><code dir="ltr"><span>data</span></code></h3><p class="isSelectedEnd"><span>Responsible for:</span></p><ul data-spread="false"><li><span>source loading;</span></li><li><span>schema validation;</span></li><li><span>timestamps;</span></li><li><span>calendars;</span></li><li><span>provenance;</span></li><li><span>Phase 1 artifacts.</span></li></ul><h3><code dir="ltr"><span>targets</span></code></h3><p class="isSelectedEnd"><span>Responsible for:</span></p><ul data-spread="false"><li><span>forward returns;</span></li><li><span>direction labels;</span></li><li><span>action labels;</span></li><li><span>realized variance;</span></li><li><span>target leakage audits.</span></li></ul><h3><code dir="ltr"><span>features</span></code></h3><p class="isSelectedEnd"><span>Responsible for:</span></p><ul data-spread="false"><li><span>technical features;</span></li><li><span>volatility features;</span></li><li><span>Hurst features;</span></li><li><span>feature registries;</span></li><li><span>causal feature auditing.</span></li></ul><h3><code dir="ltr"><span>modeling</span></code></h3><p class="isSelectedEnd"><span>Responsible for:</span></p><ul data-spread="false"><li><span>temporal splits;</span></li><li><span>purged walk-forward folds;</span></li><li><span>candidate training;</span></li><li><span>validation metrics;</span></li><li><span>model selection;</span></li><li><span>final refit;</span></li><li><span>locked predictions.</span></li></ul><h3><code dir="ltr"><span>evaluation</span></code></h3><p class="isSelectedEnd"><span>Responsible for:</span></p><ul data-spread="false"><li><span>locked-test truth join;</span></li><li><span>final metrics;</span></li><li><span>static baseline comparison;</span></li><li><span>bootstrap inference;</span></li><li><span>FDR correction;</span></li><li><span>economic backtesting.</span></li></ul><h3><code dir="ltr"><span>pipeline</span></code></h3><p class="isSelectedEnd"><span>Coordinates execution across project phases.</span></p><h3><code dir="ltr"><span>artifacts</span></code></h3><p class="isSelectedEnd"><span>Provides artifact creation and status handling.</span></p><h3><code dir="ltr"><span>config</span></code></h3><p class="isSelectedEnd"><span>Loads and validates experiment configuration.</span></p><h3><code dir="ltr"><span>governance</span></code></h3><p class="isSelectedEnd"><span>Controls manuscript/submission lifecycle states and prevents unauthorized external behavior.</span></p><h3><code dir="ltr"><span>api</span></code></h3><p class="isSelectedEnd"><span>Provides the small ASGI service.</span></p><h2><span>Artifact-First Design</span></h2><p class="isSelectedEnd"><span>The project uses the filesystem as its authoritative research store.</span></p><p class="isSelectedEnd"><span>No database is required by the locked research specification.</span></p><p class="isSelectedEnd"><span>Outputs are written as:</span></p><pre dir="ltr"><code dir="ltr"><span>JSON
CSV
Parquet
Joblib
Markdown
SHA-256 metadata</span></code></pre><h2><span>Decision Hashing</span></h2><p class="isSelectedEnd"><span>Important decisions are serialized deterministically and associated with hashes.</span></p><p class="isSelectedEnd"><span>This makes it easier to detect accidental changes to frozen research decisions.</span></p><h2><span>Artifact Status Vocabulary</span></h2><p class="isSelectedEnd"><span>Generated artifacts may use statuses such as:</span></p><pre dir="ltr"><code dir="ltr"><span>CREATED
NOT_REQUIRED
DEFERRED
MISSING_REQUIRED
INVALID</span></code></pre><p class="isSelectedEnd"><span>This is preferable to fabricating missing results.</span></p><p class="isSelectedEnd"><span>For example, an external journal receipt that does not exist should be represented as absent/blocked rather than generating a fake successful submission.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: Installation-and-Usage.md</span></h1><h1><span>Installation and Usage</span></h1><h2><span>Requirements</span></h2><p class="isSelectedEnd"><span>Recommended environment:</span></p><pre dir="ltr"><code dir="ltr"><span>Python: 3.11–3.13
uv:     0.8+
RAM:    approximately 1 GB free for the default run</span></code></pre><h2><span>Clone Repository</span></h2><pre dir="ltr"><code dir="ltr"><span>git clone https://github.com/leonardo0231/hurst-gated-gold-forecasting.git
cd hurst-gated-gold-forecasting</span></code></pre><h2><span>Install Dependencies</span></h2><pre dir="ltr"><code dir="ltr"><span>uv sync --extra dev</span></code></pre><p class="isSelectedEnd"><span>The committed:</span></p><pre dir="ltr"><code dir="ltr"><span>uv.lock</span></code></pre><p class="isSelectedEnd"><span>is authoritative for reproducible dependency resolution.</span></p><h2><span>Run the Complete Pipeline</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run hge-gold run --config configs/pipeline.yaml</span></code></pre><p class="isSelectedEnd"><span>The default command uses local deterministic sample data.</span></p><p class="isSelectedEnd"><span>No external market feed is automatically downloaded.</span></p><h2><span>Run with Custom Data</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run hge-gold run \
  --config configs/pipeline.yaml \
  --source-csv /absolute/path/gold.csv</span></code></pre><p class="isSelectedEnd"><span>Required columns:</span></p><pre dir="ltr"><code dir="ltr"><span>date
open
high
low
close
volume</span></code></pre><h2><span>Start API</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run uvicorn hge_gold.api:app \
  --host 127.0.0.1 \
  --port 8000</span></code></pre><p class="isSelectedEnd"><span>Test:</span></p><pre dir="ltr"><code dir="ltr"><span>curl http://127.0.0.1:8000/health</span></code></pre><p class="isSelectedEnd"><span>and:</span></p><pre dir="ltr"><code dir="ltr"><span>curl http://127.0.0.1:8000/status</span></code></pre><h2><span>Docker</span></h2><p class="isSelectedEnd"><span>Build:</span></p><pre dir="ltr"><code dir="ltr"><span>docker compose build</span></code></pre><p class="isSelectedEnd"><span>Start:</span></p><pre dir="ltr"><code dir="ltr"><span>docker compose up -d</span></code></pre><p class="isSelectedEnd"><span>Test:</span></p><pre dir="ltr"><code dir="ltr"><span>curl http://localhost:8000/health</span></code></pre><h2><span>Configuration</span></h2><p class="isSelectedEnd"><span>Main configuration:</span></p><pre dir="ltr"><code dir="ltr"><span>configs/pipeline.yaml</span></code></pre><p class="isSelectedEnd"><span>The configuration controls:</span></p><ul data-spread="false"><li><span>execution mode;</span></li><li><span>data policy;</span></li><li><span>target horizons;</span></li><li><span>transaction costs;</span></li><li><span>feature windows;</span></li><li><span>Hurst windows;</span></li><li><span>validation;</span></li><li><span>model families;</span></li><li><span>bootstrap settings;</span></li><li><span>governance permissions.</span></li></ul><p class="isSelectedEnd"><span>Research parameters should not be changed after examining locked-test results and then presented as if they had been pre-specified.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: API.md</span></h1><h1><span>API</span></h1><p class="isSelectedEnd"><span>The project includes a deliberately small ASGI API.</span></p><p class="isSelectedEnd"><span>It is designed for status inspection and data-contract validation—not trading.</span></p><h2><span>Start Server</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run uvicorn hge_gold.api:app \
  --host 127.0.0.1 \
  --port 8000</span></code></pre><h2><code dir="ltr"><span>GET /health</span></code></h2><p class="isSelectedEnd"><span>Returns service health information and current non-live operating mode.</span></p><p class="isSelectedEnd"><span>Example:</span></p><pre dir="ltr"><code dir="ltr"><span>curl http://127.0.0.1:8000/health</span></code></pre><h2><code dir="ltr"><span>GET /status</span></code></h2><p class="isSelectedEnd"><span>Returns information from the latest pipeline execution.</span></p><p class="isSelectedEnd"><span>Example:</span></p><pre dir="ltr"><code dir="ltr"><span>curl http://127.0.0.1:8000/status</span></code></pre><p class="isSelectedEnd"><span>If no execution report exists, the API reports that the pipeline has not yet executed.</span></p><h2><code dir="ltr"><span>POST /validate-data</span></code></h2><p class="isSelectedEnd"><span>Validates an in-memory OHLCV payload against the Phase 1 source contract.</span></p><p class="isSelectedEnd"><span>Example:</span></p><pre dir="ltr"><code dir="ltr"><span>curl -X POST http://127.0.0.1:8000/validate-data \
  -H "Content-Type: application/json" \
  -d '{
    "rows": <span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[
      {
        "date": "2026-01-02",
        "open": 2000,
        "high": 2020,
        "low": 1990,
        "close": 2010,
        "volume": 1000
      }
    ]</span>
  }'</span></code></pre><p class="isSelectedEnd"><span>The endpoint:</span></p><ul data-spread="false"><li><span>validates the payload;</span></li><li><span>does not persist it;</span></li><li><span>does not start training;</span></li><li><span>does not execute trades.</span></li></ul><h2><span>Intentionally Missing Endpoints</span></h2><p class="isSelectedEnd"><span>The API intentionally provides no endpoints for:</span></p><pre dir="ltr"><code dir="ltr"><span>live order execution
broker authentication
credential storage
journal submission
model selection
automatic retraining</span></code></pre><p class="isSelectedEnd"><span>These omissions are part of the project safety boundary.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: Testing-and-Reproducibility.md</span></h1><h1><span>Testing and Reproducibility</span></h1><h2><span>Testing Philosophy</span></h2><p class="isSelectedEnd"><span>A research pipeline must validate both software behavior and research invariants.</span></p><p class="isSelectedEnd"><span>A green application that silently leaks target information is not scientifically valid.</span></p><p class="isSelectedEnd"><span>The automated test suite therefore covers both conventional software behavior and financial-ML research constraints.</span></p><h2><span>Pytest</span></h2><p class="isSelectedEnd"><span>Run:</span></p><pre dir="ltr"><code dir="ltr"><span>uv run pytest</span></code></pre><p class="isSelectedEnd"><span>Full coverage execution:</span></p><pre dir="ltr"><code dir="ltr"><span>uv run pytest \
  --junitxml=artifacts/test-results/pytest-junit.xml \
  --cov=hge_gold \
  --cov-report=term-missing \
  --cov-report=html:artifacts/test-results/htmlcov</span></code></pre><h2><span>Ruff</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run ruff check .</span></code></pre><h2><span>Mypy</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run mypy src/hge_gold</span></code></pre><h2><span>Bandit</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run bandit \
  -q \
  -r src/hge_gold \
  -f json \
  -o artifacts/test-results/bandit.json</span></code></pre><h2><span>Dependency Audit</span></h2><pre dir="ltr"><code dir="ltr"><span>uv run pip-audit \
  --format json \
  --output artifacts/test-results/pip-audit.json</span></code></pre><h2><span>Research Tests</span></h2><p class="isSelectedEnd"><span>The suite checks important invariants including:</span></p><pre dir="ltr"><code dir="ltr"><span>data schema validation
OHLC edge cases
target formulas
threshold conversion
target leakage
feature leakage
Hurst bounds
feature/target separation
chronological splitting
locked-test isolation
prediction probability validity
selected-model coverage
Phase 5 truth join
transaction cost accounting
artifact statuses
decision hashes
API behavior
end-to-end execution</span></code></pre><h2><span>Failure Policy</span></h2><p class="isSelectedEnd"><span>A failing test must not simply be removed or skipped to make the build appear successful.</span></p><p class="isSelectedEnd"><span>Likewise, unavailable integrations should be reported as blocked or simulated.</span></p><p class="isSelectedEnd"><span>The default offline project intentionally does not claim successful testing against:</span></p><pre dir="ltr"><code dir="ltr"><span>real brokers
paid data vendors
journal portals
live order execution
external credentials</span></code></pre><h2><span>Reproducibility</span></h2><p class="isSelectedEnd"><span>Reproducibility is supported through:</span></p><ul data-spread="false"><li><span>deterministic random seed;</span></li><li><span>configuration-controlled execution;</span></li><li><code dir="ltr"><span>uv.lock</span></code><span>;</span></li><li><span>frozen model-selection artifacts;</span></li><li><span>artifact hashes;</span></li><li><span>explicit data provenance;</span></li><li><span>stored evaluation reports.</span></li></ul><p class="isSelectedEnd"><span>The default project seed is:</span></p><pre dir="ltr"><code dir="ltr"><span>42</span></code></pre><div contenteditable="false"><hr></div><h1><span>FILE: Artifacts-and-Outputs.md</span></h1><h1><span>Artifacts and Outputs</span></h1><p class="isSelectedEnd"><span>The project generates explicit artifacts at every major stage.</span></p><h2><span>Processed Targets</span></h2><pre dir="ltr"><code dir="ltr"><span>data/processed/targets/gold_multitask_targets.parquet</span></code></pre><p class="isSelectedEnd"><span>Contains constructed forecasting targets.</span></p><h2><span>Feature Matrix</span></h2><pre dir="ltr"><code dir="ltr"><span>data/processed/features/gold_feature_matrix.parquet</span></code></pre><p class="isSelectedEnd"><span>Contains causal model features without target columns.</span></p><h2><span>Modeling Base</span></h2><pre dir="ltr"><code dir="ltr"><span>data/processed/modeling_base/phase3_modeling_base_gold_only.parquet</span></code></pre><p class="isSelectedEnd"><span>Provides the registered modeling dataset under the current target policy.</span></p><h2><span>Locked Predictions</span></h2><pre dir="ltr"><code dir="ltr"><span>data/predictions/phase4/phase4_locked_test_predictions.parquet</span></code></pre><p class="isSelectedEnd"><span>Contains predictions produced before final locked truth is attached.</span></p><h2><span>Selected Model Map</span></h2><pre dir="ltr"><code dir="ltr"><span>artifacts/metadata/phase4_selected_model_map.json</span></code></pre><p class="isSelectedEnd"><span>Records the frozen selected model for every task and horizon.</span></p><h2><span>Final Metrics</span></h2><pre dir="ltr"><code dir="ltr"><span>artifacts/metadata/phase5_locked_test_metrics_report.csv</span></code></pre><p class="isSelectedEnd"><span>Contains final task-level locked-test metrics.</span></p><h2><span>Baseline Comparison</span></h2><pre dir="ltr"><code dir="ltr"><span>artifacts/metadata/phase5_baseline_comparison_report.csv</span></code></pre><p class="isSelectedEnd"><span>Compares selected models against registered baselines.</span></p><h2><span>Statistical Significance</span></h2><pre dir="ltr"><code dir="ltr"><span>artifacts/metadata/phase5_statistical_significance_report.csv</span></code></pre><p class="isSelectedEnd"><span>Contains bootstrap tests and FDR-adjusted q-values.</span></p><h2><span>Trade Ledger</span></h2><pre dir="ltr"><code dir="ltr"><span>data/backtests/phase5/phase5_trade_ledger.parquet</span></code></pre><p class="isSelectedEnd"><span>Stores execution-aligned simulated trades.</span></p><h2><span>Backtest Performance</span></h2><pre dir="ltr"><code dir="ltr"><span>data/backtests/phase5/phase5_backtest_performance_report.csv</span></code></pre><p class="isSelectedEnd"><span>Contains net return, Sharpe ratio, drawdown, turnover, and cost scenarios.</span></p><h2><span>Manuscript</span></h2><pre dir="ltr"><code dir="ltr"><span>reports/phase6/manuscript/full_manuscript_draft.md</span></code></pre><p class="isSelectedEnd"><span>Generated evidence-controlled manuscript draft.</span></p><h2><span>Submission Package</span></h2><pre dir="ltr"><code dir="ltr"><span>reports/phase7/submission/phase7_generic_submission_package.zip</span></code></pre><p class="isSelectedEnd"><span>Generic submission package.</span></p><p class="isSelectedEnd"><span>Creation of this package does not imply that an external journal submission occurred.</span></p><h2><span>Execution Report</span></h2><pre dir="ltr"><code dir="ltr"><span>reports/execution_report.json</span></code></pre><p class="isSelectedEnd"><span>Contains high-level information about the most recent pipeline run.</span></p><h2><span>Artifact Metadata</span></h2><p class="isSelectedEnd"><span>Many phases additionally produce:</span></p><pre dir="ltr"><code dir="ltr"><span>artifact manifests
decision JSON files
registries
SHA-256 sidecars
audit reports</span></code></pre><p class="isSelectedEnd"><span>These files form part of the project's audit trail rather than being disposable intermediate outputs.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: Limitations.md</span></h1><h1><span>Limitations</span></h1><p class="isSelectedEnd"><span>The project deliberately records limitations instead of hiding them behind model metrics.</span></p><h2><span>Sample Data</span></h2><p class="isSelectedEnd"><span>The default execution uses deterministic sample data.</span></p><p class="isSelectedEnd"><span>It is suitable for:</span></p><pre dir="ltr"><code dir="ltr"><span>software testing
pipeline verification
artifact verification
reproducibility testing</span></code></pre><p class="isSelectedEnd"><span>It is not suitable for making claims about real gold-market predictability.</span></p><h2><span>Paper-Grade Data</span></h2><p class="isSelectedEnd"><span>The current default source does not provide fully verified:</span></p><ul data-spread="false"><li><span>exchange timestamps;</span></li><li><span>settlement data;</span></li><li><span>open interest;</span></li><li><span>contract rolls;</span></li><li><span>vendor provenance.</span></li></ul><p class="isSelectedEnd"><span>Therefore paper-grade readiness remains unavailable under the default run.</span></p><h2><span>Gold-Only Feature Set</span></h2><p class="isSelectedEnd"><span>Current models do not use:</span></p><pre dir="ltr"><code dir="ltr"><span>macroeconomic variables
interest rates
USD indices
real yields
COT positioning
cross-market relationships
safe-haven proxies
news sentiment</span></code></pre><p class="isSelectedEnd"><span>Some of these variables may contain relevant information about gold.</span></p><h2><span>GARCH</span></h2><p class="isSelectedEnd"><span>GARCH-derived features are currently deferred.</span></p><p class="isSelectedEnd"><span>Volatility modeling is therefore intentionally incomplete relative to what could be explored in an expanded study.</span></p><h2><span>Market Non-Stationarity</span></h2><p class="isSelectedEnd"><span>Relationships discovered in historical samples may disappear when market regimes change.</span></p><p class="isSelectedEnd"><span>This limitation applies even to statistically significant results.</span></p><h2><span>Hurst Estimation</span></h2><p class="isSelectedEnd"><span>Rolling Hurst estimates may be unstable in finite samples and sensitive to estimation methodology.</span></p><p class="isSelectedEnd"><span>Hurst should not be interpreted as a guaranteed trend/mean-reversion detector.</span></p><h2><span>Return Forecasting</span></h2><p class="isSelectedEnd"><span>Current locked-test return-regression models do not improve on the historical-mean baseline.</span></p><h2><span>Volatility Forecasting</span></h2><p class="isSelectedEnd"><span>Current selected models do not outperform the historical-variance baseline under the registered primary QLIKE comparison.</span></p><h2><span>Trading Performance</span></h2><p class="isSelectedEnd"><span>The primary cost-aware backtest is negative under every tested cost scenario.</span></p><p class="isSelectedEnd"><span>The project therefore provides no current evidence of a profitable trading strategy.</span></p><h2><span>External Validation</span></h2><p class="isSelectedEnd"><span>The default results have not been validated using multiple independent institutional-quality market datasets.</span></p><h2><span>Live Execution</span></h2><p class="isSelectedEnd"><span>No live trading infrastructure is included in the validated research scope.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: Safety-and-Scope.md</span></h1><h1><span>Safety and Scope</span></h1><h2><span>Operating Modes</span></h2><p class="isSelectedEnd"><span>Permitted modes are intentionally non-live:</span></p><pre dir="ltr"><code dir="ltr"><span>offline
simulation
sandbox
paper</span></code></pre><p class="isSelectedEnd"><span>The default configuration uses:</span></p><pre dir="ltr"><code dir="ltr"><span>offline</span></code></pre><h2><span>No Live Trading</span></h2><p class="isSelectedEnd"><span>The repository does not:</span></p><pre dir="ltr"><code dir="ltr"><span>connect to a live broker
send live market orders
manage production trading credentials
autonomously risk capital</span></code></pre><h2><span>No Investment Advice</span></h2><p class="isSelectedEnd"><span>Outputs are research artifacts.</span></p><p class="isSelectedEnd"><span>Predictions, classifications, backtests, and generated reports must not be interpreted as personalized investment advice.</span></p><h2><span>No Hidden External Data</span></h2><p class="isSelectedEnd"><span>The default run does not silently download or substitute undocumented data sources.</span></p><p class="isSelectedEnd"><span>Real data must be explicitly supplied and audited.</span></p><h2><span>No Automatic Research Claim Upgrade</span></h2><p class="isSelectedEnd"><span>A successful software execution cannot automatically change:</span></p><pre dir="ltr"><code dir="ltr"><span>MVP evidence</span></code></pre><p class="isSelectedEnd"><span>into:</span></p><pre dir="ltr"><code dir="ltr"><span>paper-grade evidence</span></code></pre><p class="isSelectedEnd"><span>Scientific readiness requires the appropriate underlying data and audits.</span></p><h2><span>No Fake Submission</span></h2><p class="isSelectedEnd"><span>Phases 6–11 can prepare or govern research artifacts.</span></p><p class="isSelectedEnd"><span>They do not fabricate:</span></p><ul data-spread="false"><li><span>journal receipts;</span></li><li><span>reviewer messages;</span></li><li><span>editorial decisions;</span></li><li><span>publication events.</span></li></ul><h2><span>API Boundary</span></h2><p class="isSelectedEnd"><span>The ASGI API intentionally excludes endpoints capable of:</span></p><ul data-spread="false"><li><span>submitting orders;</span></li><li><span>providing broker credentials;</span></li><li><span>changing selected models;</span></li><li><span>automatically retraining models;</span></li><li><span>externally submitting manuscripts.</span></li></ul><h2><span>Research Integrity</span></h2><p class="isSelectedEnd"><span>If required evidence is unavailable, the correct state is:</span></p><pre dir="ltr"><code dir="ltr"><span>DEFERRED
MISSING_REQUIRED
NOT_READY</span></code></pre><p class="isSelectedEnd"><span>rather than pretending that the missing step succeeded.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: Roadmap.md</span></h1><h1><span>Roadmap</span></h1><p class="isSelectedEnd"><span>This roadmap describes possible research extensions rather than guaranteed deliverables.</span></p><h2><span>Stage 1 — Paper-Grade Market Data</span></h2><p class="isSelectedEnd"><span>Replace the deterministic sample fixture with audited historical gold data.</span></p><p class="isSelectedEnd"><span>Required improvements include:</span></p><pre dir="ltr"><code dir="ltr"><span>verified vendor provenance
exchange-aware timestamps
settlement information
continuous-contract documentation
roll methodology
missing-data audit</span></code></pre><h2><span>Stage 2 — Extended Volatility Modeling</span></h2><p class="isSelectedEnd"><span>Implement and validate deferred GARCH-family features.</span></p><p class="isSelectedEnd"><span>Possible areas:</span></p><pre dir="ltr"><code dir="ltr"><span>GARCH
EGARCH
GJR-GARCH
volatility regime comparison</span></code></pre><p class="isSelectedEnd"><span>Any new feature set should be evaluated under a new research experiment rather than retroactively modifying the current locked result.</span></p><h2><span>Stage 3 — Cross-Market Research</span></h2><p class="isSelectedEnd"><span>After availability timing is audited, evaluate information such as:</span></p><pre dir="ltr"><code dir="ltr"><span>USD
interest rates
real yields
equity volatility
other precious metals</span></code></pre><h2><span>Stage 4 — Macroeconomic Features</span></h2><p class="isSelectedEnd"><span>Potential expansion:</span></p><pre dir="ltr"><code dir="ltr"><span>inflation
policy rates
labor-market indicators
economic surprises
monetary-policy events</span></code></pre><p class="isSelectedEnd"><span>Release timing must be modeled carefully to avoid look-ahead bias.</span></p><h2><span>Stage 5 — Alternative Regime Detection</span></h2><p class="isSelectedEnd"><span>Compare Hurst-based regimes with alternatives such as:</span></p><pre dir="ltr"><code dir="ltr"><span>volatility regimes
change-point detection
hidden-state models
trend-strength regimes</span></code></pre><h2><span>Stage 6 — Model Expansion</span></h2><p class="isSelectedEnd"><span>Potential candidates may include:</span></p><pre dir="ltr"><code dir="ltr"><span>gradient boosting
specialized time-series models
probabilistic forecasting
carefully validated neural architectures
ensembles</span></code></pre><p class="isSelectedEnd"><span>Model complexity should only be introduced when validation evidence justifies it.</span></p><h2><span>Stage 7 — External Validation</span></h2><p class="isSelectedEnd"><span>Replicate the experiment across:</span></p><pre dir="ltr"><code dir="ltr"><span>different historical periods
different data vendors
different contract constructions
out-of-sample future data</span></code></pre><h2><span>Stage 8 — Economic Strategy Research</span></h2><p class="isSelectedEnd"><span>Only after forecasting evidence becomes sufficiently stable should strategy-level research consider:</span></p><pre dir="ltr"><code dir="ltr"><span>position sizing
confidence thresholds
risk controls
trade filtering
portfolio constraints</span></code></pre><p class="isSelectedEnd"><span>These parameters must be developed without optimizing against the current locked test.</span></p><h2><span>Stage 9 — Paper Trading</span></h2><p class="isSelectedEnd"><span>A future system may expose predictions to a separate paper-trading integration.</span></p><p class="isSelectedEnd"><span>This should remain architecturally separated from the scientific training/evaluation pipeline.</span></p><h2><span>Stage 10 — Publication</span></h2><p class="isSelectedEnd"><span>When paper-grade evidence exists:</span></p><pre dir="ltr"><code dir="ltr"><span>select target journal
update manuscript
complete compliance checks
submit with explicit human authorization
archive external receipts</span></code></pre><div contenteditable="false"><hr></div><h1><span>FILE: FAQ.md</span></h1><h1><span>Frequently Asked Questions</span></h1><h2><span>Is this a trading bot?</span></h2><p class="isSelectedEnd"><span>No.</span></p><p class="isSelectedEnd"><span>The current repository is a forecasting research framework.</span></p><p class="isSelectedEnd"><span>It does not place live orders.</span></p><h2><span>Does the model predict gold prices directly?</span></h2><p class="isSelectedEnd"><span>The framework studies multiple targets rather than only future price level.</span></p><p class="isSelectedEnd"><span>These include:</span></p><pre dir="ltr"><code dir="ltr"><span>direction
return
trade action
realized volatility</span></code></pre><h2><span>Why are there four forecast horizons?</span></h2><p class="isSelectedEnd"><span>Different market effects may exist at different temporal scales.</span></p><p class="isSelectedEnd"><span>The project therefore evaluates:</span></p><pre dir="ltr"><code dir="ltr"><span>1
5
10
20</span></code></pre><p class="isSelectedEnd"><span>trading-day horizons separately.</span></p><h2><span>What does HGE mean?</span></h2><p class="isSelectedEnd"><span>HGE refers to the project's Hurst-gated forecasting concept.</span></p><p class="isSelectedEnd"><span>Hurst-based information is used as part of the regime representation and in dedicated rule-based candidates.</span></p><h2><span>Does Hurst guarantee whether price will trend?</span></h2><p class="isSelectedEnd"><span>No.</span></p><p class="isSelectedEnd"><span>The Hurst exponent is a statistical estimator, not a deterministic market predictor.</span></p><h2><span>Why not use a random train/test split?</span></h2><p class="isSelectedEnd"><span>Because future and past financial observations are temporally related.</span></p><p class="isSelectedEnd"><span>Random splitting can create unrealistic information sharing.</span></p><p class="isSelectedEnd"><span>The project instead uses chronological walk-forward validation.</span></p><h2><span>What is a locked test set?</span></h2><p class="isSelectedEnd"><span>It is a final period whose true outcomes are not used during feature selection, model selection, or hyperparameter development.</span></p><p class="isSelectedEnd"><span>It provides a more credible final estimate of generalization.</span></p><h2><span>Are the current results profitable?</span></h2><p class="isSelectedEnd"><span>No.</span></p><p class="isSelectedEnd"><span>The current default cost-aware backtest is negative.</span></p><h2><span>But some classification results beat the baseline. Isn't that enough?</span></h2><p class="isSelectedEnd"><span>No.</span></p><p class="isSelectedEnd"><span>Classification skill and economic profitability are different questions.</span></p><p class="isSelectedEnd"><span>A model can classify certain regimes better than a baseline while still losing money after execution.</span></p><h2><span>Why are the results still useful?</span></h2><p class="isSelectedEnd"><span>Because the project demonstrates:</span></p><pre dir="ltr"><code dir="ltr"><span>research architecture
causal feature construction
leakage control
time-series validation
locked evaluation
statistical testing
economic testing
artifact governance</span></code></pre><p class="isSelectedEnd"><span>Negative results are scientifically informative when the methodology is valid.</span></p><h2><span>Can I supply real gold data?</span></h2><p class="isSelectedEnd"><span>Yes.</span></p><p class="isSelectedEnd"><span>A properly structured CSV can be passed using </span><code dir="ltr"><span>--source-csv</span></code><span>.</span></p><p class="isSelectedEnd"><span>However, simply providing real prices does not automatically make the dataset paper-grade.</span></p><p class="isSelectedEnd"><span>Data provenance and timestamp assumptions should also be audited.</span></p><h2><span>Does the project use macroeconomic data?</span></h2><p class="isSelectedEnd"><span>Not in the current MVP.</span></p><h2><span>Does it use GARCH?</span></h2><p class="isSelectedEnd"><span>Not currently.</span></p><p class="isSelectedEnd"><span>GARCH features are explicitly deferred.</span></p><h2><span>Can it connect to a broker?</span></h2><p class="isSelectedEnd"><span>Live broker connectivity is outside the current validated scope.</span></p><h2><span>Is this financial advice?</span></h2><p class="isSelectedEnd"><span>No.</span></p><p class="isSelectedEnd"><span>The repository is intended for software engineering and research purposes.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: References.md</span></h1><h1><span>References</span></h1><p class="isSelectedEnd"><span>This page collects background references relevant to the statistical and methodological ideas used by the project.</span></p><h2><span>Hurst Exponent and Long-Range Dependence</span></h2><p class="isSelectedEnd"><span>Hurst, H. E. (1951).</span><br><strong><span>Long-Term Storage Capacity of Reservoirs.</span></strong><br><span>Transactions of the American Society of Civil Engineers, 116, 770–799.</span></p><p class="isSelectedEnd"><span>This classical work introduced the rescaled-range analysis that later became strongly associated with the Hurst exponent.</span></p><p class="isSelectedEnd"><span>Mandelbrot, B. B., &amp; Wallis, J. R. (1969).</span><br><strong><span>Robustness of the Rescaled Range R/S in the Measurement of Noncyclic Long Run Statistical Dependence.</span></strong><br><span>Water Resources Research.</span></p><p class="isSelectedEnd"><span>This work further developed the interpretation and use of rescaled-range statistics for persistent time-series behavior.</span></p><h2><span>Financial Machine Learning</span></h2><p class="isSelectedEnd"><span>López de Prado, M. (2018).</span><br><strong><span>Advances in Financial Machine Learning.</span></strong><br><span>Wiley.</span></p><p class="isSelectedEnd"><span>Relevant concepts include:</span></p><ul data-spread="false"><li><span>leakage-aware financial ML;</span></li><li><span>purged validation;</span></li><li><span>embargo concepts;</span></li><li><span>backtest overfitting;</span></li><li><span>financial labeling.</span></li></ul><h2><span>Statistical Evaluation</span></h2><p class="isSelectedEnd"><span>Benjamini, Y., &amp; Hochberg, Y. (1995).</span><br><strong><span>Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing.</span></strong><br><span>Journal of the Royal Statistical Society: Series B.</span></p><p class="isSelectedEnd"><span>The project uses False Discovery Rate correction to control multiple statistical comparisons.</span></p><h2><span>Reproducibility</span></h2><p class="isSelectedEnd"><span>The repository additionally relies on reproducible software practices including:</span></p><pre dir="ltr"><code dir="ltr"><span>version-controlled configuration
locked dependencies
deterministic seeds
artifact manifests
hash-based decision tracking
explicit provenance</span></code></pre><h2><span>Project-Specific Source of Truth</span></h2><p class="isSelectedEnd"><span>For exact implementation details, the primary references are the version-controlled repository artifacts:</span></p><pre dir="ltr"><code dir="ltr"><span>configs/pipeline.yaml
docs/
src/hge_gold/
artifacts/metadata/
reports/</span></code></pre><p class="isSelectedEnd"><span>When documentation and executable behavior differ, the specific repository version used for an experiment should be archived and reported.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: Citation.md</span></h1><h1><span>Citation</span></h1><h2><span>Repository Citation</span></h2><p class="isSelectedEnd"><span>Until an associated peer-reviewed paper or DOI is available, the recommended approach is to cite the repository and the exact version or commit used in the experiment.</span></p><p class="isSelectedEnd"><span>Suggested format:</span></p><pre dir="ltr"><code dir="ltr"><span>HGE — Hurst-Gated Gold Forecasting Framework.
GitHub repository:
https://github.com/leonardo0231/hurst-gated-gold-forecasting</span></code></pre><p class="isSelectedEnd"><span>For reproducible academic work, also report:</span></p><pre dir="ltr"><code dir="ltr"><span>repository commit SHA
experiment configuration
data-source version
execution date
target-policy ID
feature-set ID</span></code></pre><p class="isSelectedEnd"><span>Current policy identifiers include:</span></p><pre dir="ltr"><code dir="ltr"><span>Target policy:
final_mvp_v1

Feature set:
gold_only_mvp_feature_set_v1</span></code></pre><h2><span>BibTeX Template</span></h2><p class="isSelectedEnd"><span>Replace the author information as appropriate before using this entry in a publication.</span></p><pre dir="ltr"><code dir="ltr"><span>@software{hge_gold_forecasting,
  title        = {HGE: Hurst-Gated Gold Forecasting Framework},
  author       = {Repository Authors},
  year         = {2026},
  url          = {https://github.com/leonardo0231/hurst-gated-gold-forecasting},
  note         = {Audit-first multi-horizon gold forecasting research framework}
}</span></code></pre><h2><span>Future Paper Citation</span></h2><p class="isSelectedEnd"><span>If a paper associated with this project is published, this page should be updated so that the paper becomes the primary scientific citation while the repository remains the software citation.</span></p><div contenteditable="false"><hr></div><h1><span>FILE: _Sidebar.md</span></h1><h1><span>HGE Wiki</span></h1><h3><span>Start Here</span></h3><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki"><span>Home</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Project-Overview"><span>Project Overview</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Research-Methodology"><span>Research Methodology</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Research-Pipeline"><span>Research Pipeline</span></a></p><div contenteditable="false"><hr></div><h3><span>Research</span></h3><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Data-Pipeline"><span>Data Pipeline</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Target-Engineering"><span>Target Engineering</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Feature-Engineering"><span>Feature Engineering</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Hurst-Exponent"><span>Hurst Exponent</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Modeling"><span>Modeling</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Validation-Strategy"><span>Validation Strategy</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Evaluation"><span>Evaluation</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Backtesting"><span>Backtesting</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Results"><span>Results</span></a></p><div contenteditable="false"><hr></div><h3><span>Development</span></h3><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Architecture"><span>Architecture</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Installation-and-Usage"><span>Installation and Usage</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/API"><span>API</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Testing-and-Reproducibility"><span>Testing and Reproducibility</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Artifacts-and-Outputs"><span>Artifacts and Outputs</span></a></p><div contenteditable="false"><hr></div><h3><span>Project</span></h3><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Limitations"><span>Limitations</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Safety-and-Scope"><span>Safety and Scope</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Roadmap"><span>Roadmap</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/FAQ"><span>FAQ</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/References"><span>References</span></a></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Citation"><span>Citation</span></a></p><div contenteditable="false"><hr></div><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting"><span>GitHub Repository</span></a></p><div contenteditable="false"><hr></div><h1><span>FILE: _Footer.md</span></h1><p class="isSelectedEnd"><strong><span>HGE — Hurst-Gated Gold Forecasting Framework</span></strong></p><p class="isSelectedEnd"><span>Research software for reproducible financial time-series experimentation.</span></p><p class="isSelectedEnd"><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting"><span>Repository</span></a><span> · </span><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki"><span>Home</span></a><span> · </span><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Results"><span>Results</span></a><span> · </span><a href="https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Citation"><span>Citation</span></a></p><p><em><span>Research use only. No live trading or investment advice.</span></em></p><!--EndFragment-->
</body>
</html>FILE: Home.md
HGE — Hurst-Gated Gold Forecasting Framework

Welcome to the documentation for HGE — Hurst-Gated Gold Forecasting Framework, an audit-first machine-learning research framework for studying multi-horizon forecasting of gold-market behavior.

The project investigates whether causal information extracted from historical gold OHLCV data—including technical, volatility, and Hurst-exponent features—can provide statistically meaningful information about future market direction, returns, trading actions, and volatility.

The framework is intentionally designed around research reproducibility, temporal causality, leakage prevention, locked evaluation, and explicit separation between statistical performance and economic usefulness.

Important: The default repository execution uses deterministic sample data for software verification. It is not paper-grade market evidence and must not be interpreted as an investment or trading system.

Main Research Tasks

The framework evaluates four prediction tasks:

Task	Description
Direction Classification	Predict upward, neutral, or downward future price direction
Return Regression	Predict future log return
Trade Action Classification	Predict long, flat, or short economic action
Volatility Regression	Predict future realized variance/volatility

All tasks are evaluated over four forecast horizons:

1 trading day
5 trading days
10 trading days
20 trading days
Core Design Principles

The project follows several strict principles:

Causal features
Every feature available at time t must be computable using only information available at or before t.

Chronological validation
Random train/test splitting is prohibited. Development uses purged walk-forward validation.

Locked test set
The final chronological test block is isolated from model selection and inspected only during final evaluation.

Auditability
Decisions, artifacts, configurations, model selections, and scientific claims are explicitly recorded.

Economic realism
Predictive performance is evaluated separately from trading performance, including transaction costs and slippage.

Safety-first execution
The default project never connects to a broker, sends live orders, stores trading credentials, or performs external journal submissions.

High-Level Pipeline
Research Protocol
      ↓
Audited Market Data
      ↓
Target Construction
      ↓
Causal Feature Engineering
      ↓
Purged Walk-Forward Modeling
      ↓
Frozen Model Selection
      ↓
Locked Test Evaluation
      ↓
Cost-Aware Backtesting
      ↓
Evidence-Controlled Manuscript
      ↓
Submission & Research Governance
Documentation

Start with:

[Project Overview](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Project-Overview)
[Research Methodology](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Research-Methodology)
[Research Pipeline](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Research-Pipeline)
[Results](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Results)

Technical documentation:

[Data Pipeline](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Data-Pipeline)
[Target Engineering](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Target-Engineering)
[Feature Engineering](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Feature-Engineering)
[Hurst Exponent](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Hurst-Exponent)
[Modeling](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Modeling)
[Validation Strategy](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Validation-Strategy)
[Evaluation](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Evaluation)
[Backtesting](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Backtesting)
[Architecture](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Architecture)

Developer documentation:

[Installation and Usage](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Installation-and-Usage)
[API](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/API)
[Testing and Reproducibility](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Testing-and-Reproducibility)
[Artifacts and Outputs](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Artifacts-and-Outputs)

Project governance:

[Limitations](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Limitations)
[Safety and Scope](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Safety-and-Scope)
[Roadmap](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Roadmap)
[FAQ](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/FAQ)
[References](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/References)
[Citation](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Citation)
FILE: Project-Overview.md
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

FILE: Research-Methodology.md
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
FILE: Research-Pipeline.md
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

FILE: Data-Pipeline.md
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
FILE: Target-Engineering.md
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

FILE: Feature-Engineering.md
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

FILE: Hurst-Exponent.md
Hurst Exponent
What Is the Hurst Exponent?

The Hurst exponent is a statistical measure commonly used to study long-range dependence and persistence in time series.

It is generally represented by:

H

with values commonly interpreted within the interval from approximately 0 to 1.

Basic Interpretation

A simplified interpretation is:

Hurst Value	Interpretation
H < 0.5	Anti-persistent / mean-reverting tendency
H ≈ 0.5	Behavior closer to an uncorrelated random process
H > 0.5	Persistent / trending tendency

This interpretation must be used carefully.

The Hurst exponent does not prove that a market will trend or reverse in the future.

It is a statistical description of observed behavior and can be unstable in finite financial samples.

Why Use Hurst in This Project?

Many forecasting systems implicitly assume that the same predictive relationship applies under every market regime.

HGE investigates a different idea:

Model behavior may depend on the current statistical regime.

A persistent environment may respond differently to momentum information than an anti-persistent environment.

Hurst-related features therefore provide additional context describing the recent structure of the series.

Current Hurst Features

The implementation contains:

hurst_rs_63
hurst_rs_126
hurst_zscore_252
hurst_delta_20
hurst_regime_label
Rolling Hurst Estimates

Two principal windows are used:

63 trading observations
126 trading observations

Using rolling windows allows the estimate to evolve through time.

Hurst Z-Score

hurst_zscore_252 provides context relative to the longer-term distribution of recent Hurst estimates.

Rather than considering only the absolute value of H, the system can therefore identify whether the current estimate is unusually high or low relative to recent history.

Hurst Change

hurst_delta_20 measures changes in Hurst behavior over time.

A changing Hurst estimate may indicate a transition between regimes.

Hurst Regime

hurst_regime_label converts continuous persistence information into a categorical regime representation.

The exact implementation remains part of the registered feature-generation logic and should not be modified after model-selection results are known.

Hurst-Gated Candidates

The project includes rule-based Hurst-gated candidate models.

The purpose is not to assume that Hurst gating must outperform conventional models.

Instead, it creates a testable candidate architecture whose performance can be compared with simpler baselines and machine-learning models.

Important Limitation

Hurst estimates can be sensitive to:

sample size;
estimator choice;
structural breaks;
non-stationarity;
volatility clustering;
market microstructure.

Therefore, Hurst information is treated as a feature and regime hypothesis—not as a deterministic trading rule.

FILE: Modeling.md
Modeling
Overview

Phase 4 performs model development while maintaining complete isolation from locked-test truth.

Candidate families include:

baseline
linear_regularized
tree_ensemble
Hurst-gated rule-based candidates
Baseline Models

Baselines provide the minimum reference level that a more complex model must justify.

Examples include:

majority-class prediction;
historical mean return;
historical variance;
flat/majority economic action.

A complex model is not considered useful merely because its raw metric appears reasonable. It must also be compared with an appropriate simple baseline.

Regularized Linear Models

Linear candidates provide an interpretable middle ground between static baselines and nonlinear models.

Regularization helps reduce overfitting when several correlated technical features exist.

Tree Ensembles

Tree-based ensembles model nonlinear interactions among features.

They are particularly useful when relationships depend on combinations such as:

momentum × volatility regime
Hurst regime × recent return
drawdown × volatility

without requiring those interactions to be manually specified.

Hurst-Gated Candidates

HGE rule-based models use Hurst-related regime information to alter prediction behavior.

They provide a direct test of the hypothesis that persistence information can help distinguish market regimes.

Model Selection

Model selection uses development validation only.

The frozen selected-model map explicitly records:

selection_uses_locked_test: false
immutable_after_frozen: true
Currently Selected Models
Direction Classification
Horizon	Selected Family
1	HGE rule-based
5	Tree ensemble
10	Tree ensemble
20	Tree ensemble
Return Regression
Horizon	Selected Family
1	Baseline
5	Baseline
10	Tree ensemble
20	Baseline
Trade Action Classification
Horizon	Selected Family
1	Tree ensemble
5	Tree ensemble
10	Tree ensemble
20	HGE rule-based
Volatility Regression
Horizon	Selected Family
1	HGE rule-based
5	Tree ensemble
10	Tree ensemble
20	HGE rule-based
Final Refit

After model selection is frozen, the selected candidate may be refitted using the allowed development observations.

The locked test remains excluded.

Locked Predictions

Phase 4 finally writes predictions for the locked period.

The true locked targets are deliberately excluded from this artifact.

Evaluation occurs later in Phase 5.

FILE: Validation-Strategy.md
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

FILE: Evaluation.md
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

FILE: Backtesting.md
Backtesting
Purpose

The backtest determines whether trade-action predictions can produce useful economic behavior after execution costs.

Backtesting is intentionally performed after model selection.

It is never used to choose the predictive model.

Primary Backtest

The configured primary trading horizon is:

1 trading day

The selected model is:

trade_action_classification_h1_tree_ensemble

The execution convention is:

daily_rebalanced_next_period
Transaction Costs

Sensitivity analysis is performed under:

1 bps
3 bps
5 bps
10 bps

The configured main round-trip convention consists of:

3 bps transaction cost
2 bps slippage
---------------------
5 bps total
Performance Metrics

Backtest outputs include:

Net Return
Sharpe Ratio
Maximum Drawdown
Turnover
Current Sample-Execution Result
Cost	Net Return	Sharpe	Max Drawdown
1 bps	-30.33%	-3.19	-32.59%
3 bps	-31.80%	-3.38	-33.98%
5 bps	-33.24%	-3.57	-35.34%
10 bps	-36.72%	-4.03	-38.62%

Turnover was:

107

in each evaluated cost scenario.

Interpretation

The current sample execution does not demonstrate a usable trading edge.

In fact, the economic evaluation is clearly negative.

This result is intentionally retained because the project separates scientific forecasting experiments from claims of profitability.

Important Context

The default execution uses deterministic sample data.

Therefore, these values must not be interpreted as estimates of expected live-market performance.

The backtest primarily demonstrates that:

signals can be translated into positions;
execution timing is explicit;
transaction costs are applied;
performance metrics are generated;
economic failure is reported rather than hidden.
Main Output Files
data/backtests/phase5/phase5_trade_signal_dataset.parquet
data/backtests/phase5/phase5_trade_ledger.parquet
data/backtests/phase5/phase5_backtest_performance_report.csv
data/backtests/phase5/phase5_transaction_cost_robustness_report.csv
FILE: Results.md
Results
Important Interpretation Notice

These results come from the repository's default deterministic sample execution.

They validate the experimental and software pipeline but are not paper-grade market evidence.

Direction Classification

Locked-test Macro-F1:

Horizon	Model	Macro-F1	Majority Baseline
1	HGE rule-based	0.294	0.206
5	Tree ensemble	0.421	0.176
10	Tree ensemble	0.414	0.163
20	Tree ensemble	0.396	0.170

All four selected direction models numerically outperform their static majority-class baseline.

The largest absolute improvements appear at the 5- and 10-day horizons.

Statistical Significance

FDR-adjusted q-values:

Horizon	q-value
1	0.0944
5	0.0000
10	0.0000
20	0.0948

Under a conventional 5% threshold, the 5- and 10-day direction improvements remain statistically supported after correction.

The 1- and 20-day results do not.

Return Regression

Locked-test RMSE:

Horizon	RMSE
1	0.01058
5	0.02652
10	0.04086
20	0.06204

None of the selected return models outperform the registered historical-mean return baseline on locked-test RMSE.

This is an important negative result.

It suggests that the current feature/model configuration does not provide convincing continuous-return forecasting value.

Trade Action Classification

Macro-F1:

Horizon	Model	Macro-F1	Baseline
1	Tree ensemble	0.255	0.204
5	Tree ensemble	0.412	0.235
10	Tree ensemble	0.350	0.220
20	HGE rule-based	0.329	0.201

The 1-, 5-, and 10-day comparisons remain statistically supported after FDR correction.

The 20-day result does not meet the conventional 5% corrected threshold.

Volatility Regression

Selected volatility models produce valid forecasts across all horizons.

However, under the registered QLIKE comparison, the selected models do not outperform the historical-variance static baseline.

This means that statistical difference alone should not be interpreted as improvement.

Economic Backtest

The primary 1-day trade-action strategy remains negative under every tested transaction-cost scenario.

At the main 5 bps cost level:

Net return:     -33.24%
Sharpe ratio:   -3.57
Max drawdown:   -35.34%

The current implementation therefore does not demonstrate economic profitability.

Overall Conclusion

The sample execution supports several engineering conclusions:

Supported

causal end-to-end pipeline execution;
leakage controls;
chronological model selection;
locked-test isolation;
direction models outperform static baselines numerically;
strongest direction evidence appears at 5- and 10-day horizons;
trade-action classification contains measurable predictive information in several horizons.

Not Supported

reliable continuous return prediction;
superior volatility prediction against the historical-variance baseline;
profitable trading performance;
live-market performance claims;
paper-grade scientific claims from the default sample dataset.

The central conclusion is therefore:

The current framework demonstrates a rigorous and reproducible forecasting research architecture, but the default execution does not demonstrate a financially exploitable trading edge.

FILE: Architecture.md
Architecture
System Philosophy

The project uses a forward-only research dependency structure.

audited data
     ↓
targets
     ↓
causal features
     ↓
purged modeling
     ↓
locked evaluation
     ↓
manuscript
     ↓
submission package
     ↓
lifecycle governance

A later phase must not silently redefine scientific choices made by an earlier locked phase.

Core Package

Main source code is located under:

src/hge_gold/

Core scientific modules include:

data

Responsible for:

source loading;
schema validation;
timestamps;
calendars;
provenance;
Phase 1 artifacts.
targets

Responsible for:

forward returns;
direction labels;
action labels;
realized variance;
target leakage audits.
features

Responsible for:

technical features;
volatility features;
Hurst features;
feature registries;
causal feature auditing.
modeling

Responsible for:

temporal splits;
purged walk-forward folds;
candidate training;
validation metrics;
model selection;
final refit;
locked predictions.
evaluation

Responsible for:

locked-test truth join;
final metrics;
static baseline comparison;
bootstrap inference;
FDR correction;
economic backtesting.
pipeline

Coordinates execution across project phases.

artifacts

Provides artifact creation and status handling.

config

Loads and validates experiment configuration.

governance

Controls manuscript/submission lifecycle states and prevents unauthorized external behavior.

api

Provides the small ASGI service.

Artifact-First Design

The project uses the filesystem as its authoritative research store.

No database is required by the locked research specification.

Outputs are written as:

JSON
CSV
Parquet
Joblib
Markdown
SHA-256 metadata
Decision Hashing

Important decisions are serialized deterministically and associated with hashes.

This makes it easier to detect accidental changes to frozen research decisions.

Artifact Status Vocabulary

Generated artifacts may use statuses such as:

CREATED
NOT_REQUIRED
DEFERRED
MISSING_REQUIRED
INVALID

This is preferable to fabricating missing results.

For example, an external journal receipt that does not exist should be represented as absent/blocked rather than generating a fake successful submission.

FILE: Installation-and-Usage.md
Installation and Usage
Requirements

Recommended environment:

Python: 3.11–3.13
uv:     0.8+
RAM:    approximately 1 GB free for the default run
Clone Repository
git clone https://github.com/leonardo0231/hurst-gated-gold-forecasting.git
cd hurst-gated-gold-forecasting
Install Dependencies
uv sync --extra dev

The committed:

uv.lock

is authoritative for reproducible dependency resolution.

Run the Complete Pipeline
uv run hge-gold run --config configs/pipeline.yaml

The default command uses local deterministic sample data.

No external market feed is automatically downloaded.

Run with Custom Data
uv run hge-gold run \
  --config configs/pipeline.yaml \
  --source-csv /absolute/path/gold.csv

Required columns:

date
open
high
low
close
volume
Start API
uv run uvicorn hge_gold.api:app \
  --host 127.0.0.1 \
  --port 8000

Test:

curl http://127.0.0.1:8000/health

and:

curl http://127.0.0.1:8000/status
Docker

Build:

docker compose build

Start:

docker compose up -d

Test:

curl http://localhost:8000/health
Configuration

Main configuration:

configs/pipeline.yaml

The configuration controls:

execution mode;
data policy;
target horizons;
transaction costs;
feature windows;
Hurst windows;
validation;
model families;
bootstrap settings;
governance permissions.

Research parameters should not be changed after examining locked-test results and then presented as if they had been pre-specified.

FILE: API.md
API

The project includes a deliberately small ASGI API.

It is designed for status inspection and data-contract validation—not trading.

Start Server
uv run uvicorn hge_gold.api:app \
  --host 127.0.0.1 \
  --port 8000
GET /health

Returns service health information and current non-live operating mode.

Example:

curl http://127.0.0.1:8000/health
GET /status

Returns information from the latest pipeline execution.

Example:

curl http://127.0.0.1:8000/status

If no execution report exists, the API reports that the pipeline has not yet executed.

POST /validate-data

Validates an in-memory OHLCV payload against the Phase 1 source contract.

Example:

curl -X POST http://127.0.0.1:8000/validate-data \
  -H "Content-Type: application/json" \
  -d '{
    "rows": [
      {
        "date": "2026-01-02",
        "open": 2000,
        "high": 2020,
        "low": 1990,
        "close": 2010,
        "volume": 1000
      }
    ]
  }'

The endpoint:

validates the payload;
does not persist it;
does not start training;
does not execute trades.
Intentionally Missing Endpoints

The API intentionally provides no endpoints for:

live order execution
broker authentication
credential storage
journal submission
model selection
automatic retraining

These omissions are part of the project safety boundary.

FILE: Testing-and-Reproducibility.md
Testing and Reproducibility
Testing Philosophy

A research pipeline must validate both software behavior and research invariants.

A green application that silently leaks target information is not scientifically valid.

The automated test suite therefore covers both conventional software behavior and financial-ML research constraints.

Pytest

Run:

uv run pytest

Full coverage execution:

uv run pytest \
  --junitxml=artifacts/test-results/pytest-junit.xml \
  --cov=hge_gold \
  --cov-report=term-missing \
  --cov-report=html:artifacts/test-results/htmlcov
Ruff
uv run ruff check .
Mypy
uv run mypy src/hge_gold
Bandit
uv run bandit \
  -q \
  -r src/hge_gold \
  -f json \
  -o artifacts/test-results/bandit.json
Dependency Audit
uv run pip-audit \
  --format json \
  --output artifacts/test-results/pip-audit.json
Research Tests

The suite checks important invariants including:

data schema validation
OHLC edge cases
target formulas
threshold conversion
target leakage
feature leakage
Hurst bounds
feature/target separation
chronological splitting
locked-test isolation
prediction probability validity
selected-model coverage
Phase 5 truth join
transaction cost accounting
artifact statuses
decision hashes
API behavior
end-to-end execution
Failure Policy

A failing test must not simply be removed or skipped to make the build appear successful.

Likewise, unavailable integrations should be reported as blocked or simulated.

The default offline project intentionally does not claim successful testing against:

real brokers
paid data vendors
journal portals
live order execution
external credentials
Reproducibility

Reproducibility is supported through:

deterministic random seed;
configuration-controlled execution;
uv.lock;
frozen model-selection artifacts;
artifact hashes;
explicit data provenance;
stored evaluation reports.

The default project seed is:

42
FILE: Artifacts-and-Outputs.md
Artifacts and Outputs

The project generates explicit artifacts at every major stage.

Processed Targets
data/processed/targets/gold_multitask_targets.parquet

Contains constructed forecasting targets.

Feature Matrix
data/processed/features/gold_feature_matrix.parquet

Contains causal model features without target columns.

Modeling Base
data/processed/modeling_base/phase3_modeling_base_gold_only.parquet

Provides the registered modeling dataset under the current target policy.

Locked Predictions
data/predictions/phase4/phase4_locked_test_predictions.parquet

Contains predictions produced before final locked truth is attached.

Selected Model Map
artifacts/metadata/phase4_selected_model_map.json

Records the frozen selected model for every task and horizon.

Final Metrics
artifacts/metadata/phase5_locked_test_metrics_report.csv

Contains final task-level locked-test metrics.

Baseline Comparison
artifacts/metadata/phase5_baseline_comparison_report.csv

Compares selected models against registered baselines.

Statistical Significance
artifacts/metadata/phase5_statistical_significance_report.csv

Contains bootstrap tests and FDR-adjusted q-values.

Trade Ledger
data/backtests/phase5/phase5_trade_ledger.parquet

Stores execution-aligned simulated trades.

Backtest Performance
data/backtests/phase5/phase5_backtest_performance_report.csv

Contains net return, Sharpe ratio, drawdown, turnover, and cost scenarios.

Manuscript
reports/phase6/manuscript/full_manuscript_draft.md

Generated evidence-controlled manuscript draft.

Submission Package
reports/phase7/submission/phase7_generic_submission_package.zip

Generic submission package.

Creation of this package does not imply that an external journal submission occurred.

Execution Report
reports/execution_report.json

Contains high-level information about the most recent pipeline run.

Artifact Metadata

Many phases additionally produce:

artifact manifests
decision JSON files
registries
SHA-256 sidecars
audit reports

These files form part of the project's audit trail rather than being disposable intermediate outputs.

FILE: Limitations.md
Limitations

The project deliberately records limitations instead of hiding them behind model metrics.

Sample Data

The default execution uses deterministic sample data.

It is suitable for:

software testing
pipeline verification
artifact verification
reproducibility testing

It is not suitable for making claims about real gold-market predictability.

Paper-Grade Data

The current default source does not provide fully verified:

exchange timestamps;
settlement data;
open interest;
contract rolls;
vendor provenance.

Therefore paper-grade readiness remains unavailable under the default run.

Gold-Only Feature Set

Current models do not use:

macroeconomic variables
interest rates
USD indices
real yields
COT positioning
cross-market relationships
safe-haven proxies
news sentiment

Some of these variables may contain relevant information about gold.

GARCH

GARCH-derived features are currently deferred.

Volatility modeling is therefore intentionally incomplete relative to what could be explored in an expanded study.

Market Non-Stationarity

Relationships discovered in historical samples may disappear when market regimes change.

This limitation applies even to statistically significant results.

Hurst Estimation

Rolling Hurst estimates may be unstable in finite samples and sensitive to estimation methodology.

Hurst should not be interpreted as a guaranteed trend/mean-reversion detector.

Return Forecasting

Current locked-test return-regression models do not improve on the historical-mean baseline.

Volatility Forecasting

Current selected models do not outperform the historical-variance baseline under the registered primary QLIKE comparison.

Trading Performance

The primary cost-aware backtest is negative under every tested cost scenario.

The project therefore provides no current evidence of a profitable trading strategy.

External Validation

The default results have not been validated using multiple independent institutional-quality market datasets.

Live Execution

No live trading infrastructure is included in the validated research scope.

FILE: Safety-and-Scope.md
Safety and Scope
Operating Modes

Permitted modes are intentionally non-live:

offline
simulation
sandbox
paper

The default configuration uses:

offline
No Live Trading

The repository does not:

connect to a live broker
send live market orders
manage production trading credentials
autonomously risk capital
No Investment Advice

Outputs are research artifacts.

Predictions, classifications, backtests, and generated reports must not be interpreted as personalized investment advice.

No Hidden External Data

The default run does not silently download or substitute undocumented data sources.

Real data must be explicitly supplied and audited.

No Automatic Research Claim Upgrade

A successful software execution cannot automatically change:

MVP evidence

into:

paper-grade evidence

Scientific readiness requires the appropriate underlying data and audits.

No Fake Submission

Phases 6–11 can prepare or govern research artifacts.

They do not fabricate:

journal receipts;
reviewer messages;
editorial decisions;
publication events.
API Boundary

The ASGI API intentionally excludes endpoints capable of:

submitting orders;
providing broker credentials;
changing selected models;
automatically retraining models;
externally submitting manuscripts.
Research Integrity

If required evidence is unavailable, the correct state is:

DEFERRED
MISSING_REQUIRED
NOT_READY

rather than pretending that the missing step succeeded.

FILE: Roadmap.md
Roadmap

This roadmap describes possible research extensions rather than guaranteed deliverables.

Stage 1 — Paper-Grade Market Data

Replace the deterministic sample fixture with audited historical gold data.

Required improvements include:

verified vendor provenance
exchange-aware timestamps
settlement information
continuous-contract documentation
roll methodology
missing-data audit
Stage 2 — Extended Volatility Modeling

Implement and validate deferred GARCH-family features.

Possible areas:

GARCH
EGARCH
GJR-GARCH
volatility regime comparison

Any new feature set should be evaluated under a new research experiment rather than retroactively modifying the current locked result.

Stage 3 — Cross-Market Research

After availability timing is audited, evaluate information such as:

USD
interest rates
real yields
equity volatility
other precious metals
Stage 4 — Macroeconomic Features

Potential expansion:

inflation
policy rates
labor-market indicators
economic surprises
monetary-policy events

Release timing must be modeled carefully to avoid look-ahead bias.

Stage 5 — Alternative Regime Detection

Compare Hurst-based regimes with alternatives such as:

volatility regimes
change-point detection
hidden-state models
trend-strength regimes
Stage 6 — Model Expansion

Potential candidates may include:

gradient boosting
specialized time-series models
probabilistic forecasting
carefully validated neural architectures
ensembles

Model complexity should only be introduced when validation evidence justifies it.

Stage 7 — External Validation

Replicate the experiment across:

different historical periods
different data vendors
different contract constructions
out-of-sample future data
Stage 8 — Economic Strategy Research

Only after forecasting evidence becomes sufficiently stable should strategy-level research consider:

position sizing
confidence thresholds
risk controls
trade filtering
portfolio constraints

These parameters must be developed without optimizing against the current locked test.

Stage 9 — Paper Trading

A future system may expose predictions to a separate paper-trading integration.

This should remain architecturally separated from the scientific training/evaluation pipeline.

Stage 10 — Publication

When paper-grade evidence exists:

select target journal
update manuscript
complete compliance checks
submit with explicit human authorization
archive external receipts
FILE: FAQ.md
Frequently Asked Questions
Is this a trading bot?

No.

The current repository is a forecasting research framework.

It does not place live orders.

Does the model predict gold prices directly?

The framework studies multiple targets rather than only future price level.

These include:

direction
return
trade action
realized volatility
Why are there four forecast horizons?

Different market effects may exist at different temporal scales.

The project therefore evaluates:

1
5
10
20

trading-day horizons separately.

What does HGE mean?

HGE refers to the project's Hurst-gated forecasting concept.

Hurst-based information is used as part of the regime representation and in dedicated rule-based candidates.

Does Hurst guarantee whether price will trend?

No.

The Hurst exponent is a statistical estimator, not a deterministic market predictor.

Why not use a random train/test split?

Because future and past financial observations are temporally related.

Random splitting can create unrealistic information sharing.

The project instead uses chronological walk-forward validation.

What is a locked test set?

It is a final period whose true outcomes are not used during feature selection, model selection, or hyperparameter development.

It provides a more credible final estimate of generalization.

Are the current results profitable?

No.

The current default cost-aware backtest is negative.

But some classification results beat the baseline. Isn't that enough?

No.

Classification skill and economic profitability are different questions.

A model can classify certain regimes better than a baseline while still losing money after execution.

Why are the results still useful?

Because the project demonstrates:

research architecture
causal feature construction
leakage control
time-series validation
locked evaluation
statistical testing
economic testing
artifact governance

Negative results are scientifically informative when the methodology is valid.

Can I supply real gold data?

Yes.

A properly structured CSV can be passed using --source-csv.

However, simply providing real prices does not automatically make the dataset paper-grade.

Data provenance and timestamp assumptions should also be audited.

Does the project use macroeconomic data?

Not in the current MVP.

Does it use GARCH?

Not currently.

GARCH features are explicitly deferred.

Can it connect to a broker?

Live broker connectivity is outside the current validated scope.

Is this financial advice?

No.

The repository is intended for software engineering and research purposes.

FILE: References.md
References

This page collects background references relevant to the statistical and methodological ideas used by the project.

Hurst Exponent and Long-Range Dependence

Hurst, H. E. (1951).
Long-Term Storage Capacity of Reservoirs.
Transactions of the American Society of Civil Engineers, 116, 770–799.

This classical work introduced the rescaled-range analysis that later became strongly associated with the Hurst exponent.

Mandelbrot, B. B., & Wallis, J. R. (1969).
Robustness of the Rescaled Range R/S in the Measurement of Noncyclic Long Run Statistical Dependence.
Water Resources Research.

This work further developed the interpretation and use of rescaled-range statistics for persistent time-series behavior.

Financial Machine Learning

López de Prado, M. (2018).
Advances in Financial Machine Learning.
Wiley.

Relevant concepts include:

leakage-aware financial ML;
purged validation;
embargo concepts;
backtest overfitting;
financial labeling.
Statistical Evaluation

Benjamini, Y., & Hochberg, Y. (1995).
Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing.
Journal of the Royal Statistical Society: Series B.

The project uses False Discovery Rate correction to control multiple statistical comparisons.

Reproducibility

The repository additionally relies on reproducible software practices including:

version-controlled configuration
locked dependencies
deterministic seeds
artifact manifests
hash-based decision tracking
explicit provenance
Project-Specific Source of Truth

For exact implementation details, the primary references are the version-controlled repository artifacts:

configs/pipeline.yaml
docs/
src/hge_gold/
artifacts/metadata/
reports/

When documentation and executable behavior differ, the specific repository version used for an experiment should be archived and reported.

FILE: Citation.md
Citation
Repository Citation

Until an associated peer-reviewed paper or DOI is available, the recommended approach is to cite the repository and the exact version or commit used in the experiment.

Suggested format:

HGE — Hurst-Gated Gold Forecasting Framework.
GitHub repository:
https://github.com/leonardo0231/hurst-gated-gold-forecasting

For reproducible academic work, also report:

repository commit SHA
experiment configuration
data-source version
execution date
target-policy ID
feature-set ID

Current policy identifiers include:

Target policy:
final_mvp_v1

Feature set:
gold_only_mvp_feature_set_v1
BibTeX Template

Replace the author information as appropriate before using this entry in a publication.

@software{hge_gold_forecasting,
  title        = {HGE: Hurst-Gated Gold Forecasting Framework},
  author       = {Repository Authors},
  year         = {2026},
  url          = {https://github.com/leonardo0231/hurst-gated-gold-forecasting},
  note         = {Audit-first multi-horizon gold forecasting research framework}
}
Future Paper Citation

If a paper associated with this project is published, this page should be updated so that the paper becomes the primary scientific citation while the repository remains the software citation.

FILE: _Sidebar.md
HGE Wiki
Start Here

[Home](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki)

[Project Overview](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Project-Overview)

[Research Methodology](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Research-Methodology)

[Research Pipeline](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Research-Pipeline)

Research

[Data Pipeline](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Data-Pipeline)

[Target Engineering](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Target-Engineering)

[Feature Engineering](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Feature-Engineering)

[Hurst Exponent](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Hurst-Exponent)

[Modeling](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Modeling)

[Validation Strategy](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Validation-Strategy)

[Evaluation](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Evaluation)

[Backtesting](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Backtesting)

[Results](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Results)

Development

[Architecture](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Architecture)

[Installation and Usage](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Installation-and-Usage)

[API](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/API)

[Testing and Reproducibility](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Testing-and-Reproducibility)

[Artifacts and Outputs](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Artifacts-and-Outputs)

Project

[Limitations](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Limitations)

[Safety and Scope](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Safety-and-Scope)

[Roadmap](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Roadmap)

[FAQ](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/FAQ)
### 
[References](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/References)

[Citation](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Citation)

[GitHub Repository](https://github.com/leonardo0231/hurst-gated-gold-forecasting)

FILE: _Footer.md

HGE — Hurst-Gated Gold Forecasting Framework

Research software for reproducible financial time-series experimentation.

[Repository](https://github.com/leonardo0231/hurst-gated-gold-forecasting) · [Home](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki) · [Results](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Results) · [Citation](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Citation)

Research use only. No live trading or investment advice