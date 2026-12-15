# Deployable C++ code

The book's chapters contain the **Python** reference implementations. This folder holds the matching
**deployable C++** for edge devices (Jetson Orin, Raspberry Pi CM5), one module per chapter:

```
code/
├── CMakeLists.txt              top-level build; adds every module that has a CMakeLists.txt
├── cmake/aarch64-linux-gnu.cmake   cross-compile toolchain for Jetson / Pi CM5
├── common/                     shared timing, benchmarking, and type helpers
├── part0_foundations/ch01_… ch04_…
├── part1_estimation_planning/ch05_… ch13_…
├── part2_learning/ch14_… ch21_…
└── part3_perception/ch22_… ch30_…
```

Each module's `README.md` lists the artifacts, files, dependencies, and target hardware planned for it.
A module looks like this once it is implemented:

```
chNN_topic/
├── CMakeLists.txt
├── include/emb/…hpp   header-only library code (fixed-size, allocation-aware)
├── src/               executables / ROS 2 nodes
├── tests/             unit tests, incl. comparison against Python reference output
└── bench/             latency benchmarks to run on the target
```

## Build

```bash
# On the host or directly on the device
cmake -S code -B build && cmake --build build -j && ctest --test-dir build

# Cross-compile for ARM64
cmake -S code -B build-arm -DCMAKE_TOOLCHAIN_FILE=code/cmake/aarch64-linux-gnu.cmake
```

Conventions: C++17, Eigen fixed-size types, no heap allocation in real-time paths, `emb::` namespace.
