# Ch 16 — Model-Based RL

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- MPPI controller (CPU and CUDA rollout kernels)

## Planned files

- `include/emb/mppi.hpp`
- `src/mppi_cuda.cu`

**Dependencies:** Eigen, CUDA  
**Target hardware:** Jetson

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
