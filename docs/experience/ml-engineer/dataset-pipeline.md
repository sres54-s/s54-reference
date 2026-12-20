# Dataset Preparation and Validation

## End-to-end data flow

![Dataset conversion flow](../assets/dataset-flow.svg)

## Dataset inspection before training

Before spending GPU time, I used visualisation tools to check:

- whether every image had a corresponding label;
- whether masks or boxes followed the intended object boundaries;
- whether class IDs matched the dataset configuration;
- whether any images had missing, corrupt or inconsistent annotations;
- whether rare classes were under-represented;
- whether augmentations preserved realistic pavement geometry.

## Two dataset contexts

The working material contains two different dataset contexts that should not be mixed in an interview answer:

| Context | Documented scale | Annotation type |
| --- | ---: | --- |
| Annotation assignment | 150 images | 11-class pavement OBB guide |
| RF-DETR training dataset | 900 images: 720 train, 180 validation | 10-class detection/segmentation dataset |

This likely reflects different phases or versions of the project. I should describe the numbers with their context rather than presenting them as one dataset.

## YOLO format

YOLO labels are stored in text files next to the images. Detection uses normalised centre coordinates and dimensions; segmentation uses a class ID followed by polygon coordinates.

## COCO format

RF-DETR expects COCO JSON containing image records, category IDs, bounding boxes and optional segmentation data. The repository includes conversion utilities for moving between YOLO and COCO.

## Why conversion matters

Format conversion is not just file renaming. It must preserve:

- class-index mapping;
- image dimensions;
- bounding-box geometry;
- segmentation polygons;
- train/validation membership;
- references between image and annotation IDs.

## Interview answer

**What checks did you perform before training?**

> I visualised annotated samples, checked image-label pairs and class mappings, reviewed class distribution, and confirmed the train-validation structure. For RF-DETR, I converted YOLO labels to COCO JSON and verified the converted annotations visually before starting training. That reduced the risk of wasting GPU time on a structural dataset problem.
