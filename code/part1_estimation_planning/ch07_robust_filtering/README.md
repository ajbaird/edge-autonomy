# Ch 7 — Numerically Robust Filtering

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- Square-root KF
- Information filter
- Chi-square gating

## Planned files

- `include/emb/srkf.hpp`
- `include/emb/info_filter.hpp`
- `tests/test_float32_stress.cpp`

**Dependencies:** Eigen  
**Target hardware:** all

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
