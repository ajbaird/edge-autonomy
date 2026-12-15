---
title: "Trajectory Optimization and MPC"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Optimal control formulation; LQR as the base case
- iLQR / DDP for nonlinear systems
- Model predictive control with real-time QP solvers

## Key derivations

- Riccati recursion for finite-horizon LQR
- iLQR backward pass
- Condensed vs. sparse QP formulations and warm starting

## Implementation targets

- Python: iLQR on a unicycle model
- C++: MPC loop using OSQP with a fixed time budget
