---
title: "Inference Optimization on Edge Accelerators"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Platform A (Jetson): TensorRT engines, layer fusion, and kernel selection
- Platform B (Akida): mapping a network onto a neuromorphic fabric, low-bit quantization constraints
- INT8 calibration, mixed precision
- Batching, streams, and zero-copy camera pipelines
- The same detector, compared head-to-head on GPU vs. neuromorphic hardware: accuracy, latency, energy per inference

## Key derivations

- Entropy (KL) calibration for INT8 scales
- Latency vs. throughput under batching
- Energy per inference: dense MACs vs. sparse synaptic operations

## Implementation targets

- Python: export and calibrate a detector
- C++: TensorRT inference wrapper with CUDA streams; Akida engine wrapper
