# Ch 23 — Features and Visual Odometry

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- NEON-accelerated FAST detector
- RANSAC + PnP VO frontend

## Planned files

- `src/fast_neon.cpp`
- `src/vo_frontend.cpp`

**Dependencies:** Eigen, OpenCV  
**Target hardware:** Pi CM5, Jetson + camera

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
