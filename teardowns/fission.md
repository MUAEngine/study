<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: Fission

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/maifeeulasad/Fission |
| Licence | MIT |
| Language | C++ |
| Read at | 2026-12-27 |
| Status | Living document |

> Fission Engine is the work of its original authors, MIT licensed. Cited as a
> source of ideas. No code is vendored or derived.

---

## 1 — What it is, and what it optimizes for

A small C++ game engine in the Hazel/Cherno lineage — engine core plus a
`sandbox` application that consumes it. It optimizes for **a clear separation
between the engine and a thing that uses it**, which is a simple idea that many
larger engines lose.

## 2 — How it is structured

```
Fission/
  src/  vendor/  premake5.lua  resource.h  Fission.rc
sandbox/          an application built against the engine
demos/
include/
scripts/
resources/
premake5.lua      Premake, not CMake
vendor/
```

The `engine + sandbox` pair is the pattern: the engine is a library, and
`sandbox` is the first consumer. Everything the sandbox can reach is, by
construction, public API.

## 3 — What to take

### A sandbox application as the first consumer
The engine is forced to be a library from the first commit, because something
outside it must link it. There is no "we'll make it embeddable later", which is
a promise projects rarely keep.

**Adopted** — `samples` plays this role, and `samples/spin` is the first
milestone's deliverable precisely so that goal G4 is tested from the start
rather than retrofitted.

### `vendor/` isolated and visible
Third-party code in one place, not scattered.

**Adopted in principle**, though we use lockfiles rather than in-tree vendoring.

### Demos separate from the sandbox
`demos/` and `sandbox/` are different things: one demonstrates features, the
other exercises the API during development.

**Adopted:** `samples` separates demonstrations from benchmarks.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| Premake as the build system | Fine tool, smaller ecosystem than CMake, another language to learn. We already have Make plus CMake plus Cargo; a fourth is not justified. |
| `vendor/` in-tree | Clone size and manual licence auditing. |
| Windows resource files (`Fission.rc`, `resource.h`) at the engine root | Platform-specific packaging belongs in a platform directory. |
| Git submodules | Same objection as throughout this survey. |
| Engine named directories duplicating the repository name (`Fission/Fission/src`) | Redundant nesting. |

## 5 — Open question it leaves

**What is the minimum viable engine?** Fission is roughly the scale MUA Engine
will reach around `2027.03`, and the comparison will be instructive then. What
it does not show is which subsystems proved load-bearing versus which were
built because engines are expected to have them — which is exactly the
judgement risk R1 requires us to make repeatedly.
