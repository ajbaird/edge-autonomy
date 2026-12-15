---
title: "M6 — Machine Learning Foundations"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- The supervised-learning setup: data, models, loss, empirical risk
- Linear and logistic regression; softmax and cross-entropy
- Generalization: bias–variance, overfitting, regularization, train/validation/test splits
- Neural networks: layers, activations, the multilayer perceptron
- Backpropagation as reverse-mode autodiff (M2) and training with SGD/Adam (M5)
- Convolutions and the idea of inductive bias (preview of Ch 24)

## Key results

- Cross-entropy as negative log-likelihood (M3)
- Backprop equations for an MLP
- L2 regularization as a Gaussian prior (MAP)
- Parameter and FLOP counts for dense and convolutional layers

## Python for intuition

- Logistic regression from scratch
- A NumPy MLP trained on a toy dataset
- Overfitting vs. model size

## Where this is used in the book

- Ch 15–17 (policies as networks)
- Ch 19 (quantization and pruning)
- Ch 24–25, 27–28 (CNNs, detection, spiking networks, segmentation)
- Ch 31 (inference optimization)
