# Ch 6 — EKF, UKF, Error-State KF

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- EKF and UKF templates
- 15-state IMU + GPS error-state KF

## Planned files

- `include/emb/ekf.hpp`
- `include/emb/ukf.hpp`
- `include/emb/eskf_imu_gps.hpp`
- `src/eskf_node.cpp`

**Dependencies:** Eigen, ch03 lie.hpp  
**Target hardware:** Jetson, Pi CM5 + IMU + GNSS

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
