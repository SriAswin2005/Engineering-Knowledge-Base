# ACA_Project

Localize traffic signs and assign one of 43 GTSRB classes.

**A · Little or no familiarity** · AI involvement confirmed. Exact contribution split unknown.

[Public repository](https://github.com/SriAswin2005/ACA_Project) · Computer vision · Implementation present · Static review · 2026-12-13

[main @ 3b719213ca](https://github.com/SriAswin2005/ACA_Project/tree/3b719213cae9e277de85b98a2bb4b46d06ab5ce3) · 1 commits · 2026-08-24 to 2026-08-24

Related records include [ACA_Project_Initial](../ACA_Project_Initial/README.md), [D2D-ENet-version](../D2D-ENet-version/README.md). See the [relationship assessment](../../PROJECT_RELATIONSHIPS.md).

A missed detection removes the sign from every later stage. The single-class detector learns geometry independently of sign identity. src/data_prep/preprocess_detection.py reads GTSDB bounding boxes, builds train and validation directories and converts the boxes into YOLO labels. The classification notebook crops annotated GTSRB regions, creates zero-padded class folders and uses an 80/20 split. Closely related frames can leak across a random image split. Check track identities before interpreting validation accuracy.

## Training and model contract

The YOLOv8n notebook requests 50 epochs with batches of 16. The classification notebook uses batches of 64, Adam and sparse categorical cross-entropy for up to 40 epochs. The Keras definition pairs 3×3 ReLU convolutions at increasing widths (32, 64, 128), pooling and dropout before softmax. These are training settings. Neither the existence of weights nor a plotted training curve establishes generalization.

## Request path

Flask passes an image to TrafficSignPipeline. load_models checks both weight paths, opens the YOLO checkpoint and tries a complete Keras model before reconstructing the CNN and loading weights. Detector confidence starts at 0.30. Boxes are clipped, small crops rejected and aspect ratio preserved with black square padding. Normalized 32×32 crops are batched. The box list stays in matching order while predictions below 0.80 are discarded. The response carries the box, ID, class name and classifier confidence.

The pipeline reads keras_class_map but uses the argmax index directly. Five-digit folder names preserve numeric ordering in this notebook. Replacing weights trained on unpadded folders could silently permute labels. Check class_indices against the runtime mapping.

## Evaluation

src/evaluation/evaluate_pipeline.py greedily pairs each prediction with an unused ground-truth box at IoU ≥ 0.5. A correct class is also needed for an end-to-end hit. Classification accuracy conditional on localization excludes misses. Box order can change greedy assignment. Use the same held-out images for the two metrics and inspect sign-sized false negatives.

## Reproduction

From the root install requirements.txt in an isolated environment, check weights/yolo_best.pt and weights/cnn_best.keras against config.yaml, then run `python flask_app/app.py`. For retraining, adapt notebook storage paths and supply GTSDB and GTSRB. No training or accuracy rerun.

## Additional evidence

The README introduction gives 97.59% classifier accuracy while its evaluation section gives 99.85% or higher. The latter also reports joint precision 98.05%, recall 96.91% and F1 97.48%. These claims lack a common independently established split and run. The evaluator iterates annotated images from the validation directory. Check coverage of images with no signs before interpreting false positives.


Static inspection of the saved Keras archive confirms three double-convolution blocks, a 512-unit dense layer, 43 output units and sparse categorical cross-entropy. No model execution was required. [Artifact](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/weights/cnn_best.keras)

## Source guide

- [README.md](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/README.md)
- [config.yaml](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/config.yaml)
- [flask_app/app.py](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/flask_app/app.py)
- [notebooks/train_cnn_43class.ipynb](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/notebooks/train_cnn_43class.ipynb)
- [notebooks/train_yolo_1class.ipynb](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/notebooks/train_yolo_1class.ipynb)
- [requirements.txt](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/requirements.txt)
- [src/data_prep/download_datasets.py](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/src/data_prep/download_datasets.py)
- [src/data_prep/preprocess_classification.py](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/src/data_prep/preprocess_classification.py)
- [src/data_prep/preprocess_detection.py](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/src/data_prep/preprocess_detection.py)
- [src/evaluation/evaluate_cnn.py](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/src/evaluation/evaluate_cnn.py)
- [src/evaluation/evaluate_pipeline.py](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/src/evaluation/evaluate_pipeline.py)
- [src/evaluation/evaluate_yolo.py](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/src/evaluation/evaluate_yolo.py)
- [src/inference/pipeline.py](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/src/inference/pipeline.py)
- [src/models/cnn_architecture.py](https://github.com/SriAswin2005/ACA_Project/blob/3b719213cae9e277de85b98a2bb4b46d06ab5ce3/src/models/cnn_architecture.py)

16 of 23 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
