---
title: "The Edge Compute Landscape"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- The two platforms used throughout the book: a GPU SoC (Platform A, NVIDIA Jetson Orin Nano) and a
  neuromorphic accelerator (Platform B, Raspberry Pi CM5 + BrainChip AKD1500)
- CPU, GPU, NPU, and neuromorphic architectures: von Neumann vs. dataflow vs. event-driven compute
- Compute, memory-bandwidth, and power budgets
- Latency vs. throughput; deadline, jitter, and worst-case execution time

## Key derivations

- Roofline model: attainable FLOP/s $= \min(\pi, \beta \cdot I)$ for arithmetic intensity $I$
- Amdahl's law and pipeline latency budgets
- Energy per operation, and when sparse event-driven compute beats dense compute

## Implementation targets

- Python: roofline plotter for common edge devices
- C++: micro-benchmark harness used throughout the book, run on both platforms
