# Deployment Preparation and Interview Guide

## Deployment preparation

The training pipelines support export to ONNX, which provides a portable model representation for inference runtimes. Deployment preparation includes more than exporting a file.

## What should be validated

- Input resolution, normalisation and preprocessing.
- Output schema for classes, confidence, boxes and masks.
- Numerical consistency between the training framework and ONNX runtime.
- Confidence and IoU thresholds.
- Latency, throughput and memory usage on target hardware.
- Failure cases and low-confidence behaviour.
- Versioned class mappings and model metadata.
- Monitoring for data drift and performance degradation.

## Honest scope statement

> I prepared models for deployment through ONNX export and inference testing. I would distinguish that from owning a complete production deployment, which would also require serving infrastructure, monitoring, rollback, security and operational validation.

## Core interview questions

### What was your personal contribution?

> I contributed across data annotation and quality control, dataset validation, experiment configuration, model training, troubleshooting and results analysis. I used a shared training repository rather than claiming sole ownership of the entire codebase. My strongest contribution was running and documenting controlled experiments and turning their results into the next technical decision.

### Why are high-quality annotations important?

> The model treats annotations as ground truth. Incorrect classes, loose boxes, missing defects or inconsistent overlap rules introduce label noise and limit the maximum quality the model can learn. Better architecture cannot fully compensate for unreliable targets.

### How did you compare experiments?

> I kept a structured tracker with the objective, settings, AP metrics, recall, losses, best epoch and conclusion. I compared aggregate and per-class results, then checked whether a gain came with overfitting, higher compute cost or weaker rare-class performance.

### What would you improve next?

> I would prioritise dataset quality and class coverage, especially for weak classes, before increasing model size. I would also run repeated seeds, add a clean test split, measure inference latency and validate ONNX outputs against the original framework.

## Behavioural story using STAR

**Situation:** Some pavement classes were visually ambiguous and inconsistent labels could harm model training.

**Task:** Produce reliable annotations and reduce repeated mistakes.

**Action:** I used the annotation guide, separated overlapping regions, documented difficult examples, requested reviewer feedback and applied the clarified rule consistently.

**Result:** I completed the documented image task with a clearer decision process and improved consistency for future annotations.

## Claims to avoid

- Do not claim sole authorship of the shared repository without evidence.
- Do not describe ONNX export as a full production deployment.
- Do not mix the 150-image annotation task with the 900-image RF-DETR dataset.
- Do not present AP50 as accuracy.
- Do not hide unsuccessful experiments; explain what they taught you.

## Fast review checklist

- Can I explain OBB vs segmentation?
- Can I explain AP50 vs AP50:95?
- Can I describe one successful and one failed experiment?
- Can I explain why the large model underperformed?
- Can I describe how I handled CUDA OOM?
- Can I separate my contribution from the shared codebase?
- Can I explain what remains before production deployment?
