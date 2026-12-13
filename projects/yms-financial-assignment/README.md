# yms-financial-assignment

Predict whether a Nifty-50 constituent crosses a daily movement barrier.

**A · Little or no familiarity** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Private repository](https://github.com/SriAswin2005/yms-financial-assignment) · Application assignment · Implementation present · Static review · 2026-12-13

[main @ de67d8ee4c](https://github.com/SriAswin2005/yms-financial-assignment/tree/de67d8ee4cfefd6a93e1c0bfa20dd43d873e6ecb) · 2 commits · 2026-11-28 to 2026-11-28

predict.py takes one pre-open snapshot. prior_range scales the previous high-low spread by close and clips extremes. When volatility is absent, earlier_volatility searches strictly older snapshots. session_features constructs relative and market-level logarithms of implied volatility and range. predict_session uses fixed coefficients and a stock-specific adjustment, comparing log odds to the equivalent of a 0.58 threshold. It performs no training during inference.

The README reports 97 training and 41 randomly held-out dates. Random dates do not emulate a forward deployment. Check how constants were selected before relying on performance. test_predictions.py takes the square root of a weighted harmonic mean with 0.75 precision weight, assigning zero if either metric is zero.

Use `python predict.py --date YYYYMMDD --historical-info data/historical_info --out-dir predictions` with an available date. Expect one CSV with name and boolean prediction. The optional calendar argument is accepted but not passed into predict_session.

## Additional evidence

NOTES.md reports regularized logistic regression and two five-fold comparisons grouped by trading date in blocks of four or seven days. Reported test results on 41 dates were 61.66% precision, 22.10% recall and score 0.6526. The low recall matters even though the submission passed the grader.


## Source guide

- [NOTES.md](https://github.com/SriAswin2005/yms-financial-assignment/blob/de67d8ee4cfefd6a93e1c0bfa20dd43d873e6ecb/NOTES.md)
- [README.md](https://github.com/SriAswin2005/yms-financial-assignment/blob/de67d8ee4cfefd6a93e1c0bfa20dd43d873e6ecb/README.md)
- [evaluator/baselines.py](https://github.com/SriAswin2005/yms-financial-assignment/blob/de67d8ee4cfefd6a93e1c0bfa20dd43d873e6ecb/evaluator/baselines.py)
- [evaluator/build_dataset.py](https://github.com/SriAswin2005/yms-financial-assignment/blob/de67d8ee4cfefd6a93e1c0bfa20dd43d873e6ecb/evaluator/build_dataset.py)
- [evaluator/run_evaluation.py](https://github.com/SriAswin2005/yms-financial-assignment/blob/de67d8ee4cfefd6a93e1c0bfa20dd43d873e6ecb/evaluator/run_evaluation.py)
- [predict.py](https://github.com/SriAswin2005/yms-financial-assignment/blob/de67d8ee4cfefd6a93e1c0bfa20dd43d873e6ecb/predict.py)
- [prepare_user_historical_info.py](https://github.com/SriAswin2005/yms-financial-assignment/blob/de67d8ee4cfefd6a93e1c0bfa20dd43d873e6ecb/prepare_user_historical_info.py)
- [requirements.txt](https://github.com/SriAswin2005/yms-financial-assignment/blob/de67d8ee4cfefd6a93e1c0bfa20dd43d873e6ecb/requirements.txt)
- [test_predictions.py](https://github.com/SriAswin2005/yms-financial-assignment/blob/de67d8ee4cfefd6a93e1c0bfa20dd43d873e6ecb/test_predictions.py)

9 of 117 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
