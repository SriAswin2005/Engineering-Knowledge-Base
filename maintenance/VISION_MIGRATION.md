# Data to Detect · consolidation proposal

No migration has been executed. Three codebases address the same task. The owner does not recall which one was preferred. A flag in a README cannot settle that question.

| Snapshot | Startup directory and endpoint | Model contract | Check first |
| --- | --- | --- | --- |
| [ACA_Project](../projects/ACA_Project/README.md) | Root, flask_app/app.py, POST /predict | 32×32, GTSRB, 43 outputs | Keras config matches. Reconcile conflicting scores. |
| [ACA_Project_Initial](../projects/ACA_Project_Initial/README.md) | AAA_vscode, app.py, POST /upload | 64×64, TSRD, 58 labels | Reject simulated output and check class coverage. |
| [D2D-ENet-version](../projects/D2D-ENet-version/README.md) | app, main.py, POST /upload | 224×224, GTSRB, 43 labels | Confirm the H5 label order and rule out fallback inference. |

## Select a baseline

1. Work in separate, isolated copies. Start with ACA_Project because the checkpoint metadata agrees with the architecture and an end-to-end evaluator exists. This is the first candidate to test. No winner is established.
2. Require the real detector and classifier to load locally, reject simulation and exercise the upload path with a blank, a known sign and a multi-sign scene. Check output box coordinates, class labels, confidence and error handling.
3. Measure latency and detection precision and recall on the same annotated scenes. For classification, compare shared labels only after verifying semantics. Report TSRD separately when no mapping exists. Count missed detections and record dataset versions and file hashes.

## Preserve history before reducing clutter

Use a private integration repository with a short main README and three independently addressable branches. Import Git history directly without copying trees or squashing commits. Preserve branch tips under version tags, verify complete history and model blobs from a clean clone, and compare each imported commit ID with its source. Check large-file objects, ignored dependencies, licenses, workflow triggers and secrets. Keep Actions inactive during import.

A public branch can never hold a private variant safely. If a public showcase remains useful, keep the existing public source as the showcase and place both other versions in the private repository. For one active repository, archive the originals only after verification and owner approval. Archives remain accessible by their original URLs. Repository issues, settings and deployments do not move with Git commits.
