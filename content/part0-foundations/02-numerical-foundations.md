---
title: "Numerical Foundations"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- IEEE-754 floating point, float16/bfloat16, fixed-point (Q-format) arithmetic
- Conditioning, backward stability, catastrophic cancellation
- Matrix factorizations: LU, Cholesky, QR, SVD and when to use each

## Key derivations

- Condition number $\kappa(A) = \|A\|\|A^{-1}\|$ and error amplification
- Rounding-error bounds for dot products and matrix multiply
- Cost of factorizations in FLOPs

## Implementation targets

- Python: float32 vs float64 vs fixed-point experiments
- C++: Q15/Q31 helpers and Eigen fixed-size factorization patterns
