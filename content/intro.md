---
title: "Embedded Autonomy"
subtitle: "Estimation, Planning, Learning, and Perception at the Edge"
---

## Why this book

Most robotics texts stop at the equation. Most embedded texts stop at the register.
This book covers the space between them: taking an algorithm from a derivation on the whiteboard to code that runs
**within a fixed latency, memory, and power budget** on an edge SoC.

It is organized around three questions every autonomous system must answer:

1. **Where am I, and where should I go?** (Part I: estimation and planning). Kalman filters and their
   nonlinear, robust, and smoothing extensions, followed by graph search, sampling-based planning, and real-time
   trajectory optimization.
2. **What should I do?** (Part II: policy discovery and execution). Reinforcement and imitation learning,
   and then the hard part: compressing a learned policy and running it safely inside a real-time control loop.
3. **What do I see?** (Part III: perception and detection). Camera and LiDAR geometry, efficient neural
   detectors, event cameras and spiking neural networks, multi-object tracking, and inference optimization on edge accelerators.

Two foundational parts come first. **Mathematical Background** (M1–M6) is a working refresher on linear algebra,
calculus, probability, dynamical systems, optimization, and machine learning. **Part 0** covers the engineering
foundations shared by all three themes: edge hardware, numerical precision, Bayes filters on manifolds, and the
deployment toolchain.

## How each chapter is built

Every technical chapter follows the same loop:

```{mermaid}
flowchart LR
  A[Derivation] --> B[Python reference]
  B --> C[C/C++ implementation]
  C --> D[Profile on target]
  D -->|numerical / timing issues| A
```

- **Derivation**: the full mathematics, written for a practicing engineer. Proofs appear where they
  explain *why* an implementation choice matters.
- **Python reference**: a readable NumPy/JAX implementation that you can run in the browser or locally.
- **C/C++ implementation**: fixed-size, allocation-aware code (Eigen, CUDA/TensorRT where relevant), tested
  against the Python reference.
- **Profile on target**: FLOP counts, memory footprint, and measured latency on representative edge hardware.

Each chapter also includes a **numerical pitfalls** box and exercises.

## Who this is for

Engineers who are comfortable with linear algebra, probability, and some programming, and who need to ship
estimation, planning, learning, or perception algorithms on real hardware. The target hardware is
two platforms that contrast with each other:

- **Platform A: GPU SoC.** NVIDIA Jetson Orin Nano Super Developer Kit (CUDA, TensorRT).
- **Platform B: neuromorphic.** Raspberry Pi Compute Module 5 on its IO Board with a BrainChip AKD1500 M.2 card,
  paired with a Prophesee
  GenX320 event camera for the event-based perception chapters.

Most of the material is hardware-agnostic; the platforms are where we measure it.

## Code

The Python reference implementations live inside the chapters, so you can read and run them alongside the math.
The deployable C++ for edge devices lives in the [`code/`](https://github.com/ajbaird/edge-autonomy/tree/main/code)
directory of the repository, as a CMake project with one module per chapter.
To set up hardware for following along, see [](./appendices/c-lab-setup.md).

See [](./appendices/a-notation.md) for notation used throughout.
