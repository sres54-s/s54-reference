# Machine Learning Engineer

This section is an interview-ready record of my work on a computer-vision pipeline for road-infrastructure assessment. My work covered the full path from annotation quality to model evaluation and deployment preparation.

![End-to-end ML workflow](assets/ml-pipeline.svg)

## 30-second summary

> During my internship, I worked on a computer-vision pipeline for identifying pavement defects. I annotated and quality-checked road imagery in CVAT using oriented bounding boxes, prepared and inspected datasets, and trained YOLO and RF-DETR detection and segmentation models. I documented 11 controlled RF-DETR experiments, tuned model size, learning rate, augmentation, regularisation and GPU-memory settings, and analysed AP, recall, F1 and per-class performance. The best detection run reached 32.2% AP50, while the best segmentation run reached 22.7% mask AP50.

## Key facts

<div class="progress-grid">
  <div class="progress-card"><h3>150</h3><p>images annotated in the documented annotation task</p></div>
  <div class="progress-card"><h3>11</h3><p>RF-DETR experiments tracked and compared</p></div>
  <div class="progress-card"><h3>32.2%</h3><p>best documented detection AP50</p></div>
  <div class="progress-card"><h3>22.7%</h3><p>best documented segmentation AP50</p></div>
</div>

## What I worked on

- Pavement-distress annotation with rotated bounding boxes in CVAT.
- Annotation quality control using spatial accuracy, class accuracy, consistency and completeness.
- Dataset inspection, class-distribution review and YOLO-to-COCO conversion.
- YOLO segmentation training and RF-DETR detection/segmentation training.
- Controlled hyperparameter experiments across nano, small, medium, base, large and segmentation variants.
- GPU troubleshooting, including batch-size limits, gradient accumulation and gradient checkpointing.
- Evaluation with AP50, AP50:95, average recall, precision, recall, F1 and per-class results.
- ONNX export and inference preparation.

## Strongest interview story

My strongest story is not a single model run. It is the experimental process: establish a baseline, change a limited set of variables, record the hypothesis and outcome, identify overfitting or underfitting, and use the evidence to choose the next experiment.

## Important scope distinction

The shared repository provided the training pipelines and utilities. My personal contribution was using that system to annotate and validate data, configure and run experiments, troubleshoot failures, interpret results and document decisions. I should not claim sole authorship of the full repository unless that is independently verified.

## Detailed chapters

1. [Annotation and quality control](ml-engineer/annotation-quality.md)
2. [Dataset pipeline](ml-engineer/dataset-pipeline.md)
3. [YOLO training](ml-engineer/yolo-training.md)
4. [RF-DETR training](ml-engineer/rfdetr-training.md)
5. [Experiments and results](ml-engineer/experiments-results.md)
6. [Metrics and troubleshooting](ml-engineer/metrics-troubleshooting.md)
7. [Deployment and interview guide](ml-engineer/deployment-interview.md)
