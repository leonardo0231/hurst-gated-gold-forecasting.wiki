<html>
<body>
<!--StartFragment--><h1><span>HGE — Hurst-Gated Gold Forecasting Framework</span></h1><p class="isSelectedEnd"><span>Welcome to the documentation for </span><strong><span>HGE — Hurst-Gated Gold Forecasting Framework</span></strong><span>, an audit-first machine-learning research framework for studying multi-horizon forecasting of gold-market behavior.</span></p><p class="isSelectedEnd"><span>The project investigates whether causal information extracted from historical gold OHLCV data—including technical, volatility, and Hurst-exponent features—can provide statistically meaningful information about future market direction, returns, trading actions, and volatility.</span></p><p class="isSelectedEnd"><span>The framework is intentionally designed around </span><strong><span>research reproducibility, temporal causality, leakage prevention, locked evaluation, and explicit separation between statistical performance and economic usefulness</span></strong><span>.</span></p><blockquote><p class="isSelectedEnd"><strong><span>Important:</span></strong><span> The default repository execution uses deterministic sample data for software verification. It is not paper-grade market evidence and must not be interpreted as an investment or trading system.</span></p></blockquote><h2><span>Main Research Tasks</span></h2><p class="isSelectedEnd"><span>The framework evaluates four prediction tasks:</span></p>
Task | Description
-- | --
Direction Classification | Predict upward, neutral, or downward future price direction
Return Regression | Predict future log return
Trade Action Classification | Predict long, flat, or short economic action
Volatility Regression | Predict future realized variance/volatility

<p class="isSelectedEnd"><span>All tasks are evaluated over four forecast horizons:</span></p><ul data-spread="false"><li><span>1 trading day</span></li><li><span>5 trading days</span></li><li><span>10 trading days</span></li><li><span>20 trading days</span></li></ul><h2><span>Core Design Principles</span></h2><p class="isSelectedEnd"><span>The project follows several strict principles:</span></p><p class="isSelectedEnd"><strong><span>Causal features</span></strong><br><span>Every feature available at time </span><code dir="ltr"><span>t</span></code><span> must be computable using only information available at or before </span><code dir="ltr"><span>t</span></code><span>.</span></p><p class="isSelectedEnd"><strong><span>Chronological validation</span></strong><br><span>Random train/test splitting is prohibited. Development uses purged walk-forward validation.</span></p><p class="isSelectedEnd"><strong><span>Locked test set</span></strong><br><span>The final chronological test block is isolated from model selection and inspected only during final evaluation.</span></p><p class="isSelectedEnd"><strong><span>Auditability</span></strong><br><span>Decisions, artifacts, configurations, model selections, and scientific claims are explicitly recorded.</span></p><p class="isSelectedEnd"><strong><span>Economic realism</span></strong><br><span>Predictive performance is evaluated separately from trading performance, including transaction costs and slippage.</span></p><p class="isSelectedEnd"><strong><span>Safety-first execution</span></strong><br><span>The default project never connects to a broker, sends live orders, stores trading credentials, or performs external journal submissions.</span></p><h2><span>High-Level Pipeline</span></h2><pre dir="ltr"><code dir="ltr"><span>Research Protocol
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
Submission &amp; Research Governance</span></code></pre><h2><span>Documentation</span></h2><p class="isSelectedEnd"><span>Start with:</span></p><ul data-spread="false"><li><a href="Project-Overview"><span>Project Overview</span></a></li><li><a href="Research-Methodology"><span>Research Methodology</span></a></li><li><a href="Research-Pipeline"><span>Research Pipeline</span></a></li><li><a href="Results"><span>Results</span></a></li></ul><p class="isSelectedEnd"><span>Technical documentation:</span></p><ul data-spread="false"><li><a href="Data-Pipeline"><span>Data Pipeline</span></a></li><li><a href="Target-Engineering"><span>Target Engineering</span></a></li><li><a href="Feature-Engineering"><span>Feature Engineering</span></a></li><li><a href="Hurst-Exponent"><span>Hurst Exponent</span></a></li><li><a href="Modeling"><span>Modeling</span></a></li><li><a href="Validation-Strategy"><span>Validation Strategy</span></a></li><li><a href="Evaluation"><span>Evaluation</span></a></li><li><a href="Backtesting"><span>Backtesting</span></a></li><li><a href="Architecture"><span>Architecture</span></a></li></ul><p class="isSelectedEnd"><span>Developer documentation:</span></p><ul data-spread="false"><li><a href="Installation-and-Usage"><span>Installation and Usage</span></a></li><li><a href="API"><span>API</span></a></li><li><a href="Testing-and-Reproducibility"><span>Testing and Reproducibility</span></a></li><li><a href="Artifacts-and-Outputs"><span>Artifacts and Outputs</span></a></li></ul><p class="isSelectedEnd"><span>Project governance:</span></p><ul data-spread="false"><li><a href="Limitations"><span>Limitations</span></a></li><li><a href="Safety-and-Scope"><span>Safety and Scope</span></a></li><li><a href="Roadmap"><span>Roadmap</span></a></li><li><a href="FAQ"><span>FAQ</span></a></li><li><a href="References"><span>References</span></a></li><li><a href="Citation"><span>Citation</span></a></li></ul><!--EndFragment-->
</body>
</html>HGE — Hurst-Gated Gold Forecasting Framework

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

[Project Overview](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Project-Overview)
[Research Methodology](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Research-Methodology)
[Research Pipeline](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Research-Pipeline)
[Results](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Results)

Technical documentation:

[Data Pipeline](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Data-Pipeline)
[Target Engineering](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Target-Engineering)
[Feature Engineering](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Feature-Engineering)
[Hurst Exponent](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Hurst-Exponent)
[Modeling](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Modeling)
[Validation Strategy](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Validation-Strategy)
[Evaluation](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Evaluation)
[Backtesting](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Backtesting)
[Architecture](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Architecture)

Developer documentation:

[Installation and Usage](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Installation-and-Usage)
[API](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/API)
[Testing and Reproducibility](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Testing-and-Reproducibility)
[Artifacts and Outputs](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Artifacts-and-Outputs)

Project governance:

[Limitations](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Limitations)
[Safety and Scope](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Safety-and-Scope)
[Roadmap](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Roadmap)
[FAQ](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/FAQ)
[References](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/References)
[Citation](https://github.com/leonardo0231/hurst-gated-gold-forecasting/wiki/Home/Citation)