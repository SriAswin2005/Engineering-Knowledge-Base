# zamp-invoice-processor

Invoice Desk turns PDFs into reviewable accounts-payable decisions.

**A · Little or no familiarity** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Private repository](https://github.com/SriAswin2005/zamp-invoice-processor) · Application assignment · Implementation present · Static review · 2026-12-13

[main @ 6983c8eb35](https://github.com/SriAswin2005/zamp-invoice-processor/tree/6983c8eb35f3d0b6416284c88ed00f038f8d05f0) · 25 commits · 2026-11-19 to 2026-11-23

Related records include [zamp-ps1-keepwarm](../zamp-ps1-keepwarm/README.md). See the [relationship assessment](../../PROJECT_RELATIONSHIPS.md).

backend/main.py accepts runs, exposes status and sample routes and serves health information. pipeline.process orchestrates extraction, normalization, deterministic checks, persistence and email draft generation. extract.py handles PDF text and model-assisted reading. store.py separates run data and workspace-specific tables. The frontend reads results through its API module.

## Decision logic

rules.py represents checks with a rule ID, status, explanation and optional failure outcome. It checks document type, required fields and confidence, reconciles arithmetic, matches vendors, resolves purchase orders, checks remaining amounts and detects duplicates. The most severe failing outcome determines the decision. A high-confidence extraction can still fail a business rule. Incorrectly read identifiers can also change which vendor or order is matched.

## Reproduction

Install requirements.txt and use `python tests/run_all_samples.py` with the documented sample resources. The README describes 14 synthetic documents. Separate tests cover dates, master data, decisions, workspaces and mocked Gemini. From frontend use `npm ci` then `npm run dev` with the backend on port 8000. Check that repeated processing excludes the current run from duplicate and balance checks. No live provider or hosted deployment verified.

## Additional evidence

The README and corpus reports distinguish offline rule tests from live-model development runs. All 33 scored offline cases were held or rejected, so zero unsafe approvals there says little about approval quality. The Gemini development evaluation recorded two dangerous approvals among 20 documents. The README associates both with ambiguous dates and describes a subsequent manual date-choice step. A post-change error rate is unknown.


The development report scores 12 of 20 invoice dates and 14 of 20 totals as correct. Keep these field-level denominators separate from final decision accuracy. [Artifact](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/corpus/reports/tier2_dev_report.md)

## Source guide

- [README.md](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/README.md)
- [backend/emailgen.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/backend/emailgen.py)
- [backend/extract.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/backend/extract.py)
- [backend/main.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/backend/main.py)
- [backend/normalize.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/backend/normalize.py)
- [backend/pipeline.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/backend/pipeline.py)
- [backend/rules.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/backend/rules.py)
- [backend/settings.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/backend/settings.py)
- [backend/store.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/backend/store.py)
- [corpus/REPORT.md](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/corpus/REPORT.md)
- [corpus/SOURCES.md](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/corpus/SOURCES.md)
- [corpus/reports/tier0_report.md](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/corpus/reports/tier0_report.md)
- [corpus/reports/tier1_report.md](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/corpus/reports/tier1_report.md)
- [corpus/reports/tier2_dev_report.md](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/corpus/reports/tier2_dev_report.md)
- [deploy/README.md](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/deploy/README.md)
- [deploy/keepwarm/.github/workflows/keepwarm.yml](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/deploy/keepwarm/.github/workflows/keepwarm.yml)
- [deploy/keepwarm/README.md](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/deploy/keepwarm/README.md)
- [frontend/src/App.jsx](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/frontend/src/App.jsx)
- [frontend/src/RunDetail.jsx](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/frontend/src/RunDetail.jsx)
- [frontend/src/api.js](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/frontend/src/api.js)
- [frontend/src/common.jsx](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/frontend/src/common.jsx)
- [frontend/src/main.jsx](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/frontend/src/main.jsx)
- [frontend/src/pages/Demo.jsx](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/frontend/src/pages/Demo.jsx)
- [frontend/src/pages/History.jsx](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/frontend/src/pages/History.jsx)
- [frontend/src/pages/Process.jsx](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/frontend/src/pages/Process.jsx)
- [frontend/src/pages/Review.jsx](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/frontend/src/pages/Review.jsx)
- [frontend/src/pages/RunList.jsx](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/frontend/src/pages/RunList.jsx)
- [frontend/src/pages/Setup.jsx](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/frontend/src/pages/Setup.jsx)
- [frontend/vite.config.js](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/frontend/vite.config.js)
- [harness/README.md](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/harness/README.md)
- [harness/common.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/harness/common.py)
- [harness/env.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/harness/env.py)
- [harness/run.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/harness/run.py)
- [harness/tier0.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/harness/tier0.py)
- [harness/tier1.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/harness/tier1.py)
- [harness/tier2.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/harness/tier2.py)
- [requirements.txt](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/requirements.txt)
- [tools/export_gemini_readings.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/tools/export_gemini_readings.py)
- [tools/gemini_probe.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/tools/gemini_probe.py)
- [tools/make_samples.py](https://github.com/SriAswin2005/zamp-invoice-processor/blob/6983c8eb35f3d0b6416284c88ed00f038f8d05f0/tools/make_samples.py)

51 of 119 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
