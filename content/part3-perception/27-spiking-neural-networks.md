---
title: "Spiking Neural Networks and Neuromorphic Inference"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Neuromorphic computing: event-driven, sparse compute vs. dense multiply–accumulate (MAC) hardware
- The leaky integrate-and-fire (LIF) neuron; rate coding vs. temporal coding
- Training spiking networks: surrogate gradients, and converting a trained conventional network (ANN→SNN)
- The BrainChip Akida architecture: event-based convolution, low-bit (1/2/4/8-bit) weights and activations,
  on-chip edge learning
- The MetaTF workflow: Keras model → quantization (QuantizeML) → conversion (CNN2SNN) → Akida
- Event camera → Akida detection pipeline, and measuring energy per inference

## Key derivations

- LIF dynamics $\tau \dot{V} = -(V - V_{\text{rest}}) + R\, I(t)$ and the discrete update
  $V[t+1] = \beta V[t] + W s_{\text{in}}[t] - \theta\, s_{\text{out}}[t]$
- Why spikes are not differentiable, and the surrogate-gradient fix
- Rate equivalence between a ReLU activation and a neuron's firing rate (basis of ANN→SNN conversion)
- Energy model: synaptic operations × activity sparsity vs. MACs; when event-driven compute wins

## Implementation targets

- Python: LIF simulation, surrogate-gradient training of a small SNN on event data, MetaTF conversion and Akida deployment
- C++: reference LIF layer for testing, Akida inference runner, GenX320 → Akida streaming pipeline
- Hardware: BrainChip AKD1500 M.2 card on the Raspberry Pi CM5 (Platform B)
