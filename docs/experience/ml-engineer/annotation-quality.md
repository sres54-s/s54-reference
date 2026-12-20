# Annotation and Quality Control

## My annotation task

I annotated pavement defects in CVAT using oriented bounding boxes (OBBs). A rotated box can follow the direction of a crack more tightly than a standard axis-aligned rectangle, reducing irrelevant background and producing cleaner training targets.

## Core annotation rules

- Draw the tightest rotated box that fully contains the visible defect.
- Align long, thin boxes with the direction of cracks, joints or strip repairs.
- Do not force boxes to be square.
- Label partially visible defects when there is enough evidence to identify them.
- Avoid placing one large label over a different, clearly visible defect.
- Use the dominant feature when two classes cannot be separated reliably.
- Keep class decisions consistent across similar images.

## Classes in the annotation guide

| Class | Practical distinction |
| --- | --- |
| Weathering / Raveling | A continuous degraded surface area rather than one isolated hole |
| Alligator Crack | Small, dense, interconnected crack cells |
| Asphalt Joint | A long seam in asphalt, often with sealant |
| Block Crack | Larger rectangular blocks; fewer large boxes are preferred |
| Concrete Joint | A planned, straight and regular joint in concrete |
| Longitudinal Crack | Runs parallel to traffic direction |
| Manhole Cover | Box the complete visible cover |
| Massive Repair | A large repaired region |
| Pothole | Box the depression and broken rim |
| Strip Repair | A narrow linear repaired section |
| Transverse Crack | Runs perpendicular to traffic direction |

## Resolving ambiguous cases

| Situation | Decision rule |
| --- | --- |
| Pothole inside raveling | Prefer the pothole for the distinct depression |
| Crack inside a repair | Prefer the repair when the crack is part of the repaired area |
| Crack crossing raveling | Split the raveling around the crack where practical |
| Block vs alligator cracking | Use block for large cells and alligator for small dense cells |
| Concrete joint vs transverse crack | Joint is straight and constructed; crack is irregular and natural |
| Overlapping defects | Separate them when both are distinct; avoid full-area nesting |

## How annotation quality was assessed

1. **Spatial accuracy** - how closely the box matches the visible defect.
2. **Class accuracy** - whether the correct defect label was selected.
3. **Consistency** - whether similar defects were treated the same way.
4. **Completeness** - whether relevant defects were missed or unnecessary labels were added.

## Quality-control workflow

```text
Read the guide → annotate → review difficult cases → request feedback
→ correct recurring error patterns → finish the job → submit for review
```

## Interview answer

**How did you ensure annotation quality?**

> I followed a class-specific annotation guide and focused on spatial accuracy, correct classification, consistency and completeness. For ambiguous cases, I documented the image and requested clarification rather than guessing. I then applied the decision consistently across similar images. I also paid close attention to nested or overlapping boxes because inconsistent targets can make the model learn conflicting patterns.

## Likely follow-ups

- Why choose OBB instead of an axis-aligned bounding box?
- How would you measure inter-annotator agreement?
- How do annotation errors affect precision and recall?
- What is the difference between an OBB, polygon and segmentation mask?
