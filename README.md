# Bayesian customer churn analysis

[Read the full analysis](https://igorkurts.github.io/bayesian-churn-lasso/) (rendered from `bayesian-churn-analysis.Rmd`).

An analysis of telecom customer churn using Bayesian logistic regression in Stan and the artificial `mlc_churn` dataset from the R `modeldata` package.

The notebook compares a baseline model, a model with LASSO priors and a reduced model. It reports posterior estimates, effective sample size, R-hat, leave-one-out cross-validation and predictive performance.

## Files

- `bayesian-churn-analysis.Rmd` — source notebook with models and diagnostics.
- `index.html` — rendered analysis for GitHub Pages.
- `LICENSE` — MIT license.

## Reproducing the notebook

Use R and RStudio or the `rmarkdown` package, with `rstan`, `modeldata`, `ggplot2`, `heatmaply`, `loo` and `bayesplot` installed. Rendering runs the Stan models and requires a working Stan compiler toolchain.
