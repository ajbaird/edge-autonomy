---
title: "Event Cameras and Event-Based Vision"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- How event cameras (dynamic vision sensors) work: asynchronous per-pixel brightness-change events
  $e_k = (x_k, y_k, t_k, p_k)$ instead of frames
- Strengths and weaknesses vs. frame cameras: microsecond latency, high dynamic range, no motion blur,
  but no absolute intensity and data rates that depend on the scene
- Sensor biases, noise (background activity, hot pixels), and filtering
- Event representations for algorithms and networks: event frames / histograms, time surfaces, voxel grids
- Motion estimation from events: optical flow and contrast maximization
- Event-based object detection, and hybrid frame + event pipelines
- Calibrating an event camera

## Key derivations

- Event generation model: an event fires when $|\log I(x, t) - \log I(x, t - \Delta t)| \ge C$
- Linearized model linking events to brightness gradients and motion: $-\nabla \log I \cdot v\, \Delta t \approx p\, C$
- Time surface with exponential decay $T(x, t) = e^{-(t - t_{\text{last}}(x))/\tau}$
- Contrast-maximization objective for motion estimation
- Event-rate and bandwidth budget for a given scene speed and resolution

## Implementation targets

- Python: event simulator from video, representations, contrast-maximization optical flow, a small detector on event histograms
- C++: GenX320 event reader (OpenEB), allocation-free on-device representation builder, ROS 2 event publisher
- Hardware: Prophesee GenX320 on the Raspberry Pi CM5 (Platform B)
