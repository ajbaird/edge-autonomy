---
title: "Object Detection"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Two-stage vs. one-stage detectors
- Anchor-based and anchor-free heads (YOLO family)
- Non-maximum suppression and evaluation (mAP)

## Key derivations

- IoU / GIoU losses, focal loss
- Average precision as area under the precision–recall curve

## Implementation targets

- Python: train and evaluate a small detector
- C++: fast NMS post-processing
