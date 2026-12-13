# haq

Haq routes multilingual legal questions through retrieval, drafting and checks.

**B · Understands the approach** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Public repository](https://github.com/SriAswin2005/haq) · AI application · Implementation present · Static review · 2026-12-13

[main @ ca0b629bd1](https://github.com/SriAswin2005/haq/tree/ca0b629bd18829e74f35cdfb8a88724b2d038e3e) · 21 commits · 2026-11-05 to 2026-11-08

app/pipeline.py exposes handle_turn. Session carries language, mode, case facts and conversation history. TurnResult separates reply text, category, action and citations. The router, guards, guidance and drafts modules handle different responsibilities. Do not treat a remembered case fact as authority for a legal statement.

## Retrieval and verification

retrieval.py validates chunks and caches embeddings by ID and text hash. Changed text requires re-embedding. Normalized vectors support cosine similarity and the BM25 index adds lexical matching. Filtering and confidence gates limit eligible evidence. Exact numbers and names benefit from lexical search while paraphrases may need semantic retrieval. A changed embedding model requires a compatible cache.

verifier.py normalizes evidence and scans patterns and numbers against the case and retrieved chunks. String agreement cannot establish that a passage applies to a particular jurisdiction or that a rule remains current. Inspect conflict and guidance tests before trusting a generated citation. No legal accuracy claim follows from these checks.

Install requirements.txt, then run `python -m app.serve --mock` or `python -m app.selfcheck_server` for offline work. Live retrieval, speech and web calls require separate configuration. Use invented cases in test logs.


## Source guide

- [README.md](https://github.com/SriAswin2005/haq/blob/ca0b629bd18829e74f35cdfb8a88724b2d038e3e/README.md)
- [app/drafts.py](https://github.com/SriAswin2005/haq/blob/ca0b629bd18829e74f35cdfb8a88724b2d038e3e/app/drafts.py)
- [app/guards.py](https://github.com/SriAswin2005/haq/blob/ca0b629bd18829e74f35cdfb8a88724b2d038e3e/app/guards.py)
- [app/guidance.py](https://github.com/SriAswin2005/haq/blob/ca0b629bd18829e74f35cdfb8a88724b2d038e3e/app/guidance.py)
- [app/pipeline.py](https://github.com/SriAswin2005/haq/blob/ca0b629bd18829e74f35cdfb8a88724b2d038e3e/app/pipeline.py)
- [app/retrieval.py](https://github.com/SriAswin2005/haq/blob/ca0b629bd18829e74f35cdfb8a88724b2d038e3e/app/retrieval.py)
- [app/router.py](https://github.com/SriAswin2005/haq/blob/ca0b629bd18829e74f35cdfb8a88724b2d038e3e/app/router.py)
- [app/verifier.py](https://github.com/SriAswin2005/haq/blob/ca0b629bd18829e74f35cdfb8a88724b2d038e3e/app/verifier.py)
- [config.yaml](https://github.com/SriAswin2005/haq/blob/ca0b629bd18829e74f35cdfb8a88724b2d038e3e/config.yaml)
- [requirements.txt](https://github.com/SriAswin2005/haq/blob/ca0b629bd18829e74f35cdfb8a88724b2d038e3e/requirements.txt)

132 of 546 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
