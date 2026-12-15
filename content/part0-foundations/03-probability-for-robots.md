---
title: "Bayes Filters and Geometry for Robots"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written. It assumes the probability refresher in
[M3](../part-m-math-background/m3-probability.md) and the linear algebra in [M1](../part-m-math-background/m1-linear-algebra.md).
:::

## What this chapter covers

- The recursive Bayes filter as the parent of every estimator in Part I
- Motion and measurement models as conditional distributions
- Rotations and poses: $\SO{3}$, $\SE{3}$, exponential and log maps, perturbations
- Uncertainty on manifolds: Gaussians in the tangent space

## Key derivations

- Bayes filter predict/update recursion from the Markov assumption
- Exponential and log maps for $\SO{3}$ (Rodrigues' formula)
- Jacobians of rotation actions on the manifold

## Implementation targets

- Python: grid-based Bayes filter, Lie group utilities
- C++: minimal SO(3)/SE(3) types with Eigen
