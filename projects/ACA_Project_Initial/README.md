# ACA_Project_Initial

TSRD traffic-sign prototype with a 58-label interface.

**A · Little or no familiarity** · AI involvement confirmed. Exact contribution split unknown.

[Private repository](https://github.com/SriAswin2005/ACA_Project_Initial) · Computer vision · Implementation present · Static review · 2026-12-13

[main @ b465d1c208](https://github.com/SriAswin2005/ACA_Project_Initial/tree/b465d1c208a298f67e915a28bb10f7c988c8cfe5) · 4 commits · 2025-07-01 to 2026-04-11

Related records include [ACA_Project](../ACA_Project/README.md), [D2D-ENet-version](../D2D-ENet-version/README.md). See the [relationship assessment](../../PROJECT_RELATIONSHIPS.md).

AAA_vscode/app.py loads best.pt and tsrd_cnn_model.h5 relative to its working directory. A detected box is cropped, resized to 64×64 and converted from BGR to RGB. The app takes a per-crop argmax and maps it to the 58-entry label dictionary. The CNN notebook reads TSRD annotation files and uses sparse cross-entropy, a 128-unit hidden layer and up to 20 epochs. It derives output width from observed classes, so verify every ID appears and matches the UI.

Run `python app.py` inside AAA_vscode after installing Flask, OpenCV, TensorFlow and Ultralytics. Replace machine-specific paths before using either notebook. The code includes random demo predictions if the classifier is None. Initialization also uses filename strings, so a failed load may leave an invalid callable. Verify both models loaded before treating any output as a measurement. Shared result paths merit isolation for concurrent requests.


## Source guide

- [AAA_vscode/app.py](https://github.com/SriAswin2005/ACA_Project_Initial/blob/b465d1c208a298f67e915a28bb10f7c988c8cfe5/AAA_vscode/app.py)
- [AAA_vscode/static/script.js](https://github.com/SriAswin2005/ACA_Project_Initial/blob/b465d1c208a298f67e915a28bb10f7c988c8cfe5/AAA_vscode/static/script.js)
- [CNN_training_2.ipynb](https://github.com/SriAswin2005/ACA_Project_Initial/blob/b465d1c208a298f67e915a28bb10f7c988c8cfe5/CNN_training_2.ipynb)
- [README.md](https://github.com/SriAswin2005/ACA_Project_Initial/blob/b465d1c208a298f67e915a28bb10f7c988c8cfe5/README.md)
- [yolo_training_2.ipynb](https://github.com/SriAswin2005/ACA_Project_Initial/blob/b465d1c208a298f67e915a28bb10f7c988c8cfe5/yolo_training_2.ipynb)

6 of 21 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
