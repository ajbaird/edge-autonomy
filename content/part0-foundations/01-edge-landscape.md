---
title: "The Edge Compute Landscape"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- CPU / GPU / NPU / DSP architectures found on edge SoCs (Jetson, Raspberry Pi, Coral, Hailo)
- Compute, memory-bandwidth, and power budgets
- Latency vs. throughput; deadline, jitter, and worst-case execution time

## Key derivations

- Roofline model: attainable FLOP/s $= \min(\pi, \beta \cdot I)$ for arithmetic intensity $I$
- Amdahl's law and pipeline latency budgets

## Implementation targets

- Python: roofline plotter for common edge devices
- C++: micro-benchmark harness used throughout the book
