<html>
<body>
<!--StartFragment--><h1><span>Modeling</span></h1><h2><span>Overview</span></h2><p class="isSelectedEnd"><span>Phase 4 performs model development while maintaining complete isolation from locked-test truth.</span></p><p class="isSelectedEnd"><span>Candidate families include:</span></p><pre dir="ltr"><code dir="ltr"><span>baseline
linear_regularized
tree_ensemble
Hurst-gated rule-based candidates</span></code></pre><h2><span>Baseline Models</span></h2><p class="isSelectedEnd"><span>Baselines provide the minimum reference level that a more complex model must justify.</span></p><p class="isSelectedEnd"><span>Examples include:</span></p><ul data-spread="false"><li><span>majority-class prediction;</span></li><li><span>historical mean return;</span></li><li><span>historical variance;</span></li><li><span>flat/majority economic action.</span></li></ul><p class="isSelectedEnd"><span>A complex model is not considered useful merely because its raw metric appears reasonable. It must also be compared with an appropriate simple baseline.</span></p><h2><span>Regularized Linear Models</span></h2><p class="isSelectedEnd"><span>Linear candidates provide an interpretable middle ground between static baselines and nonlinear models.</span></p><p class="isSelectedEnd"><span>Regularization helps reduce overfitting when several correlated technical features exist.</span></p><h2><span>Tree Ensembles</span></h2><p class="isSelectedEnd"><span>Tree-based ensembles model nonlinear interactions among features.</span></p><p class="isSelectedEnd"><span>They are particularly useful when relationships depend on combinations such as:</span></p><pre dir="ltr"><code dir="ltr"><span>momentum × volatility regime
Hurst regime × recent return
drawdown × volatility</span></code></pre><p class="isSelectedEnd"><span>without requiring those interactions to be manually specified.</span></p><h2><span>Hurst-Gated Candidates</span></h2><p class="isSelectedEnd"><span>HGE rule-based models use Hurst-related regime information to alter prediction behavior.</span></p><p class="isSelectedEnd"><span>They provide a direct test of the hypothesis that persistence information can help distinguish market regimes.</span></p><h2><span>Model Selection</span></h2><p class="isSelectedEnd"><span>Model selection uses development validation only.</span></p><p class="isSelectedEnd"><span>The frozen selected-model map explicitly records:</span></p><pre dir="ltr"><code dir="ltr"><span>selection_uses_locked_test: false
immutable_after_frozen: true</span></code></pre><h2><span>Currently Selected Models</span></h2><h3><span>Direction Classification</span></h3>
Horizon | Selected Family
-- | --
1 | HGE rule-based
5 | Tree ensemble
10 | Tree ensemble
20 | Tree ensemble

<h2><span>Final Refit</span></h2><p class="isSelectedEnd"><span>After model selection is frozen, the selected candidate may be refitted using the allowed development observations.</span></p><p class="isSelectedEnd"><span>The locked test remains excluded.</span></p><h2><span>Locked Predictions</span></h2><p class="isSelectedEnd"><span>Phase 4 finally writes predictions for the locked period.</span></p><p class="isSelectedEnd"><span>The true locked targets are deliberately excluded from this artifact.</span></p><p><span>Evaluation occurs later in Phase 5.</span></p><!--EndFragment-->
</body>
</html>