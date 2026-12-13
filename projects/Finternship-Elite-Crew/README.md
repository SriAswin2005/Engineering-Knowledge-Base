# Finternship-Elite-Crew

Estimate restaurant item demand and suggest preparation quantities.

**B · Understands the approach** · AI-written code reported for owner work. Upstream and team code remain separate.

[Public repository](https://github.com/SriAswin2005/Finternship-Elite-Crew) · Collaborative fork · Implementation present · Static review · 2026-12-13

[main @ 55fb10f47a](https://github.com/SriAswin2005/Finternship-Elite-Crew/tree/55fb10f47a361c2f3c722f33b9ccf0f85b9661db) · 40 commits · 2026-06-18 to 2026-08-25

The fork diverged from Harsha-mandala/Finternship-Elite-Crew. GitHub compared the default branches at four commits ahead and thirty behind. The latest local history includes deployment configuration and OCR model restrictions. File presence cannot assign those changes to an individual.

## From sales to suggestions

data_pipeline cleans and loads records. The backend opens SQLite and exposes dashboard, items, sales, recommendations, weather, events and settings routers. Sales can be logged directly or extracted from PDFs with Gemini. Correct extraction errors before fitting. frontend/js separates API access, logging, trends, recommendations and settings. The docs directory also contains a web build. Check the deployed path before editing either.

FeatureBuilder constructs item and category encodings and looks backward for one-day and seven-day quantities, a seven-day median, fourteen-day mean and capped recent trend. Calendar, festival and weather context affect forecasts. Missing sales may be encoded as zero even if the restaurant was closed. Sales can also be censored by stockouts.

## Training and inference

ml_engine.train_model slices rows 80/20, fits an L1 LightGBM regressor with 80 estimators, depth 3, eight leaves, learning rate 0.08 and early stopping after 15 rounds, then measures mean absolute error. Joblib persists the estimator and its feature builder together. A positional split requires checking date ordering and whether one day spans both slices. Compare against a weekday baseline on later dates. No measured improvement is asserted.

recommender.generate_recommendations routes requests to the model with a rule fallback based on historical demand, weekday, trend and context. The API allows overrides. Store the original prediction separately from the operator’s decision when evaluating errors.

## Reproduction

Install backend/requirements.txt in an isolated Python environment. From backend use `uvicorn main:app --reload --port 8000` with a disposable SQLite copy and trusted model files. Serve frontend separately with `python -m http.server 3000` and check the API base URL. Avoid sending real bills to an OCR service during tests.

## Additional evidence

database.py also switches to PostgreSQL for a compatible configured URL. The training query orders by date ascending. Inspect the boundary date for a split across items. The last four commits change 22 files including frontend trends and mirrored docs assets. The delta includes inherited context.


The tracked model metadata reports LightGBM, 223 items, 2,500 training rows and MAE 2.958. This is a saved summary. Its data split and provenance were not independently reproduced. [Artifact](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/models/model_info.json)

## Source guide

- [.github/workflows/deploy-backend.yml](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/.github/workflows/deploy-backend.yml)
- [.github/workflows/deploy-frontend.yml](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/.github/workflows/deploy-frontend.yml)
- [README.md](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/README.md)
- [backend/database.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/database.py)
- [backend/engine/__init__.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/engine/__init__.py)
- [backend/engine/category_weather_map.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/engine/category_weather_map.py)
- [backend/engine/feature_builder.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/engine/feature_builder.py)
- [backend/engine/festival_service.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/engine/festival_service.py)
- [backend/engine/gemini_ocr.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/engine/gemini_ocr.py)
- [backend/engine/ml_engine.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/engine/ml_engine.py)
- [backend/engine/recommender.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/engine/recommender.py)
- [backend/engine/weather_rules.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/engine/weather_rules.py)
- [backend/engine/weather_service.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/engine/weather_service.py)
- [backend/main.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/main.py)
- [backend/railway.toml](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/railway.toml)
- [backend/requirements.txt](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/backend/requirements.txt)
- [check_db.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/check_db.py)
- [check_revenue.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/check_revenue.py)
- [data_pipeline/clean_data.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/data_pipeline/clean_data.py)
- [data_pipeline/load_to_db.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/data_pipeline/load_to_db.py)
- [data_pipeline/parse_pdfs.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/data_pipeline/parse_pdfs.py)
- [fix_db.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/fix_db.py)
- [frontend/js/api.js](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/frontend/js/api.js)
- [frontend/js/app.js](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/frontend/js/app.js)
- [frontend/js/config.js](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/frontend/js/config.js)
- [frontend/js/dashboard.js](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/frontend/js/dashboard.js)
- [frontend/js/log-sales.js](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/frontend/js/log-sales.js)
- [frontend/js/recommendations.js](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/frontend/js/recommendations.js)
- [frontend/js/settings.js](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/frontend/js/settings.js)
- [frontend/js/trends.js](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/frontend/js/trends.js)
- [project_outline.md](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/project_outline.md)
- [render.yaml](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/render.yaml)
- [setup_all.py](https://github.com/SriAswin2005/Finternship-Elite-Crew/blob/55fb10f47a361c2f3c722f33b9ccf0f85b9661db/setup_all.py)

43 of 65 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
