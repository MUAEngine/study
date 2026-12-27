<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: Mitsuba 3

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/mitsuba-renderer/mitsuba3 |
| Licence | BSD-3-Clause |
| Language | C++17 / Python |
| Read at | 2026-12-27 |
| Status | Living document |

> Mitsuba 3 is the work of the Realistic Graphics Lab at EPFL and contributors,
> BSD-3-Clause. Cited as a source of ideas. No code is vendored or derived.

---

## 1 — What it is, and what it optimizes for

A research-oriented, retargetable forward and inverse renderer. It optimizes
for **writing numerical code once and executing it anywhere** — scalar CPU,
vectorized CPU via LLVM, or GPU via CUDA — and for differentiability, so the
same code can be run backwards.

For MUA Engine the interesting part is retargetability, which is exactly
invariant I4's problem.

## 2 — How it is structured

```
include/, src/
src/
  core/          foundation
  render/        rendering core
  bsdfs/  emitters/  films/  integrators/  media/  phase/
  rfilters/  samplers/  sensors/  shapes/  spectra/  textures/  volumes/
  python/        bindings
ext/
  drjit/         the JIT and autodiff layer — the architectural keystone
  embree/  openexr/  nanogui/  pybind11/  asmjit/  libpng/ …
```

Two observations. First, `src/` is organized by **plugin category** — every
BSDF is a plugin, every integrator is a plugin — so the renderer is a thin core
plus a large, uniform extension surface. Second, `ext/drjit` is not a
dependency in the ordinary sense; it is the mechanism by which the same source
targets three backends.

## 3 — What to take

### One source, many execution backends
Dr.Jit traces operations and compiles them per backend. Numerical code is
written once; the backend is a configuration choice, not a rewrite.

**Adopted as a goal, not as a mechanism.** Our compute abstraction (FR-30/31)
pursues the same outcome — a kernel written against an abstract device — but
through a device trait rather than a tracing JIT, because a JIT is a very large
dependency to take on for an engine. The important part we take is the
*discipline*: no feature may be backend-exclusive (invariant I4).

### Plugin categories as the primary organization
Every extensible concept has a directory and a uniform registration pattern.
Adding a BSDF is a well-worn path, not an exercise in archaeology.

**Adopted** in `extensions`: components, systems and asset loaders register
through one uniform entry point.

### Deep third-party integration done properly
Fifteen dependencies in `ext/`, each isolated, each with a clear role. Mitsuba
does not reimplement OpenEXR or Embree.

**Adopted in principle** — risk R1 says prefer a permissive dependency over an
implementation wherever the subsystem is not a differentiator. Our mechanism is
lockfiles rather than in-tree vendoring.

### Python for tooling, never in the runtime
Bindings live in `src/python/`, cleanly separated from the C++ core.

**Adopted:** Python is acceptable in tools, never linked into the runtime.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| JIT-compiled numerical core | Enormous capability, enormous dependency, and a compile-at-runtime cost incompatible with a 16 ms frame budget. Right for offline rendering, wrong for real time. |
| Everything is a plugin | Mitsuba can afford dynamic dispatch per plugin because its frame takes minutes. We cannot (performance model, rule 2). |
| `ext/` as submodules | A clone that needs `--recursive` to build. |
| Python-first API | Correct for research; a non-goal here. |
| Differentiability throughout | Fascinating, and irrelevant to a game engine. Noted so the omission is deliberate. |

## 5 — Open question it leaves

**Where is the boundary between a device abstraction and a compiler?** Mitsuba
answers "compiler" and pays for it with Dr.Jit. We answer "abstraction" and will
pay for it in per-backend kernel duplication. Which cost is lower at engine
scale is genuinely unknown, and `2027.06` is where we find out — specifically,
whether maintaining CUDA and RHI-compute versions of each kernel stays tolerable
once there are more than a handful.
