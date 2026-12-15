# Ch 32 — Case Study: Detection → Tracking → Planning

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- ROS 2 pipeline: camera → TensorRT detector → SORT tracker → costmap → planner

## Planned files

- `launch/`
- `src/`

**Dependencies:** ROS 2, ch25, ch28, ch29, ch10  
**Target hardware:** Jetson on rover

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
