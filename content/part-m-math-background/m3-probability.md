---
title: "M3 — Probability and Statistics"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Random variables, distributions, expectation, variance, and covariance
- Joint, marginal, and conditional distributions; independence; Bayes' rule
- The multivariate Gaussian: marginalization, conditioning, linear transformations
- Estimation: bias, variance, maximum likelihood (MLE) and maximum a posteriori (MAP)
- Sampling and Monte Carlo estimates; the chi-square distribution and hypothesis tests
- Entropy and KL divergence

## Key results

- Linear transformation of a Gaussian: $y = Ax + b \Rightarrow y \sim \N(A\mu + b, A \Sigma A\T)$
- Gaussian conditioning via the Schur complement
- MLE for a Gaussian ⇔ least squares
- Mahalanobis distance $\sim \chi^2_n$

## Python for intuition

- Sampling correlated Gaussians with a Cholesky factor
- Monte Carlo convergence rate
- Visualizing covariance ellipses

## Where this is used in the book

- Ch 3 (Bayes filters)
- Ch 5–8 (filters, NIS/NEES tests)
- Ch 14–16 (stochastic policies)
- Ch 25 (detection metrics)
- Ch 31 (KL-based INT8 calibration)
