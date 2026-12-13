# Fake-News-Detection-PPOC-

Compare text representations and classify news through a Flask form.

**B · Understands the approach** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Public repository](https://github.com/SriAswin2005/Fake-News-Detection-PPOC-) · ML experiment · Implementation present · Static review · 2026-12-13

[main @ d8dab8f1c7](https://github.com/SriAswin2005/Fake-News-Detection-PPOC-/tree/d8dab8f1c7ef3244b6c28a5c69805527dd3a94ca) · 2 commits · 2025-07-06 to 2025-07-06

FakeNews/fakenewsdet.ipynb compares TF-IDF with a 5,000-feature limit and Word2Vec-based representations using classifiers including logistic regression and SVM. The deployed path in app.py loads a pickled vectorizer and estimator, transforms a one-element text batch and records predictions in session state. The model type cannot be established from a pickle filename. Advanced neural alternatives mentioned in notebook prose are not evidence of deployment.

From FakeNews install requirements.txt, replace the embedded Flask session secret and use trusted matching artifacts before `python app.py`. Avoid loading unknown pickles. Check duplicate stories across splits and evaluate on later events. A text label is a model prediction and provides no independent fact verification.

## Additional evidence

The notebook reports ROC AUC 0.86 for the linear SVM on TF-IDF and 0.75 for the corresponding Word2Vec approach. These numbers describe an experiment. The serving artifact was not deserialized.


## Source guide

- [Doc_ Fake Disaster News Detection.pdf](https://github.com/SriAswin2005/Fake-News-Detection-PPOC-/blob/d8dab8f1c7ef3244b6c28a5c69805527dd3a94ca/Doc_%20Fake%20Disaster%20News%20Detection.pdf)
- [FakeNews/app.py](https://github.com/SriAswin2005/Fake-News-Detection-PPOC-/blob/d8dab8f1c7ef3244b6c28a5c69805527dd3a94ca/FakeNews/app.py)
- [FakeNews/fakenewsdet.ipynb](https://github.com/SriAswin2005/Fake-News-Detection-PPOC-/blob/d8dab8f1c7ef3244b6c28a5c69805527dd3a94ca/FakeNews/fakenewsdet.ipynb)
- [FakeNews/requirements.txt](https://github.com/SriAswin2005/Fake-News-Detection-PPOC-/blob/d8dab8f1c7ef3244b6c28a5c69805527dd3a94ca/FakeNews/requirements.txt)
- [FakeNews/test_predict.py](https://github.com/SriAswin2005/Fake-News-Detection-PPOC-/blob/d8dab8f1c7ef3244b6c28a5c69805527dd3a94ca/FakeNews/test_predict.py)
- [README.md](https://github.com/SriAswin2005/Fake-News-Detection-PPOC-/blob/d8dab8f1c7ef3244b6c28a5c69805527dd3a94ca/README.md)

7 of 14 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
