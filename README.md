# Weed Detection Using Computer Vision

Final year project (BS Computer Science, The University of Agriculture, Peshawar).
Supervisor: Engr. Waseem Ullah Khan

## Overview
Detecting weeds in field images with deep-learning object detectors, comparing **YOLOv11** and **RF-DETR**.

## What I did
- Collected field images myself and built the dataset
- Annotated and preprocessed the images in **Roboflow**
- Trained and tested **YOLOv11** and **RF-DETR** with **PyTorch** on **Google Colab**

## Results
| Metric | Value |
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

## Tech stack
Python, PyTorch, YOLOv11, RF-DETR, Roboflow, Google Colab

## Repository contents
Training notebooks, results and sample detections will be added here.
