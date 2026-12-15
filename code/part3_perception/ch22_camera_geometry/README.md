# Ch 22 — Camera Geometry and Calibration

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- Undistortion lookup-table remapper
- Projection utilities

## Planned files

- `include/emb/camera_model.hpp`
- `src/undistort_lut.cpp`

**Dependencies:** Eigen, OpenCV  
**Target hardware:** Jetson, Pi CM5 + camera

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
