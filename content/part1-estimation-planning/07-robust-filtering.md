---
title: "Numerically Robust Filtering"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Square-root (Cholesky / QR) filters
- Information filter and sparse information form
- Outlier rejection: chi-square gating, Huber / M-estimation

## Key derivations

- QR-based square-root covariance propagation
- Information-form update $Y^+ = Y + H\T R^{-1} H$
- Float32 failure modes and how square-root forms avoid them

## Implementation targets

- Python: float32 stress tests
- C++: square-root KF variant
