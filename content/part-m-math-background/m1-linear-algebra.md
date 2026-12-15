---
title: "M1 — Linear Algebra"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Vectors, matrices, and linear maps; inner products and norms
- Subspaces, rank, null space, and solving $Ax = b$ (least squares, pseudo-inverse)
- Orthogonality, projections, and the QR decomposition
- Eigenvalues/eigenvectors, the spectral theorem, and positive-definite matrices
- The singular value decomposition and low-rank approximation
- Block matrices, the Schur complement, and the Woodbury identity

## Key results

- Normal equations $A\T A \hat{x} = A\T b$ and the projection matrix
- Spectral theorem: $A = A\T \Rightarrow A = U \Lambda U\T$
- SVD $A = U \Sigma V\T$ and the Eckart–Young theorem
- Schur complement and block inversion; Woodbury $(A + UCV)^{-1}$

## Python for intuition

- Visualizing linear maps and eigenvectors in 2D
- Least-squares line fitting
- Image compression with the SVD

## Where this is used in the book

- Ch 2 (factorizations, conditioning)
- Ch 5–7 (Kalman filters)
- Ch 9 (least squares)
- Ch 22 (camera geometry)
- Ch 24 (convolution as matrix multiply)
