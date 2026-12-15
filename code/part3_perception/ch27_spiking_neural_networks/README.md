# Ch 27 — Spiking Neural Networks and Neuromorphic Inference

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- Reference LIF layer in C++ (for testing against the Python version)
- Akida inference runner for converted models
- Streaming pipeline: GenX320 events → representation → Akida → detections

## Planned files

- `include/emb/lif.hpp`
- `tests/test_lif.cpp`
- `src/akida_infer.cpp`
- `src/event_to_akida_pipeline.cpp`

**Dependencies:** BrainChip Akida runtime and driver (MetaTF models), OpenEB, ch26  
**Target hardware:** Pi CM5 + BrainChip Akida (Platform B)

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
