---
title: "Case Study: GPS/IMU Fusion and Planning on a Jetson"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- End-to-end: ESKF localization → global A* route → local MPC tracking
- Timing analysis and the latency budget on real hardware

## Key derivations

- Error budget propagation from estimator to controller

## Implementation targets

- C++ / ROS 2: complete pipeline with recorded data playback
