# Experiments and Results

![RF-DETR experiment performance](../assets/rfdetr-results.svg)

## Experimental method

For each run, I recorded the objective, change made, key settings, result, interpretation and next action. The goal was to change a controlled set of variables rather than tune everything at once.

## Experiment summary

| Exp | Variant / main change | AP50 | AP50:95 | Key conclusion |
| ---: | --- | ---: | ---: | --- |
| 1 | Nano baseline | 25.4% | 14.0% | Established the RF-DETR baseline |
| 2 | Small | 29.9% | 16.8% | More capacity improved results but overfit earlier |
| 3 | Small, lower LR, warmup, regularisation | 31.1% | 17.8% | Better stability and reduced loss gap |
| 4 | Small, aggressive augmentation, cosine LR | 31.6% | 17.5% | Rare classes improved unevenly |
| 5 | Medium, EMA | 31.1% | **19.1%** | Best AP50:95 and recall record at that point |
| 6 | Medium, very low LR | 27.8% | 16.6% | Underfitting; learning rate was too low |
| 7 | Medium, aggressive augmentation | 31.8% | 18.7% | Good run, but still learning late in training |
| 8 | Base | **32.2%** | 18.5% | Best documented detection AP50 |
| 9 | Seg-small | 26.7% box | 14.9% box | First successful segmentation; mask AP50 21.6% |
| 10 | Seg-medium | 27.4% box | 15.9% box | Best mask AP50: 22.7% |
| 11 | Large | 29.1% | 17.7% | Larger model overfit and underperformed base |

## Strongest results

- **Best detection AP50:** 32.2% with the base variant.
- **Best detection AP50:95:** 19.1% with the medium EMA experiment.
- **Best documented mask AP50:** 22.7% with seg-medium.
- **Best-performing class in several runs:** Manhole Cover.
- Persistent weak classes included rare or visually difficult categories such as Repaired Crack and Rutting.

## What the results imply

1. Capacity helped only up to a point.
2. A learning rate that was too low caused underfitting.
3. Aggressive augmentation changed class-level performance rather than improving every class uniformly.
4. Per-class results exposed problems hidden by aggregate AP.
5. More representative examples for weak classes were likely more valuable than another model-size increase.

## Interview answer

**Tell me about an experiment that failed.**

> I lowered the learning rate and extended warmup on a medium RF-DETR model to reduce overfitting. Instead, AP50 fell from roughly 31% to 27.8%, and validation loss remained high. I concluded that the model was underfitting because the learning rate was too conservative. The important part was that I documented the failure, compared it with the previous run and used it to narrow the useful learning-rate range.
