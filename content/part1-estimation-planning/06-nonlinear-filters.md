---
title: "Nonlinear Filters: EKF, UKF, and Error-State KF"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Linearization and the extended Kalman filter
- Unscented transform and sigma-point filters
- Error-state (multiplicative) Kalman filter on manifolds; IMU preintegration

## Key derivations

- EKF Jacobians and the bias they introduce
- Unscented transform moment matching
- Error-state dynamics for an IMU-driven $\SE{3}$ state

## Implementation targets

- Python: EKF/UKF comparison on a range-bearing problem
- C++: 15-state ESKF for IMU + GPS fusion
