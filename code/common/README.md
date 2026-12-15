# Shared utilities (used by every chapter)

**Status:** planned. Nothing is implemented yet; we build the files one at a time.

## Deployable artifacts

- `emb_common` header library: timing, benchmark harness, fixed-size matrix aliases, CSV logging

## Planned files

- `include/emb/timing.hpp`
- `include/emb/bench.hpp`
- `include/emb/types.hpp`
- `include/emb/csv.hpp`

**Dependencies:** Eigen  
**Target hardware:** all

When implementation starts, add a `CMakeLists.txt` here. The top-level build picks it up automatically.
