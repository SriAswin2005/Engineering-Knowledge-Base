# Geopulse

Explore development indicators across regions and forecast selected series.

**B · Understands the approach** · Upstream fork. Individual changes unknown.

[Public repository](https://github.com/SriAswin2005/Geopulse) · Collaborative fork · Implementation present · Static review · 2026-12-13

[main @ ce7c70b029](https://github.com/SriAswin2005/Geopulse/tree/ce7c70b0294d8eca673bda919de9e1d9f919ae46) · 102 commits · 2025-06-25 to 2025-07-15

GitHub compared the default branch with Rahaman146/Geopulse as identical. No fork-only delta was found. Contributions already in upstream history remain possible. The mpi directory here concerns multidimensional poverty, unrelated to Haloflow message passing.

The Next.js entry in src/app/page.jsx links to poverty and development views. Python scripts clean and aggregate district and state measures. scripts/ml_all_pred.py builds forecast_series, scales features, searches estimators with time-series splits and returns predictions indexed by future years. Inspect each chart’s actual data file before assuming it uses those projections.

StandardScaler is fitted before validation folds and a fallback estimator uses in-sample MSE. Comparing that error with cross-validation errors can favor the fallback. Fit preprocessing inside each fold and reserve the same final years for every model. Start the frontend with the package dev script after dependency installation. Rebuilding data requires compatible input tables and geography keys.


## Source guide

- [README.md](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/README.md)
- [mpi/c.py](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/mpi/c.py)
- [mpi/choropleth.py](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/mpi/choropleth.py)
- [mpi/i.py](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/mpi/i.py)
- [mpi/merge.py](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/mpi/merge.py)
- [mpi/scatter.py](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/mpi/scatter.py)
- [package.json](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/package.json)
- [requirements.txt](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/requirements.txt)
- [scripts/ml_all_pred.py](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/scripts/ml_all_pred.py)
- [scripts/risk_pred_final.ipynb](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/scripts/risk_pred_final.ipynb)
- [src/ai/dev.js](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/src/ai/dev.js)
- [src/ai/dev.mjs](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/src/ai/dev.mjs)
- [src/ai/genkit.js](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/src/ai/genkit.js)
- [src/ai/genkit.mjs](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/src/ai/genkit.mjs)
- [src/app/page.jsx](https://github.com/SriAswin2005/Geopulse/blob/ce7c70b0294d8eca673bda919de9e1d9f919ae46/src/app/page.jsx)

98 of 164 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
