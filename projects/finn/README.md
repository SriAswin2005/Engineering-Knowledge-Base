# finn

FINN ranks financial disclosures and generates evidence-linked briefings.

**A · Little or no familiarity** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Public repository](https://github.com/SriAswin2005/finn) · Application challenge · Implementation present · Static + selected tests · 2026-12-13

[master @ 75bf392271](https://github.com/SriAswin2005/finn/tree/75bf3922715ba6ed63cafa7ed6460eabfedd407d) · 101 commits · 2026-10-28 to 2026-11-06

The ENAM challenge materials define the product. src/ingest.js coordinates provider intake. Storage separates source snapshots, research records and remote persistence. src/domain/announcements.js and results.js supply structured events. briefing.js ranks categories and computes percentage change from the previous close and relative volume against an average. Missing completed history disables alerts. Routine events have lower priority than litigation or results.

## Evidence and delivery

AI modules separate context selection, quote and number handling, refusal behavior, quotas and research jobs. The server and hosted API expose views to the PWA. Push delivery, the service worker and scheduled ingestion have separate failure modes. A stale snapshot can yield internally consistent but outdated answers. Preserve the disclosure date, price cutoff and original source when comparing generated summaries.

## Verification

Ran `node --test test/{briefing,results,quota,order-band}.test.js` in Bash with Node. All 11 selected tests passed. This exercises local logic only. Hosted storage, live feeds, scheduled delivery and provider accuracy were outside this run. Use HANDOFF.md and package.json for runtime configuration and the two challenge PDFs for acceptance criteria.


## Source guide

- [HANDOFF.md](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/HANDOFF.md)
- [README.md](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/README.md)
- [package.json](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/package.json)
- [requirements.txt](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/requirements.txt)
- [src/ai/context.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/ai/context.js)
- [src/ai/gemini.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/ai/gemini.js)
- [src/ai/models.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/ai/models.js)
- [src/ai/numbers.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/ai/numbers.js)
- [src/ai/quota.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/ai/quota.js)
- [src/ai/quotes.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/ai/quotes.js)
- [src/ai/refusal.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/ai/refusal.js)
- [src/ai/research-jobs.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/ai/research-jobs.js)
- [src/ai/workflows.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/ai/workflows.js)
- [src/domain/announcements.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/domain/announcements.js)
- [src/domain/briefing.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/domain/briefing.js)
- [src/domain/results.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/domain/results.js)
- [src/ingest.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/ingest.js)
- [src/server.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/server.js)
- [src/storage/remote-records.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/storage/remote-records.js)
- [src/storage/research-store.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/storage/research-store.js)
- [src/storage/snapshots.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/storage/snapshots.js)
- [src/storage/source-snapshot.js](https://github.com/SriAswin2005/finn/blob/75bf3922715ba6ed63cafa7ed6460eabfedd407d/src/storage/source-snapshot.js)

124 of 147 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
