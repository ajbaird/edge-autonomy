# Ch 12 — Trajectory Optimization and MPC

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- iLQR solver
- Real-time MPC loop with a fixed time budget

## Planned files

- `include/emb/ilqr.hpp`
- `src/mpc_node.cpp`

**Dependencies:** Eigen, OSQP  
**Target hardware:** Jetson, Pi CM5

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
