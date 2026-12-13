# SMFD_230527

Assignment 3 simulates Brownian paths and checks increment identities.

**B · Understands the approach** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Public repository](https://github.com/SriAswin2005/SMFD_230527) · Coursework · Implementation present · Static review · 2026-12-13

[main @ 4148d418b1](https://github.com/SriAswin2005/SMFD_230527/tree/4148d418b1ca599a340f62fe5a9203ccd403ff71) · 2 commits · 2025-05-25 to 2025-06-19

The notebook divides one time unit into 500 steps and accumulates Gaussian increments scaled by the square root of the step. It plots Brownian motion and five geometric Brownian paths. Subsequent experiments generate W(t) from W(s) plus an independent increment to estimate E[W(s)W(t)] = min(s,t), inspect the increment distribution and examine the martingale property.

Run the notebook in order with NumPy and Matplotlib. Record the random seed and simulation count before comparing runs. Small sample covariance alone does not prove independence. The construction supplies the independent increments. A conditional mean check should use repeated continuations from the same earlier state.


## Source guide

- [README.md](https://github.com/SriAswin2005/SMFD_230527/blob/4148d418b1ca599a340f62fe5a9203ccd403ff71/README.md)
- [Assignment notebook in the root tree](https://github.com/SriAswin2005/SMFD_230527/tree/4148d418b1ca599a340f62fe5a9203ccd403ff71)

2 of 2 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
