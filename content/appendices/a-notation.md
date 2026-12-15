---
title: "Appendix A: Notation"
---

Notation is shared across the whole book. The macros in the right-hand column are defined once in `myst.yml`
and can be used in any chapter.

## General

| Symbol | Meaning | Macro |
|---|---|---|
| $\R^n$ | $n$-dimensional real vectors | `\R` |
| $A\T$ | transpose | `\T` |
| $\tr(A)$ | trace | `\tr` |
| $\diag(a_1,\dots,a_n)$ | diagonal matrix | `\diag` |
| $A \succ 0$, $A \succeq 0$ | positive (semi-)definite | |
| $\E[x]$, $\Cov(x)$, $\Var(x)$ | expectation, covariance, variance | `\E`, `\Cov`, `\Var` |
| $\N(\mu, \Sigma)$ | Gaussian with mean $\mu$, covariance $\Sigma$ | `\N` |
| $\argmin$, $\argmax$ | minimizer / maximizer | `\argmin`, `\argmax` |
| $\SO{3}$, $\SE{3}$ | rotation and rigid-motion groups | `\SO{3}`, `\SE{3}` |

## Estimation (Part I)

| Symbol | Meaning |
|---|---|
| $x_k \in \R^n$ | state at time step $k$ |
| $u_k$ | control input |
| $z_k \in \R^m$ | measurement |
| $F, B, H$ | state-transition, input, and measurement matrices |
| $Q, R$ | process and measurement noise covariances |
| $\hat{x}_{k\mid k-1}$, $P_{k\mid k-1}$ | predicted (prior) mean and covariance |
| $\hat{x}_{k\mid k}$, $P_{k\mid k}$ | updated (posterior) mean and covariance |
| $\nu_k$, $S_k$ | innovation and innovation covariance |
| $K_k$ | Kalman gain |

## Learning (Part II)

| Symbol | Meaning |
|---|---|
| $s, a, r$ | state, action, reward |
| $\pi_\theta(a \mid s)$ | policy with parameters $\theta$ |
| $\gamma$ | discount factor |
| $V^\pi(s)$, $Q^\pi(s,a)$, $A^\pi(s,a)$ | value, action-value, advantage |

## Perception (Part III)

| Symbol | Meaning |
|---|---|
| $K$ (in camera context) | intrinsic matrix |
| $[R \mid t]$ | extrinsic rotation and translation |
| $\tilde{u}$, $\tilde{X}$ | homogeneous pixel and world coordinates |
| $\mathrm{IoU}(A, B)$ | intersection over union |
