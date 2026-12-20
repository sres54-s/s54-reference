# RF-DETR Training

## Architecture in simple terms

RF-DETR uses a DINOv2 vision-transformer backbone to extract image features. A transformer decoder uses object queries to identify objects, classify them and predict locations. Segmentation variants add mask prediction.

```text
Image → patch features → DINOv2 backbone → encoder/decoder
→ object queries → classes + boxes (+ masks for segmentation)
```

## Why the transformer approach is different

CNNs build context through local filters. Vision transformers split an image into patches and use attention so distant regions can exchange information directly. This can help when the meaning of a road defect depends on wider context.

## Variants tested

- Detection: nano, small, medium, base and large.
- Segmentation: seg-small and seg-medium.

Larger variants did not automatically perform better. The large model underperformed the base model, consistent with a limited dataset and faster overfitting.

## Training controls

- Effective batch size through gradient accumulation.
- Gradient checkpointing to reduce GPU memory usage.
- Warmup and cosine learning-rate scheduling.
- Weight decay for regularisation.
- Conservative and aggressive augmentation presets.
- EMA weights for smoother model selection.
- Early stopping based on validation performance.

## EMA vs regular weights

The regular model updates after every batch and can fluctuate. Exponential Moving Average smooths model weights over time and often provides a more stable evaluation checkpoint. In the tracked experiments, EMA improved some results but was not a substitute for correct hyperparameters.

## Interview answer

**Why did a larger model not always improve accuracy?**

> Model capacity has to match the available data. A larger model can fit the training set more easily but generalise worse when the dataset is limited or imbalanced. In my experiments, the large variant underperformed the base variant, while validation behaviour showed that extra capacity was not the main bottleneck. More representative data and stronger class coverage were likely more valuable than simply increasing model size.
