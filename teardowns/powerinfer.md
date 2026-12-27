<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: PowerInfer

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/SJTU-IPADS/PowerInfer |
| Licence | MIT |
| Language | C / C++ / CUDA |
| Read at | 2026-12-27 |
| Status | Living document |

> PowerInfer is the work of the SJTU IPADS group and contributors, MIT
> licensed, and is a derivative of `llama.cpp` (Georgi Gerganov, MIT).
> Cited as a source of ideas. No code is vendored or derived.

---

## 1 — What it is, and what it optimizes for

A large-language-model inference engine for consumer hardware. It optimizes for
**running a model that does not fit in VRAM**, by exploiting the observation
that activation is highly skewed: a small set of "hot" neurons accounts for most
activations, and the rest are cold.

It is in this survey not for anything about language models, but for one
transferable idea about data placement.

## 2 — How it is structured

Inherits `llama.cpp`'s flat layout — `ggml.c`, `ggml-cuda.cu`, `ggml-metal.m`,
`ggml-opencl.cpp` at the root, one file per backend — plus `powerinfer-py/` for
the offline analysis that decides the hot/cold split, and both a `Makefile`
and `CMakeLists.txt` at the root.

The backend pattern is worth noting: `ggml-backend.h` plus
`ggml-backend-impl.h` define a device interface, and each
`ggml-<backend>.{c,cu,m,cpp}` implements it. The same four-part split ezEngine
arrives at from a different direction — interface, implementation-per-device,
and no coupling between them.

## 3 — What to take

### Hot and cold data are different data
PowerInfer's central insight: *placement follows access frequency*. Hot neurons
are resident on the GPU; cold ones stay on the CPU and are fetched on demand.
The split is computed offline, once, from profiling.

**Adopted** as a core rule, in two places:

1. **Component design** — fields read every frame are a separate component from
   fields read once at spawn, so hot data never shares a cache line with cold
   data. ([Performance model](https://github.com/MUAEngine/docs/blob/main/analysis/06-performance-model.md), rule 4.)
2. **Resource residency** — a buffer declares where it lives (host, device, or
   host-visible device) once at creation, as a property of the data. Not
   re-decided at each call site.

### Residency as a declared property, not a per-call decision
Deciding placement once and encoding it in the type removes a whole class of
accidental transfer.

**Adopted** in the compute buffer design (FR-32).

### An interface header plus one file per backend
`ggml-backend.h` / `ggml-backend-impl.h` / `ggml-<device>.*` is the same
pattern as ezEngine's renderer split, reached independently. Two projects
converging on it is reasonable evidence it is right.

**Reinforces** [ADR-0007](https://github.com/MUAEngine/docs/blob/main/adr/0007-rhi-and-backend-selection.md).

### Offline analysis producing a runtime artifact
The hot/cold split is computed by `powerinfer-py` ahead of time and consumed
cheaply at runtime.

**Adopted in principle** as the asset-compiler model: expensive analysis
offline, trivial consumption at runtime.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| Flat root with 20+ source files | `ggml.c`, `ggml-cuda.cu`, `ggml-metal.m` and friends at the top level does not scale past a single-purpose library. |
| Both a `Makefile` and a `CMakeLists.txt` as independent builds | Two builds that must agree and will not. We use Make strictly as an orchestrator over one real build per language. |
| Model-specific conversion scripts at the root | Not applicable, but a reminder that tools belong in a tools directory. |
| Fork-with-divergence from upstream (`llama.cpp`) | A maintenance burden we should not voluntarily take on. |

## 5 — Open question it leaves

**Can hot/cold classification be automatic?** PowerInfer computes it offline
from profiling data. An engine could, in principle, profile component access
and suggest splits — but nothing in the survey shows anyone doing that, and it
may be over-engineering. For now classification is a manual design decision,
documented per component.
