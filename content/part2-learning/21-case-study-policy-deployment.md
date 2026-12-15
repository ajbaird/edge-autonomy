---
title: "Case Study: Train in Sim, Deploy at 100 Hz"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Train a locomotion / navigation policy in simulation
- Quantize, export to ONNX / TensorRT, and deploy on an edge SoC
- Measure closed-loop performance and timing

## Key derivations

- Performance vs. precision trade-off analysis

## Implementation targets

- Python + C++: full train → export → deploy pipeline
