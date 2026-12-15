---
title: "Efficient CNN Architectures"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Convolution as matrix multiply; receptive fields
- Depthwise-separable convolutions, inverted residuals (MobileNet family)
- Vision transformers on the edge

## Key derivations

- FLOP and parameter counts for standard vs. depthwise convolution
- Arithmetic intensity of conv layers (roofline, Chapter 1)

## Implementation targets

- Python: FLOP/memory profiler for a network
