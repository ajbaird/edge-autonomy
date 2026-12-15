# Ch 19 — Compressing Policies

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- int8 quantized MLP inference kernels (NEON / generic)

## Planned files

- `include/emb/qmlp.hpp`
- `bench/bench_qmlp.cpp`

**Dependencies:** common  
**Target hardware:** Pi CM5, Jetson

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
