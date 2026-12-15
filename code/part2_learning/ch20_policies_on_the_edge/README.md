# Ch 20 — Running Policies on the Edge

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- Real-time policy executor with a control-barrier-function safety filter and watchdog

## Planned files

- `include/emb/cbf_filter.hpp`
- `src/policy_executor.cpp`

**Dependencies:** Eigen, OSQP  
**Target hardware:** rover

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
