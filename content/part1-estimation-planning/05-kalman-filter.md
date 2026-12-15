---
title: "The Linear Kalman Filter"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Linear-Gaussian state-space models
- Predict / update as Bayesian inference and as the best linear unbiased estimator
- Steady-state filters, consistency testing (NIS/NEES), sequential scalar updates

## Key derivations

- Gaussian conditioning → Kalman gain $K = P H\T (H P H\T + R)^{-1}$
- Minimum-trace derivation and the Joseph form
- Discrete algebraic Riccati equation and convergence conditions
- FLOP count per step as a function of state and measurement dimension

## Implementation targets

- Python: reference filter, constant-velocity tracking demo
- C++: header-only fixed-size Eigen filter with no heap allocation, tested against Python output
