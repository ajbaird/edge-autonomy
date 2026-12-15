---
title: "M4 — Dynamical Systems and State Space"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Ordinary differential equations and state-space form $\dot{x} = f(x, u)$
- Linear time-invariant systems and the matrix exponential
- Discretization: zero-order hold, Euler vs. exact, and discretizing process noise
- Equilibria, linearization, and stability (eigenvalues, Lyapunov functions)
- Controllability and observability
- Numerical integration: Euler, RK4, and step-size/stability trade-offs

## Key results

- $x(t) = e^{At} x_0 + \int_0^t e^{A(t-\tau)} B u(\tau)\, d\tau$
- Zero-order-hold discretization $F = e^{A\Delta t}$, $Q_d = \int_0^{\Delta t} e^{A\tau} G Q_c G\T e^{A\T \tau} d\tau$
- Discrete-time stability: $|\lambda_i(F)| < 1$
- Kalman rank conditions for controllability and observability

## Python for intuition

- Simulating a mass-spring-damper and a unicycle robot
- Euler vs. RK4 error vs. step size
- Phase portraits around equilibria

## Where this is used in the book

- Ch 5–6 (process models)
- Ch 12 (trajectory optimization, MPC)
- Ch 16 (learned dynamics)
- Ch 18 (system identification)
- Ch 20 (control-loop timing and stability)
