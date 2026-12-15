---
title: "Inference Optimization on Edge Accelerators"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- TensorRT / TFLite engines, layer fusion, and kernel selection
- INT8 calibration, mixed precision
- Batching, streams, and zero-copy camera pipelines

## Key derivations

- Entropy (KL) calibration for INT8 scales
- Latency vs. throughput under batching

## Implementation targets

- Python: export and calibrate a detector
- C++: TensorRT inference wrapper with CUDA streams
