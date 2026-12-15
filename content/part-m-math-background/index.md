---
title: "Mathematical Background"
---

A working refresher on the mathematics used in the rest of the book, from linear algebra through the foundations of machine learning. Each chapter states the key definitions and results, derives the ones the book relies on, builds intuition with short Python experiments, and ends with a map of where the material is used later.

If you are comfortable with a topic, skim its **Key results** and move on; you can always come back when a later chapter links here.

```{mermaid}
flowchart LR
  LA[M1 Linear algebra] --> CA[M2 Calculus]
  LA --> PR[M3 Probability]
  CA --> DS[M4 Dynamical systems]
  CA --> OP[M5 Optimization]
  PR --> ML[M6 Machine learning]
  OP --> ML
```

## Chapters

- [M1 — Linear Algebra](./m1-linear-algebra.md)
- [M2 — Multivariable and Matrix Calculus](./m2-calculus.md)
- [M3 — Probability and Statistics](./m3-probability.md)
- [M4 — Dynamical Systems and State Space](./m4-dynamical-systems.md)
- [M5 — Optimization](./m5-optimization.md)
- [M6 — Machine Learning Foundations](./m6-machine-learning.md)
