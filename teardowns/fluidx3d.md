<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: FluidX3D

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/ProjectPhysX/FluidX3D |
| Licence | Custom — free for non-commercial use (**not** OSI-approved) |
| Language | C++17 / OpenCL |
| Read at | 2026-12-27 |
| Status | Living document |

> FluidX3D is the work of Dr. Moritz Lehmann, under a custom non-commercial
> licence. **Read for understanding only.** No code, no assets and no
> derivation — the licence would not permit it and MUA Engine is MIT.

---

## 1 — What it is, and what it optimizes for

A lattice-Boltzmann CFD solver that runs on any GPU via OpenCL. It optimizes
for one thing with unusual single-mindedness: **bytes per lattice cell**. Its
headline capability — simulating very large volumes on consumer hardware —
comes almost entirely from memory-layout discipline rather than from scheduling
cleverness.

## 2 — How it is structured

Strikingly flat:

```
src/
  defines.hpp      compile-time configuration
  lbm.cpp/.hpp     the solver
  kernel.cpp/.hpp  OpenCL kernel sources as strings
  opencl.hpp       a thin OpenCL wrapper
  graphics.*       rendering
  units.hpp        physical unit conversion
  shapes.*, setup.*, info.*, utilities.hpp
  OpenCL/          headers and libs
make.sh            the entire build
```

The build, in full, is six lines:

```sh
mkdir -p bin
rm -f ./bin/FluidX3D.exe
g++ ./src/*.cpp -o ./bin/FluidX3D.exe -std=c++17 -pthread \
    -I./src/OpenCL/include -L./src/OpenCL/lib -lOpenCL
./bin/FluidX3D.exe $1
```

with the macOS and Android variants present as commented lines.

## 3 — What to take

### Memory layout as *the* performance strategy
FluidX3D's advantage is not a better algorithm. It is that each cell costs
fewer bytes, so more cells fit in VRAM and each pass moves less data. On
memory-bound workloads — which engine hot paths overwhelmingly are — bytes
moved dominates everything else.

**Adopted as a rule, not an aspiration:** every hot data structure documents
its size in bytes and its access pattern in its doc comment, and asserts its
size in a test:

```rust
const _: () = assert!(size_of::<Transform>() == 64);
```

The reason this is a *test* and not a convention: a struct that silently grows
past a cache line is a regression that no profiler attributes correctly. You
see a uniform slowdown with no hot spot. Cited in the
[performance model](https://github.com/MUAEngine/docs/blob/main/analysis/06-performance-model.md)
and the [coding standards](https://github.com/MUAEngine/docs/blob/main/design/coding-standards.md).

### A separate units header
`units.hpp` converting between simulation and physical units, in one place,
is a small idea that prevents a large class of bug.

**Adopted** for physics and time: the engine's internal units are documented
once, and conversion happens at the boundary.

### The simplest build that works
Six lines. It is not configurable, not cross-platform, not incremental — and
for this project it is exactly right.

**Adopted culturally, not literally.** `make doctor` and optional toolchains
come from the same instinct: the default path should be trivially simple, and
complexity should be opt-in. We need more than six lines; we should need as
little more as possible.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| Non-commercial licence | Incompatible with MIT. This is why we read it and take nothing but ideas. |
| Compile-time configuration in `defines.hpp` | Every configuration change means a full rebuild. An engine needs runtime configuration. |
| Kernels as C++ string literals | Unindexable by tooling, no syntax checking, no shared headers. CUDA and the RHI give us real kernel files. |
| OpenCL as the compute API | Portable and moribund — poor tooling, inconsistent vendor support. We chose CUDA plus RHI compute instead. |
| No abstraction over the compute device | Right for a single-purpose solver, wrong for an engine that must run where CUDA does not (invariant I4). |
| Commented-out build lines for other platforms | Three platforms in one file where only one is ever active, and the other two silently rot. |

## 5 — Open question it leaves

**How far does this discipline scale?** FluidX3D optimizes one data structure,
used by one algorithm. An engine has hundreds of structures and no single hot
loop. Whether per-struct size discipline pays off at that breadth, or becomes
ceremony, is untested — and the honest answer is that we will find out from
`bench-ecs` in `2027.01`.
