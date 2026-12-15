---
title: "Compressing Policies and Networks"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Post-training quantization and quantization-aware training
- Pruning (structured vs. unstructured) and knowledge distillation
- Choosing precision per layer

## Key derivations

- Uniform affine quantization $q = \mathrm{round}(x/s) + z$ and its error model
- Straight-through estimator
- Distillation loss and temperature

## Implementation targets

- Python: PTQ/QAT of a policy network
- C++: int8 inference of a small MLP
