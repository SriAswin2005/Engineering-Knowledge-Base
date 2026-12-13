# Project relationships and cleanup decisions

## Traffic signs


Record | Classification contract | Distinguishing behavior
--- | --- | ---
[ACA_Project_Initial](projects/ACA_Project_Initial/README.md) | TSRD, 64×64, 58 labels | Per-crop inference and demo paths
[ACA_Project](projects/ACA_Project/README.md) | GTSRB, 32×32, 43 labels | Custom CNN, IoU-based joint evaluation
[D2D-ENet-version](projects/D2D-ENet-version/README.md) | GTSRB notebook, 224×224 | EfficientNetB0, batched inference and simulated fallback

Verified shared task, distinct architectures and incompatible input contracts. Direct ancestry is unknown. Keep snapshots separate during [migration review](maintenance/VISION_MIGRATION.md). Moving the private variants into a public repository would expose their history.

## Forks

[Finternship-Elite-Crew](projects/Finternship-Elite-Crew/README.md) diverges from [upstream](https://github.com/Harsha-mandala/Finternship-Elite-Crew) by four ahead and thirty behind at review. Keep both histories. [Geopulse](projects/Geopulse/README.md) matched [upstream](https://github.com/Rahaman146/Geopulse) at comparison time. A matching upstream branch does not make two repositories under this account duplicates.

## Other relationships

- [Flight-Dynamics](projects/Flight-Dynamics/README.md) · [Flight-Dynamics-Engine](projects/Flight-Dynamics-Engine/README.md) — only the engine has commits. There is no alternate source branch to import.
- [EasyNotes](projects/EasyNotes/README.md) · [EasyNotes-Project](projects/EasyNotes-Project/README.md) — one design note and an empty repository. An implementation relationship is unknown.
- [Library-Management-System](projects/Library-Management-System/README.md) · [Library-Managment-system](projects/Library-Managment-system/README.md) — one Python implementation and one title. Similar names alone do not justify merging history.
- [zamp-invoice-processor](projects/zamp-invoice-processor/README.md) · [zamp-ps1-keepwarm](projects/zamp-ps1-keepwarm/README.md) — companion operations workflow and application. The schedule was disabled on 2026-12-13. The workflow can still be dispatched manually.
- [Ledger-Audit-App](projects/Ledger-Audit-App/README.md) · [outcome-extractor](projects/outcome-extractor/README.md) · [zamp-invoice-processor](projects/zamp-invoice-processor/README.md) — related document-processing problems with different contracts. Desktop bill reconciliation, asynchronous field extraction and accounts-payable decisions have distinct outputs. Code lineage is unverified.

The original comparison predates cleanup. See [retired records](inventory/retired.json) for deleted placeholders. No code-bearing repositories were merged or deleted. Preserve unique content and check access, forks, workflows and history before any cleanup.
