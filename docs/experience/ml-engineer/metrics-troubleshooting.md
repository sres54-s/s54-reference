# Metrics and Troubleshooting

## Metrics I used

| Metric | What it answers |
| --- | --- |
| IoU | How much does the predicted region overlap the ground truth? |
| Precision | Of predicted defects, how many were correct? |
| Recall | Of real defects, how many were found? |
| F1 | What is the balance between precision and recall? |
| AP50 | How well does the model detect objects at IoU 0.50? |
| AP50:95 | How robust is localisation across increasingly strict IoU thresholds? |
| Average Recall | How much of the ground truth is recovered across thresholds? |
| Mask AP | How accurate are pixel-level segmentation masks? |

## Why accuracy alone is not enough

With imbalanced classes, a model can achieve high overall accuracy while missing rare defects. Per-class AP, recall and the confusion pattern are more informative for safety-relevant or under-represented classes.

## Troubleshooting playbook

### CUDA out of memory

**Diagnosis:** model, image size and batch do not fit GPU memory.

**Actions:** reduce batch size, increase gradient accumulation, enable gradient checkpointing, reduce image size or use a smaller model.

### Overfitting

**Diagnosis:** training loss improves while validation loss or AP stops improving.

**Actions:** early stopping, realistic augmentation, weight decay, smaller model, more data or improved class balance.

### Underfitting

**Diagnosis:** both training and validation performance remain weak; loss does not improve enough.

**Actions:** increase learning rate within a controlled range, train longer, increase capacity or verify that the labels and loss configuration are correct.

### Weak rare classes

**Diagnosis:** aggregate AP is acceptable but individual classes have near-zero recall or AP.

**Actions:** inspect annotation consistency, collect more examples, review class definitions, adjust sampling and test class-aware augmentation.

### Unstable metrics

**Diagnosis:** AP jumps sharply between epochs.

**Actions:** check validation-set size, learning rate, class imbalance and per-class sample counts; compare EMA and regular checkpoints.

## Interview framework

When describing a problem, use:

```text
Signal → hypothesis → controlled change → measured result → next decision
```

This is stronger than listing commands because it demonstrates engineering judgement.
