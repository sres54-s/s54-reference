# YOLO Segmentation Training

## Why YOLO segmentation

Object detection predicts a class and bounding box. Instance segmentation also predicts the pixel-level shape of each object. This is useful for irregular road defects where the precise affected area matters.

## Training pipeline

```text
Dataset validation → YAML configuration → pretrained weights
→ augmentation and balancing → training and validation
→ checkpoint selection → metrics review → ONNX export
```

## Configuration areas

- Model size and pretrained weights.
- Image resolution, epochs and batch size.
- Learning rate, optimiser and patience.
- Dataset balancing for rare classes.
- Geometric and colour augmentation.
- Mosaic, mixup and copy-paste.
- Validation, plots and checkpoint frequency.
- Device, workers, cache and mixed precision.

## Augmentation reasoning

Augmentation should simulate realistic variation rather than create impossible road scenes.

| Technique | Intended benefit | Risk |
| --- | --- | --- |
| Brightness / contrast | Different lighting and camera exposure | Can hide subtle defects if too strong |
| Rotation / perspective | Camera-angle variation | Can distort traffic-direction semantics |
| Mosaic | More spatial variety per batch | May create unrealistic layouts |
| Mixup | Regularisation | Can blur thin cracks |
| Copy-paste | More rare-object examples | Requires valid masks and placement |

## Monitoring

I would monitor training and validation loss, mask and box metrics, per-class results and qualitative predictions. A falling training loss with worsening validation performance indicates overfitting rather than genuine improvement.

## Interview answer

**How would you choose between YOLO and RF-DETR?**

> I would compare accuracy, latency, deployment constraints, data size and the required output. YOLO is a strong practical choice for fast inference and mature deployment tooling. RF-DETR offers transformer-based global context and strong detection quality, but may require more compute and careful optimisation. I would use measured results rather than choosing by architecture name alone.
