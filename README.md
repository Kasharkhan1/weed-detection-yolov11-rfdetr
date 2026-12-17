# Weed Detection Using Computer Vision

Final year project (BS Computer Science, The University of Agriculture, Peshawar).
Supervisor: Engr. Waseem Ullah Khan

## Overview
Detecting weeds in field images with deep-learning object detectors, comparing **YOLOv11** and **RF-DETR**.

## What I did
- Collected field images myself and built the dataset
- Annotated and preprocessed the images in **Roboflow**
- Trained and tested **YOLOv11** and **RF-DETR** with **PyTorch** on **Google Colab**

## Final project results (RF-DETR)
| Metric | RF-DETR |
|---|---|
| Precision | 94% |
| Recall | 87.8% |
| mAP@50 | 88.3% |

## How it works
```mermaid
flowchart LR
    A[Field images<br/>collected by me] --> B[Roboflow<br/>annotation and preprocessing]
    B --> C1[YOLOv11<br/>training]
    B --> C2[RF-DETR<br/>training]
    C1 --> D[Evaluation<br/>precision, recall, mAP@50]
    C2 --> D
    D --> E[Weed detections<br/>on new images]
```

_This diagram was drawn for this README to show how the project works. Photos of the real build are coming soon._

## Dataset
My Roboflow project **Parthenium** ([weed-detection-ohkdp/parthenium-j9fie](https://universe.roboflow.com/weed-detection-ohkdp/parthenium-j9fie), public):

| Item | Value |
|---|---|
| Task | Object detection |
| Classes | 1 (`Parthenium`), 189 bounding boxes |
| Source images | 31 (1 unannotated) |
| Split (source) | 22 train / 6 valid / 3 test |
| Preprocessing | Auto-orient, resize to 512x512 (stretch) |
| Augmentation | Horizontal flip, ±15° rotation, 0–20% crop, ±15% brightness, 2 outputs per training image |

Dataset versions used:
- **Version 3** (21 Jun 2026): 51 images after augmentation (42 / 6 / 3). Used by the YOLOv8n notebook below.
- **Version 4** (27 Aug 2026): 53 images after augmentation (44 / 6 / 3). An **RF-DETR Small** model was trained on this version in Roboflow.

## YOLOv8n training notebook
[`notebooks/weed_detection_yolov8n.ipynb`](notebooks/weed_detection_yolov8n.ipynb) downloads dataset version 3 from Roboflow, trains **YOLOv8n** (Ultralytics) for 50 epochs (image size 640, batch 8), validates the best weights and plots the loss, precision/recall and mAP curves.

Validation results from the notebook run (6 validation images, 41 boxes):

| Metric | YOLOv8n |
|---|---|
| Precision | 71.5% |
| Recall | 70.7% |
| mAP@50 | 69.2% |
| mAP@50-95 | 37.0% |

To run it, set your own Roboflow API key as the `ROBOFLOW_API_KEY` environment variable (Colab Secrets work well). The key is no longer written in the notebook.

## Tech stack
Python, PyTorch, YOLOv8, YOLOv11, RF-DETR, Ultralytics, Roboflow, Google Colab

## Repository contents
- `notebooks/weed_detection_yolov8n.ipynb`: YOLOv8n training and evaluation notebook

More notebooks, results and sample detections will be added here.
