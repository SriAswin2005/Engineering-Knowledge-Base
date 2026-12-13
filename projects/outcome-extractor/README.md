# outcome-extractor

Extract schema-defined fields and tables from heterogeneous documents.

**A · Little or no familiarity** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Private repository](https://github.com/SriAswin2005/outcome-extractor) · Application assignment · Implementation present · Static review · 2026-12-13

[main @ 24d991d49e](https://github.com/SriAswin2005/outcome-extractor/tree/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434) · 22 commits · 2026-11-07 to 2026-11-08

The reported software developer assignment accepts PDF, DOCX, XLSX and CSV inputs. app/api.py receives jobs. JobRepo combines a file digest with a canonical schema hash for idempotency and uses organization-scoped reads. PostgreSQL migrations and psycopg pooling support persistence. Workers claim leases, heartbeat, record stages, complete results or defer retries. A worker that loses a lease must not publish stale completion.

## Extraction contract

run_pipeline parses the document, uses OCR where needed and plans fields before routing scalar and tabular extraction. Grounding compares candidate values with document evidence. Contract checks separate missing information from unusable output. SUCCESS can legitimately include nulls. PARTIAL preserves useful output when a page, window or table chunk failed. FAILED indicates no usable result. Transient provider errors follow the worker retry path. Webhook delivery has its own state.

## Reproduction and checks

Use `docker compose up --build` with isolated settings. The source describes an API and multiple workers. For disposable integration tests use `docker compose -f docker-compose.test.yml run --rm tests`. The fake provider and load-test scripts allow concurrency checks without shipping real documents. Verify retry idempotency, spend reservation release, table ordering and isolation between organizations. No provider or crash-test result was reproduced.

## Additional evidence

The README reports 74 tests and a simulated gateway with injected latency and 429/502 responses. Reported throughput at one, three and six workers was 7.3, 20.4 and 24.0 documents/minute respectively. Job counts differ and the gateway is synthetic. These figures do not measure extraction fidelity.


## Source guide

- [.github/workflows/tests.yml](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/.github/workflows/tests.yml)
- [DESIGN.md](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/DESIGN.md)
- [Dockerfile](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/Dockerfile)
- [README.md](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/README.md)
- [app/__init__.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/__init__.py)
- [app/api.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/api.py)
- [app/config.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/config.py)
- [app/db.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/db.py)
- [app/errors.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/errors.py)
- [app/extraction/fields.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/extraction/fields.py)
- [app/extraction/grounding.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/extraction/grounding.py)
- [app/extraction/normalize.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/extraction/normalize.py)
- [app/extraction/ocr.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/extraction/ocr.py)
- [app/extraction/prompts.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/extraction/prompts.py)
- [app/extraction/results.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/extraction/results.py)
- [app/extraction/single.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/extraction/single.py)
- [app/extraction/table.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/extraction/table.py)
- [app/filetypes.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/filetypes.py)
- [app/jobs.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/jobs.py)
- [app/llm.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/llm.py)
- [app/logs.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/logs.py)
- [app/migrations/001_init.sql](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/migrations/001_init.sql)
- [app/migrations/002_llm_spend.sql](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/migrations/002_llm_spend.sql)
- [app/migrations/003_spend_reservations.sql](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/migrations/003_spend_reservations.sql)
- [app/migrations/004_field_order.sql](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/migrations/004_field_order.sql)
- [app/parsing/__init__.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/parsing/__init__.py)
- [app/parsing/docx_parser.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/parsing/docx_parser.py)
- [app/parsing/model.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/parsing/model.py)
- [app/parsing/pdf.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/parsing/pdf.py)
- [app/parsing/sheets.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/parsing/sheets.py)
- [app/pipeline.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/pipeline.py)
- [app/schema.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/schema.py)
- [app/validation.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/validation.py)
- [app/webhook.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/webhook.py)
- [app/worker.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/app/worker.py)
- [docker-compose.test.yml](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/docker-compose.test.yml)
- [docker-compose.yml](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/docker-compose.yml)
- [requirements.txt](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/requirements.txt)
- [scripts/fake_llm.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/scripts/fake_llm.py)
- [scripts/load_test.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/scripts/load_test.py)
- [scripts/run_samples.py](https://github.com/SriAswin2005/outcome-extractor/blob/24d991d49e0c6e61a75cf7ec5c79f3782f5b9434/scripts/run_samples.py)

48 of 62 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
