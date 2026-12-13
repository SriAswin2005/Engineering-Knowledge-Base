# Model 2 · Rational response

[Course record](README.md) · [Non-Linear-Regression @ 530ce58403](https://github.com/SriAswin2005/Non-Linear-Regression/tree/530ce584030f726ebe94a8ee99d44f0b9baca21c) · 2026-12-13 · Level B

For (a₀+a₁t)/(b₀+b₁t), fixing the denominator makes the two numerator coefficients a linear least-squares problem. fit_varpro minimizes the resulting residual sum of squares over denominator coefficients using L-BFGS-B. The notebook also contains a direct curve_fit path. Near-zero denominators are unstable and scaling numerator and denominator together leaves the ratio unchanged. Reported AIC −156.06, BIC −147.69, RSS 3.8961.


## Evidence

- [notebooks/model_2.ipynb](https://github.com/SriAswin2005/Non-Linear-Regression/blob/530ce584030f726ebe94a8ee99d44f0b9baca21c/notebooks/model_2.ipynb)
- [report/project_report_2025.pdf](https://github.com/SriAswin2005/Non-Linear-Regression/blob/530ce584030f726ebe94a8ee99d44f0b9baca21c/report/project_report_2025.pdf)
