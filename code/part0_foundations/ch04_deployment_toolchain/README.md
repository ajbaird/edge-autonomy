# Ch 4 — The Deployment Toolchain

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- ROS 2 node template with a real-time executor
- Cross-compilation smoke test

## Planned files

- `ros2_template/`
- `src/hello_target.cpp`

**Dependencies:** ROS 2 (Humble/Jazzy)  
**Target hardware:** Jetson, Pi CM5

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
