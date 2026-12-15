# Ch 2 — Numerical Foundations

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- Fixed-point (Q15/Q31) arithmetic library
- float32 vs. float64 factorization accuracy tests

## Planned files

- `include/emb/fixed_point.hpp`
- `tests/test_fixed_point.cpp`
- `src/factorization_bench.cpp`

**Dependencies:** Eigen, common  
**Target hardware:** Jetson, Pi CM5

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
