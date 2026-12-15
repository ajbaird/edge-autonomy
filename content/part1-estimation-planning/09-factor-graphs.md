---
title: "Factor Graphs and Smoothing"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Estimation as nonlinear least squares on a factor graph
- Gauss–Newton / Levenberg–Marquardt, sparsity, and variable ordering
- Incremental smoothing (iSAM2-style) and sliding-window marginalization

## Key derivations

- MAP estimation ⇔ weighted least squares
- Schur-complement marginalization and fill-in

## Implementation targets

- Python: toy pose-graph SLAM
- C++: fixed-lag smoother using GTSAM or Ceres
