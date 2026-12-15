# Ch 26 — Event Cameras and Event-Based Vision

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- GenX320 event-stream reader (live sensor or recorded file)
- Allocation-free event representation builder: histograms, time surfaces, voxel grids
- ROS 2 node publishing event batches and representations

## Planned files

- `include/emb/event_types.hpp`
- `include/emb/event_representations.hpp`
- `src/genx320_reader.cpp`
- `src/event_publisher_node.cpp`
- `tests/test_event_representations.cpp`

**Dependencies:** OpenEB (open-source Metavision SDK), Eigen, ROS 2  
**Target hardware:** Pi CM5 + Prophesee GenX320 (Platform B); recorded files on the Jetson

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
