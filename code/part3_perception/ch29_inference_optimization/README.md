# Ch 29 — Inference Optimization

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- TensorRT engine wrapper with CUDA streams and INT8 calibration
- HailoRT wrapper for Pi 5 + AI HAT+

## Planned files

- `src/trt_engine.cpp`
- `src/hailo_engine.cpp`

**Dependencies:** TensorRT / HailoRT  
**Target hardware:** Jetson / Pi 5 + Hailo

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
