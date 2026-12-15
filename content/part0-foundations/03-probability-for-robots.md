---
title: "Probability and Geometry for Robots"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Multivariate Gaussians, marginalization, conditioning
- The recursive Bayes filter as the parent of every estimator in Part I
- Rotations and poses: $\SO{3}$, $\SE{3}$, exponential and log maps, perturbations

## Key derivations

- Gaussian conditioning and the Schur complement
- Bayes filter predict/update recursion
- Jacobians of rotation actions on the manifold

## Implementation targets

- Python: Gaussian sampling, Lie group utilities
- C++: minimal SO(3)/SE(3) types with Eigen
