---
title: "Camera Geometry and Calibration"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Pinhole and distortion models; intrinsics and extrinsics
- Calibration (Zhang's method), stereo, and epipolar geometry
- Camera–IMU and camera–LiDAR extrinsic calibration

## Key derivations

- Projection $\tilde{u} \sim K [R \mid t] \tilde{X}$
- Essential and fundamental matrices; eight-point algorithm
- Reprojection-error minimization

## Implementation targets

- Python: calibration from checkerboard images
- C++: undistortion lookup tables
