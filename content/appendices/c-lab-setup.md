---
title: "Appendix C: Lab Setup and Shopping List"
---

The book targets **two contrasting platforms**: a GPU system-on-chip and a neuromorphic accelerator. The event-based
perception chapters also use an **event camera**. Everything else can be followed in tiers, and
**Tier 0 needs nothing but a laptop**.

:::{admonition} Prices
:class: warning
Prices are approximate (USD, December 2026). Several come from press coverage rather than vendor price lists, and
neuromorphic and event-camera hardware changes quickly. Check current pricing, availability, and OS/driver support
before buying.
:::

## The two target platforms

### Platform A: GPU SoC (NVIDIA Jetson Orin Nano)

| Item | ≈ Price | Notes |
|---|---|---|
| **NVIDIA Jetson Orin Nano Super Developer Kit (8 GB)** | \$249 | CUDA, TensorRT, ROS 2. Main target for dense networks, MPC, and GPU kernels |
| NVMe M.2 SSD, 256–512 GB | \$30–50 | Boot drive for JetPack, datasets, swap |

### Platform B: neuromorphic (Raspberry Pi CM5 + BrainChip AKD1500)

The Akida accelerator runs event-driven, low-bit, spiking-style networks, and is designed to pair with event cameras.
We build Platform B ourselves from three parts. The Compute Module 5 uses the same SoC as the Raspberry Pi 5
(BCM2712 + RP1), so Pi 5 software, drivers, and camera support carry over. The official CM5 IO Board provides the
M.2 slot the Akida card plugs into.

| Item | ≈ Price | Notes |
|---|---|---|
| **Raspberry Pi Compute Module 5, 8 GB RAM, with eMMC (32 GB+)** | \$95–135 | Get the eMMC version: the M.2 slot is taken by the Akida card, so we boot from eMMC instead of an NVMe SSD |
| **Raspberry Pi CM5 IO Board** | ~\$20 | Official carrier with an **M.2 M-key slot** (PCIe 2.0 ×1, fits 2230–2280) and two 4-lane MIPI camera connectors |
| **BrainChip AKD1500 M.2 card, B+M key** | ~\$129 | The B+M key fits the IO Board's M-key slot. 800 GOPS at < 300 mW |
| 27 W USB-C power supply + CM5 cooler/heatsink | \$15–20 | Stable clocks for benchmarking |

Total: about **\$260–300**, compared with \$1,295 for BrainChip's turnkey Raspberry Pi 5 kit, which contains the same
AKD1500 M.2 card.

:::{admonition} Setup notes
:class: warning
- The AKD1500 is not driverless. It needs BrainChip's Akida PCIe driver and runtime installed on the host. BrainChip
  supports these on the Raspberry Pi 5, and the CM5 is the same silicon, so the same driver is expected to work. On
  arrival, check that the card appears in `lspci` and passes BrainChip's examples.
- Some IO Board listings describe the M.2 slot in terms of NVMe SSDs. It is a standard PCIe M.2 M-key slot, but
  check the CM5 IO Board datasheet and the BrainChip documentation if the card is not detected. PCIe may also need
  enabling in `config.txt`.
- A **Compute Module 4** would also work, but its IO Board has a full-size PCIe ×1 slot rather than M.2 (so it needs an
  M.2 adapter), its CPU is older (Cortex-A72), and its camera pipeline differs from the Pi 5. Prefer the CM5.
:::

### Event camera

| Item | ≈ Price | Notes |
|---|---|---|
| **Prophesee GenX320 Starter Kit for Raspberry Pi 5** | ~\$400 (price by quote) | 320×320 event sensor over MIPI CSI. Built for the Pi 5; the CM5 has the same camera hardware, and the IO Board's camera connectors should accept the kit's cable (check the cable before buying). Works with OpenEB and the Metavision SDK. Used in Ch 26–27, 31–32 |

## Tier 0: Laptop only (\$0)

All derivations, all Python, and building and unit-testing all C++ on the host.

| Software | Purpose | Chapters |
|---|---|---|
| Python 3.11+, NumPy, SciPy, Matplotlib, Jupyter | Python reference implementations | all |
| Node.js 24 (LTS), `jupyter-book` ≥ 2 | Building this book locally | — |
| CMake ≥ 3.20, Ninja, a C++17 compiler | Building the C++ modules | all |
| Eigen 3.4 | Linear algebra for all C++ code | all |
| Docker | Reproducible ARM64 / ROS 2 environments on a Mac or PC | 4, 13, 21, 32 |
| PyTorch or JAX, Gymnasium, MuJoCo | Training policies and networks | 14–21, 24–27 |
| BrainChip MetaTF (`akida`, `quantizeml`, `cnn2snn`) | Quantizing and converting models for Akida, with a software simulator | 27, 31–32 |
| OpenEB (open-source Metavision SDK), Tonic | Reading, simulating, and loading event-camera data | 26–27 |
| OpenCV | Camera and vision utilities | 22–23 |
| OSQP | QP solver for MPC and safety filters | 12, 20 |
| GTSAM or Ceres Solver | Factor graphs / smoothing | 9 |
| ONNX, ONNX Runtime | Model exchange and CPU inference | 17, 19, 31 |

On macOS: `brew install node cmake ninja eigen opencv osqp ceres-solver`, plus Docker Desktop.

MetaTF includes a software simulator for Akida, so the Akida chapters can be started before the hardware arrives.

## Sensors (draft, to be finalized)

:::{admonition} Draft
:class: note
The sensor list will be settled later. These are the current candidates.
:::

| Item | ≈ Price | Why | Chapters |
|---|---|---|---|
| IMU breakout with raw data (ICM-42688-P or BMI088) | \$15–30 | Raw gyro/accel for ESKF and preintegration | 6, 7, 13 |
| GNSS receiver (u-blox NEO-M9N) + active antenna | \$60–80 | GPS/IMU fusion | 6, 13 |
| Frame camera: IMX219 CSI module (works on Jetson and Pi) | \$25–30 | Calibration, VO, frame-based detection | 22–25, 30, 32 |
| 2D LiDAR (Slamtec RPLIDAR C1 or A1) | \$70–100 | Particle-filter localization, ICP | 8, 29 |
| Printed ChArUco / checkerboard target on a rigid board | \$10 | Calibrating frame and event cameras | 22, 26 |

## Mobile robot for the case studies (later)

| Item | ≈ Price | Why | Chapters |
|---|---|---|---|
| Ground rover chassis with encoder motors that can carry both boards | \$150–400 | Closed-loop planning, MPC, policy deployment | 12–13, 18, 20–21, 32 |
| Motor driver + low-level MCU (e.g. RP2040 or ESP32) if not included | \$15–30 | Hard real-time motor loop | 18, 20 |
| Battery: 3S LiPo or USB-C PD power bank | \$40–60 | Untethered operation | — |

## Test and measurement (~\$50–80, strongly recommended)

You cannot claim real-time behavior or energy efficiency without measuring it. This matters especially for the
GPU-vs-neuromorphic comparisons.

| Item | ≈ Price | Why |
|---|---|---|
| **8-channel USB logic analyzer** (Saleae-compatible, PulseView/sigrok) | \$15–20 | Measure loop timing and jitter by toggling GPIO pins |
| **Inline USB-C power meter** | \$20–30 | Energy per inference on the CM5 + Akida (the Jetson has `tegrastats`) |
| USB-to-UART adapter (3.3 V) | \$10 | Serial consoles |
| Jumper wires, Qwiic/STEMMA QT cables, breadboard | \$15 | Sensor wiring |
| Gigabit Ethernet switch + cables | \$20 | Reliable SSH and ROS 2 networking between the two platforms |

## Optional

| Item | ≈ Price | Why |
|---|---|---|
| Raspberry Pi AI HAT+ (Hailo NPU) | \$70–110 | A third data point: a conventional INT8 NPU, compared with the GPU and the neuromorphic chip |
| Research-grade USB event camera (Prophesee EVK4 HD, iniVation DVXplorer) | several \$1,000 | Higher resolution; connects directly to the Jetson |
| Depth camera (Luxonis OAK-D Lite or Intel RealSense D435i) | \$150–350 | Dense depth for Ch 28 |

## Suggested buying order

1. **Tier 0 (laptop)**: enough for the Mathematical Background part and most of Parts 0–I.
2. **Platform A (Jetson) + logic analyzer + power meter**: for the Chapter 1 benchmarks.
3. **Platform B (CM5 + IO Board + AKD1500)**: for the Chapter 1 comparison. It is essential by Part II's compression
   chapters and Part III. The MetaTF simulator covers you until then.
4. **Sensors** (once finalized): before Ch 6 (IMU/GNSS) and Ch 22 (frame camera).
5. **GenX320 event camera**: before Ch 26.
6. **Rover**: before the case studies (Ch 13, 21, 32).

## Target software images

| Platform | OS / SDK |
|---|---|
| A: Jetson Orin Nano | JetPack 6.x (Ubuntu 22.04, CUDA, TensorRT), ROS 2 Humble |
| B: Raspberry Pi CM5 + AKD1500 | 64-bit Raspberry Pi OS (flashed to eMMC), BrainChip Akida PCIe driver and runtime, Akida runtime and driver, OpenEB, ROS 2 Jazzy |
