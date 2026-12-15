---
title: "M2 — Multivariable and Matrix Calculus"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Derivatives, partial derivatives, gradients, and directional derivatives
- Jacobians, Hessians, and the multivariable chain rule
- Taylor expansions and linearization
- Matrix calculus: derivatives of traces, quadratic forms, determinants, and inverses
- Automatic differentiation: forward mode and reverse mode (backpropagation)

## Key results

- First- and second-order Taylor expansions in $\R^n$
- $\nabla_x (x\T A x) = (A + A\T) x$ and $\partial \tr(K A K\T)/\partial K = 2KA$ for symmetric $A$
- Chain rule as a product of Jacobians and why reverse mode is cheap for scalar losses

## Python for intuition

- Finite differences vs. analytic gradients (and their numerical error)
- A 30-line reverse-mode autodiff engine

## Where this is used in the book

- Ch 5 (minimum-trace Kalman gain)
- Ch 6 (EKF Jacobians)
- Ch 12 (iLQR)
- Ch 15 (policy gradients)
- Ch 24–25 (training networks)
