# 05 · Predictive model comparison

[Course record](README.md) · [CGS698C- @ 58424e3fda](https://github.com/SriAswin2005/CGS698C-/tree/58424e3fda0f676077cd69ddf30044eccce04ed3) · 2026-12-13 · Level B

Compare binomial models with Beta(6,6) and Beta(20,60) priors. For each held-out observation update the prior using only the other rows, evaluate the held-out probability under posterior draws, average those probabilities and then take the logarithm. Sum across folds to estimate leave-one-out expected log predictive density.

The solution reports −21.10 versus −27.22 in favor of model 1. The computed quantity differs from an average of log probabilities. The second section studies marginal likelihood and prior sensitivity. Compare reruns with a fixed Monte Carlo seed before interpreting small differences.


## Evidence

- [Assignment 5/Assignment-05.pdf](https://github.com/SriAswin2005/CGS698C-/blob/58424e3fda0f676077cd69ddf30044eccce04ed3/Assignment%205/Assignment-05.pdf)
- [Assignment 5/generate_plot.R](https://github.com/SriAswin2005/CGS698C-/blob/58424e3fda0f676077cd69ddf30044eccce04ed3/Assignment%205/generate_plot.R)
