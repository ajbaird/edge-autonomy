---
title: "Multi-Object Tracking"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Tracking-by-detection: Kalman prediction + data association
- Hungarian assignment, gating, track management
- SORT / DeepSORT / ByteTrack-style pipelines

## Key derivations

- Mahalanobis gating with the innovation covariance (Chapter 5)
- Linear assignment problem and the Hungarian algorithm

## Implementation targets

- Python: SORT-style tracker
- C++: real-time tracker reusing the Chapter 5 filter
