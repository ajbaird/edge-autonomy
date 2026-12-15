---
title: "Case Study: Detection → Tracking → Planning"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- End-to-end perception feeding the Part I planner
- Two pipelines side by side: frame camera → TensorRT detector on the Jetson, and GenX320 event camera →
  Akida on the Pi 5, fused into one tracker
- System-level latency budget and failure analysis

## Key derivations

- Propagating perception uncertainty into planning costs
- Time-aligning asynchronous event detections with frame detections in the tracker

## Implementation targets

- C++ / ROS 2: full perception-to-planning pipeline
