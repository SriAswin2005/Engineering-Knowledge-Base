# campusfest-growth-center

Analyze a festival attendance funnel and simulate growth interventions.

**A · Little or no familiarity** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Public repository](https://github.com/SriAswin2005/campusfest-growth-center) · Application assignment · Implementation present · Static review · 2026-12-13

[main @ 14a8372ecb](https://github.com/SriAswin2005/campusfest-growth-center/tree/14a8372ecb1e0930a56f0812b17b74a99df9a007) · 4 commits · 2026-11-30 to 2026-11-30

The RISA Labs assignment is identified in the README and strategy slides. server/importer.js handles workbook intake. analytics.js computes channel and funnel views. planner.js separates strategyModel from simulate, which estimates identified leads, registrations and visitors under changed spending and conversion settings. recommend.js tests a snapshot against thresholds. The agent directory separates calculations and tool calls from provider and offline responses.

A high registration rate can coexist with poor attendance. Compare cost per visitor and show rate against the same date cutoff. A simulated uplift relies on the response curve and conversion assumptions. It does not establish a causal gain. Check zero spend and channels with no visitors before ranking.

Use Node with `npm install`, `npm test` and `npm start`. The separate Python reference check expects the original workbook. Use synthetic attendees for demonstrations. The slide deck is a proposal, with no independent campaign outcome verified.


## Source guide

- [CODEX_HANDOFF.md](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/CODEX_HANDOFF.md)
- [Dockerfile](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/Dockerfile)
- [README.md](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/README.md)
- [package.json](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/package.json)
- [public/app.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/public/app.js)
- [scripts/build-seed.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/scripts/build-seed.js)
- [scripts/build-worker.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/scripts/build-worker.js)
- [scripts/reference_check.py](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/scripts/reference_check.py)
- [scripts/render-slides.py](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/scripts/render-slides.py)
- [scripts/smoke.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/scripts/smoke.js)
- [server/agent/agent.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/agent/agent.js)
- [server/agent/calc.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/agent/calc.js)
- [server/agent/llm.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/agent/llm.js)
- [server/agent/offline.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/agent/offline.js)
- [server/agent/tools.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/agent/tools.js)
- [server/analytics.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/analytics.js)
- [server/cloudflare/sqlite-store.mjs](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/cloudflare/sqlite-store.mjs)
- [server/cloudflare/worker.mjs](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/cloudflare/worker.mjs)
- [server/cloudflare/workers-ai.mjs](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/cloudflare/workers-ai.mjs)
- [server/importer.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/importer.js)
- [server/index.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/index.js)
- [server/planner.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/planner.js)
- [server/query.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/query.js)
- [server/recommend.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/recommend.js)
- [server/repo.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/repo.js)
- [server/store.js](https://github.com/SriAswin2005/campusfest-growth-center/blob/14a8372ecb1e0930a56f0812b17b74a99df9a007/server/store.js)

32 of 44 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
