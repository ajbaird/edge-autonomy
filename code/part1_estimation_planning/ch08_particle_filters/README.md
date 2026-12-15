# Ch 8 — Particle Filters and Localization

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- Monte Carlo localization with a fixed memory pool and SIMD likelihoods

## Planned files

- `include/emb/particle_filter.hpp`
- `src/mcl_node.cpp`

**Dependencies:** Eigen  
**Target hardware:** Pi CM5, Jetson + 2D LiDAR

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
