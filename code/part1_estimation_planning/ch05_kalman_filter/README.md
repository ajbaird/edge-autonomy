# Ch 5 — The Linear Kalman Filter

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- Header-only, fixed-size, allocation-free linear KF
- Steady-state (constant-gain) variant
- Benchmark

## Planned files

- `include/emb/kalman.hpp`
- `tests/test_kalman.cpp`
- `bench/bench_kalman.cpp`

**Dependencies:** Eigen, common  
**Target hardware:** all

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
