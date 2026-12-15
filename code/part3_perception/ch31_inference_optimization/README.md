# Ch 31 — Inference Optimization

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- TensorRT engine wrapper with CUDA streams and INT8 calibration
- Akida engine wrapper for Pi CM5 + Akida, with a GPU vs. neuromorphic comparison

## Planned files

- `src/trt_engine.cpp`
- `src/akida_engine.cpp`

**Dependencies:** TensorRT / Akida runtime  
**Target hardware:** Jetson (Platform A) / Pi CM5 + Akida (Platform B)

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
