# Ledger-Audit-App

Reconstruct handwritten bills, preserve source pages and flag inconsistent totals.

**B · Understands the approach** · Owner directed the bill workflow and design. AI wrote the code.

[Public repository](https://github.com/SriAswin2005/Ledger-Audit-App) · Internship project · Implementation present · Static review · 2026-12-13

[main @ d991e1dcbb](https://github.com/SriAswin2005/Ledger-Audit-App/tree/d991e1dcbb5f789623acad4f35f3e705c0fbf742) · 2 commits · 2026-06-23 to 2026-11-27

The owner describes an internship problem involving handwritten carbon copies without reliable printed tables. A line item can appear below an earlier subtotal. The practical goal is to reconstruct rows and decide which totals belong together. The audited package identifies itself as Ledger AI 5.3.0. The separately discussed offline OCR plus semantic-model experiment has no verified implementation in this snapshot.

## Process boundaries

main.js creates the Electron window with context isolation and Node integration disabled. preload.js bridges renderer actions to registered IPC handlers. Renderer modules manage the camera, queue, workspace, review and export. The main process controls filesystem operations, provider access and configuration. Local persistence does not make inference offline.

## From a file to a bill

1. ipc-audit.js validates input through validation/preflight.js. File signatures and PDF page checks catch some invalid inputs before model calls.
2. The PDF path copies up to 25 pages into a batch. ApiManager derives a stable key from the original source and a batch label because saving the same PDF again may change embedded timestamps. A cache hit returns previously stored text.
3. On a miss the Gemini provider checks model and key availability and quota. The provider distinguishes throttling and quota failures. Exhaustion can stop the job. QuotaTracker uses Pacific calendar dates, which can differ from the user’s local day.
4. Parsed bills are associated with source pages. An absent or out-of-range page index defaults to the first page of the batch. This makes source-page review particularly important for uncertain extractions.
5. mergeMultiPageBills sorts numerically and tests adjacent numbers. A continuation requires brought-forward value, an increment of one, and no new vendor or date. A conflicting carried-forward amount can stop the chain. A previous balance on a new vendor-dated bill must stay standalone.

## Reconciliation and limits

renderer-audit.js compares the page total with both the sum of item totals and that sum adjusted for brought-forward value and discount. Both absolute differences must exceed 2.0 to trigger this particular anomaly check. For example, a sum of 500 plus 50 brought forward less 10 discount agrees with a page total of 540. A wrong quantity and wrong unit price can still balance. Reconciliation does not measure field accuracy.

## Operation

Use a compatible Node environment, `npm install` and `npm start`. Windows packaging scripts target portable and installer builds. Configure a test provider in the app. Protect the JSON settings, response cache, temporary PDFs and exports. No keys or bill data are retained here. Test with synthetic duplicate scans, a multi-page chain, a new bill carrying an old balance and a page with competing subtotals. No live API call or accuracy benchmark was run.

## Additional evidence

The v5.3.0 tag resolves to the audited HEAD. Preflight defines a 20 MiB file ceiling. Retest cached extractions after changing prompts or models because unchanged source bytes alone do not imply identical extraction semantics.


## Source guide

- [CODEBASE_MAP.md](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/CODEBASE_MAP.md)
- [CODEBASE_MAP.pdf](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/CODEBASE_MAP.pdf)
- [PROJECT_DOCUMENTATION.md](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/PROJECT_DOCUMENTATION.md)
- [README.md](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/README.md)
- [USER_GUIDE.md](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/USER_GUIDE.md)
- [main.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/main.js)
- [make-icon.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/make-icon.js)
- [package.json](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/package.json)
- [preload.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/preload.js)
- [renderer/renderer-analytics.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/renderer/renderer-analytics.js)
- [renderer/renderer-audit.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/renderer/renderer-audit.js)
- [renderer/renderer-camera.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/renderer/renderer-camera.js)
- [renderer/renderer-devmodal.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/renderer/renderer-devmodal.js)
- [renderer/renderer-export.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/renderer/renderer-export.js)
- [renderer/renderer-init.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/renderer/renderer-init.js)
- [renderer/renderer-queue.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/renderer/renderer-queue.js)
- [renderer/renderer-settings.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/renderer/renderer-settings.js)
- [renderer/renderer-state.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/renderer/renderer-state.js)
- [renderer/renderer-status.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/renderer/renderer-status.js)
- [renderer/renderer-utils.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/renderer/renderer-utils.js)
- [renderer/renderer-workspace.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/renderer/renderer-workspace.js)
- [src/api-manager.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/api-manager.js)
- [src/config-manager.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/config-manager.js)
- [src/ipc/ipc-audit.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/ipc/ipc-audit.js)
- [src/ipc/ipc-bills.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/ipc/ipc-bills.js)
- [src/ipc/ipc-config.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/ipc/ipc-config.js)
- [src/ipc/ipc-file-ops.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/ipc/ipc-file-ops.js)
- [src/providers/base-provider.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/providers/base-provider.js)
- [src/providers/gemini-provider.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/providers/gemini-provider.js)
- [src/quota-tracker.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/quota-tracker.js)
- [src/resilience/backoff.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/resilience/backoff.js)
- [src/resilience/cache.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/resilience/cache.js)
- [src/update-checker.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/update-checker.js)
- [src/utils/folder-migrate.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/utils/folder-migrate.js)
- [src/utils/json-utils.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/utils/json-utils.js)
- [src/validation/preflight.js](https://github.com/SriAswin2005/Ledger-Audit-App/blob/d991e1dcbb5f789623acad4f35f3e705c0fbf742/src/validation/preflight.js)

37 of 42 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
