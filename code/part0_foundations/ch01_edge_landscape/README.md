# Ch 1 — The Edge Compute Landscape

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- Micro-benchmarks that measure the roofline (peak FLOP/s, memory bandwidth) of the target

## Planned files

- `src/roofline_bench.cpp`
- `src/memcpy_bench.cpp`

**Dependencies:** common  
**Target hardware:** Jetson, Pi CM5

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
