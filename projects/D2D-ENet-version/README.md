# D2D-ENet-version

Alternative detector plus transfer-learning classifier for sign recognition.

**A · Little or no familiarity** · AI involvement confirmed. Exact contribution split unknown.

[Private repository](https://github.com/SriAswin2005/D2D-ENet-version) · Computer vision · Implementation present · Static review · 2026-12-13

[main @ 729666b2d4](https://github.com/SriAswin2005/D2D-ENet-version/tree/729666b2d45a1ee2c1433427ac1b769fb67fd434) · 11 commits · 2026-08-24 to 2026-08-24

Related records include [ACA_Project](../ACA_Project/README.md), [ACA_Project_Initial](../ACA_Project_Initial/README.md). See the [relationship assessment](../../PROJECT_RELATIONSHIPS.md).

app/main.py handles uploads. ModelLoader logic in app/utils/model_loader.py resolves two checkpoints. Inference uses a detector threshold of 0.50, collects crops, resizes to 224×224, converts to RGB and invokes the CNN once for the batch with training disabled. The classifier gate is 0.70. Check simulation paths for missing models before using any result.

The transfer notebook constructs an ImageNet-initialized EfficientNetB0, trains a frozen-base classification head with categorical cross-entropy and uses validation callbacks. It then marks the last portion of the backbone trainable. The extracted cells contain a comment where the second compile and fit would go. Fine-tuning completion is unverified. The exported H5 name includes TSRD even though notebook evaluation uses GTSRB. Verify labels from the artifact before substituting it elsewhere.

Start with the dependencies and model paths documented in the source README, then run `python main.py` from app with model paths resolved. evaluate.py selects a high-confidence classification per image and prints a detected-only report. This metric cannot be directly compared with multi-object IoU matching in ACA_Project.


## Source guide

- [PROJECT_DOCUMENTATION.md](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/PROJECT_DOCUMENTATION.md)
- [README.md](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/README.md)
- [TRAIL_SEQUENCE.md](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/TRAIL_SEQUENCE.md)
- [app/extract_nb.py](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/app/extract_nb.py)
- [app/main.py](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/app/main.py)
- [app/static/script.js](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/app/static/script.js)
- [app/utils/__init__.py](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/app/utils/__init__.py)
- [app/utils/inference.py](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/app/utils/inference.py)
- [app/utils/model_loader.py](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/app/utils/model_loader.py)
- [evaluate.py](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/evaluate.py)
- [notebooks/01_YOLOv8_Training.ipynb](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/notebooks/01_YOLOv8_Training.ipynb)
- [notebooks/02_CNN_Transfer_Learning.ipynb](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/notebooks/02_CNN_Transfer_Learning.ipynb)
- [requirements.txt](https://github.com/SriAswin2005/D2D-ENet-version/blob/729666b2d45a1ee2c1433427ac1b769fb67fd434/requirements.txt)

14 of 77 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
