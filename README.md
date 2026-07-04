# QuantInsider_SEP


Compared entropy-pooling techniques for incorporating investor views across a 10-asset portfolio. Traditional Entropy Pooling methods can induce logical errors or optimization failures when non-linear, higher-order statistical moment constraints are simultaneously applied. To resolve this, this project implemented H2 Sequential Entropy Pooling to incorporate investor views on mean, volatility, skewness, and kurtosis, enabling simultaneous satisfaction of higher-moment constraints across assets and market scenarios. The H2 heuristic partitions constraints into a structured hierarchy of Mean, Volatility, Skewness, and Kurtosis, updating the distribution sequentially by treating the posterior from each step as the prior for the next stage.

The testing evaluated a four-stage sequential pipeline:

Stage 0 (Mean): Applied an exact 10% expected return constraint on Corporate Investment Grade bonds, achieving an empirical mean of 0.100000.

Stage 1 (Volatility): Used the Stage 0 posterior as the new prior to restrict Emerging Market Equity variance to less than or equal to 0.04, achieving an empirical volatility of 0.179375.

Stage 2 (Skewness): Imposed an asymmetric target skewness less than or equal to -0.75 on Developed Market Equities, forcing a directional tail shift down to -0.324998.

Stage 3 (Kurtosis): Enforced a final fat-tail view kurtosis greater than or equal to 3.5 on Developed Market Equities, dynamically adjusting the empirical tail structure to 2.192497 to finalize the sequential chain.

Benchmarked H2 against Entropy Pooling and H1, evaluating divergence using Relative Entropy and Effective Number of Scenarios, alongside KDE-based distributional analysis and posterior diagnostics. H2 satisfied all moment constraints with a Relative Entropy of 4.391 and an Effective Number of Scenarios of 1.2%, successfully shifting parameters while preserving the prior structure. Diagnostic Kernel Density Estimation plots validated that target assets precisely met constraints while unconstrained assets smoothly absorbed global probability redistribution effects without distortions, confirming the model's high viability for robust asset allocation frameworks
