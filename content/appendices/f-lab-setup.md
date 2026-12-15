---
title: "Appendix F: Lab Setup and Shopping List"
---

Everything in this book can be followed in tiers. **Tier 0 needs nothing but a laptop.** Each tier after that
unlocks more of the "profile on target" and case-study material.

:::{admonition} Prices
:class: warning
Prices are approximate (USD, late 2026) and change often. Check current pricing and availability before buying.
:::

## Tier 0 — Laptop only ($0)

All derivations, all Python, and building and unit-testing all C++ on the host.

| Software | Purpose | Chapters |
|---|---|---|
| Python 3.11+, NumPy, SciPy, Matplotlib, Jupyter | Python reference implementations | all |
| Node.js 20 LTS, `jupyter-book` ≥ 2 | Building this book locally | — |
| CMake ≥ 3.20, Ninja, a C++17 compiler | Building the C++ modules | all |
| Eigen 3.4 | Linear algebra for all C++ code | all |
| Docker | Reproducible ARM64 / ROS 2 environments on a Mac or PC | 4, 13, 21, 30 |
| PyTorch or JAX, Gymnasium, MuJoCo | Training policies | 14–21 |
| OpenCV | Camera and vision utilities | 22–23 |
| OSQP | QP solver for MPC and safety filters | 12, 20 |
| GTSAM or Ceres Solver | Factor graphs / smoothing | 9 |
| ONNX, ONNX Runtime | Model exchange and CPU inference | 17, 19, 29 |

On macOS: `brew install node cmake ninja eigen opencv osqp ceres-solver`, plus Docker Desktop.

## Tier 1 — Core compute targets (~$450–550)

This is the minimum to run every "profile on target" section. Two contrasting devices: a GPU SoC and a CPU + NPU board.

| Item | ≈ Price | Why | Chapters |
|---|---|---|---|
| **NVIDIA Jetson Orin Nano Super Developer Kit (8 GB)** | $249 | Primary target: CUDA, TensorRT, ROS 2 | all |
| NVMe M.2 SSD, 256–512 GB (for the Jetson) | $30–50 | JetPack, datasets, swap | — |
| **Raspberry Pi 5 (8 GB)** | $80 | CPU / NEON target; contrast with the Jetson | all |
| Pi 5 27 W USB-C power supply + Active Cooler | $17 | Stable clocks for benchmarking | — |
| microSD card, 64 GB, A2 rated (or an NVMe HAT + SSD) | $12 | Pi OS | — |
| **Raspberry Pi AI HAT+ (Hailo-8L 13 TOPS, or 26 TOPS)** | $70–110 | NPU inference, INT8 deployment | 19, 24–25, 29 |

## Tier 2 — Sensors (~$150–250)

| Item | ≈ Price | Why | Chapters |
|---|---|---|---|
| **IMU breakout** with raw data: ICM-42688-P or BMI088 (SPI/I²C) | $15–30 | Raw gyro/accel for ESKF and preintegration | 6, 7, 13 |
| **GNSS receiver**: u-blox NEO-M9N breakout + active antenna | $60–80 | GPS/IMU fusion | 6, 13 |
| **CSI camera**: IMX219 (Raspberry Pi Camera v2–compatible; works on both Jetson and Pi) | $25–30 | Calibration, VO, detection | 22–25, 28 |
| Second IMX219 or a stereo IMX219 module | $30–60 | Stereo geometry and depth | 22, 26 |
| **2D LiDAR**: Slamtec RPLIDAR C1 or A1 | $70–100 | Particle-filter localization, ICP | 8, 27 |
| Printed ChArUco / checkerboard target on a rigid board | $10 | Camera calibration | 22 |

## Tier 3 — Mobile robot for the case studies (~$300–600)

| Item | ≈ Price | Why | Chapters |
|---|---|---|---|
| **Ground rover chassis** with encoder motors that can carry a Jetson (e.g. a Waveshare UGV-class rover, or a 2WD/4WD kit with encoder motors) | $150–400 | Closed-loop planning, MPC, policy deployment | 12–13, 18, 20–21, 30 |
| Motor driver + low-level MCU (e.g. RP2040 or ESP32) if the kit doesn't include one | $15–30 | Hard real-time motor loop under the Linux SoC | 18, 20 |
| Battery: 3S LiPo or a USB-C PD power bank sized for the Jetson | $40–60 | Untethered operation | — |

## Tier 4 — Optional upgrades

| Item | ≈ Price | Why | Chapters |
|---|---|---|---|
| Depth camera: Luxonis OAK-D Lite, or Intel RealSense D435i (has a built-in IMU) | $150–350 | Dense depth, cross-checking learned depth | 26, 30 |
| RTK GNSS: u-blox ZED-F9P | $200–275 | Centimetre-level ground truth for evaluating filters | 6, 13 |
| 3D LiDAR: Livox Mid-360 | ~$750 | Point-cloud detection (PointPillars) | 27 |

## Test and measurement (~$50–80, strongly recommended)

You cannot claim real-time behavior without measuring it.

| Item | ≈ Price | Why |
|---|---|---|
| **8-channel USB logic analyzer** (Saleae-compatible, works with PulseView/sigrok) | $15–20 | Measure loop timing and jitter by toggling GPIO pins |
| **Inline USB-C power meter** | $20–30 | Energy per inference on the Pi (the Jetson has `tegrastats`) |
| USB-to-UART adapter (3.3 V) | $10 | Serial consoles, GNSS debugging |
| Jumper wires, Qwiic/STEMMA QT cables, breadboard | $15 | Sensor wiring |
| Gigabit Ethernet switch + cables | $20 | Reliable SSH and ROS 2 networking |

## Suggested buying order

1. **Start with Tier 0.** Parts 0–I can be written and tested without hardware.
2. **Jetson Orin Nano + SSD + logic analyzer**: before the first "profile on target" section (Ch 5).
3. **IMU + GNSS**: before Ch 6.
4. **Raspberry Pi 5 + AI HAT+**: before Part II's compression chapters and Part III.
5. **Camera + LiDAR**: before Part III and Ch 8.
6. **Rover**: before the case studies (Ch 13, 21, 30).

## Target software images

| Device | OS / SDK |
|---|---|
| Jetson Orin Nano | JetPack 6.x (Ubuntu 22.04, CUDA, TensorRT), ROS 2 Humble |
| Raspberry Pi 5 | Raspberry Pi OS 64-bit or Ubuntu 24.04, HailoRT, ROS 2 Jazzy |
