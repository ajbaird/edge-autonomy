---
title: "Features and Visual Odometry"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Corner detectors and binary descriptors (FAST, ORB)
- Feature tracking, RANSAC, and PnP
- Visual–inertial odometry (link to Chapter 6)

## Key derivations

- RANSAC iteration count
- PnP via DLT and Gauss–Newton refinement

## Implementation targets

- Python: monocular VO on a public dataset
- C++: NEON-accelerated FAST detector
