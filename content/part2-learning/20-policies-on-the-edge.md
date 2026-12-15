---
title: "Running Policies on the Edge"
---

:::{admonition} Status: planned
:class: note
This chapter is outlined but not yet written.
:::

## What this chapter covers

- Control-loop timing, deadline misses, and their effect on stability
- Safety filters: control barrier functions, fallback controllers
- Monitoring and out-of-distribution detection at runtime

## Key derivations

- CBF quadratic program for a minimally invasive safety filter
- Delay margins for sampled-data control

## Implementation targets

- C++: real-time policy executor with a CBF safety layer
