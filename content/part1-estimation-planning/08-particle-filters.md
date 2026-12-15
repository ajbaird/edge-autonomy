---
title: "Particle Filters and Localization"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Sequential importance sampling and resampling
- Monte Carlo localization on occupancy grids
- Particle depletion, adaptive particle counts (KLD sampling)

## Key derivations

- Importance weights from the Bayes filter recursion
- Effective sample size and systematic resampling variance

## Implementation targets

- Python: MCL in a 2D map
- C++: SIMD-friendly particle filter with a fixed memory pool
