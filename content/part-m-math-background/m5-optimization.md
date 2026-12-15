---
title: "M5 — Optimization"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Convex sets and functions; why convexity matters
- Optimality conditions: gradients, Hessians, and saddle points
- Gradient descent, momentum, and Newton's method
- Nonlinear least squares: Gauss–Newton and Levenberg–Marquardt
- Constrained optimization: Lagrange multipliers, KKT conditions, quadratic programs
- Stochastic gradient descent and adaptive methods (Adam)

## Key results

- Convergence rate of gradient descent on smooth, strongly convex functions
- Newton step $\Delta x = -\nabla^2 f^{-1} \nabla f$ and Gauss–Newton approximation $J\T J$
- KKT conditions for equality and inequality constraints
- Unbiasedness of stochastic gradients

## Python for intuition

- Gradient descent vs. Newton on the Rosenbrock function
- Fitting a curve with Levenberg–Marquardt
- Solving a small QP

## Where this is used in the book

- Ch 9 (factor graphs)
- Ch 12 (iLQR, MPC)
- Ch 15 (policy optimization)
- Ch 20 (CBF quadratic programs)
- Ch 22 (calibration)
