<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: ZLUDA

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/vosen/ZLUDA |
| Licence | Apache-2.0 / MIT |
| Language | Rust |
| Read at | 2026-12-27 |
| Status | Living document |

> ZLUDA is the work of Andrzej Janik and contributors, dual Apache-2.0/MIT.
> Cited here as a source of ideas. No code is vendored or derived.

---

## 1 — What it is, and what it optimizes for

A drop-in CUDA implementation for non-Nvidia GPUs: it accepts CUDA API calls
and PTX, and executes them elsewhere. It optimizes for **binary compatibility
with someone else's ABI**, which is the most demanding possible version of the
FFI problem.

It is the most directly relevant project in the survey to MUA Engine's
hardest structural seam — a large Rust codebase that must speak C fluently and
talk to GPU drivers.

## 2 — How it is structured

A Cargo workspace, with the crates split by *role at the FFI boundary* rather
than by feature:

```toml
[workspace]
members = [
    "cuda_base",        # raw CUDA API bindings
    "cuda_types",       # type definitions only
    "detours-sys",      # -sys: function interception
    "hip_runtime-sys",  # -sys: AMD runtime
    "level_zero-sys",   # -sys: Intel Level Zero
    "level_zero",       #       safe wrapper over the above
    "spirv_tools-sys",  # -sys: SPIR-V tooling
    "zluda",            # the implementation
    "zluda_dump",       # diagnostics
    "zluda_lib",        # the shipped shared library
    "zluda_inject",
    "zluda_redirect",
    "zluda_ml",
    "ptx",              # PTX parsing and translation
]
default-members = ["zluda_lib", "zluda_ml", "zluda_inject", "zluda_redirect"]
```

Three things to notice: the `-sys` suffix is used consistently and only for raw
bindings; `level_zero-sys` and `level_zero` are a matched pair (raw, then safe);
and `default-members` restricts what a bare `cargo build` compiles.

`.cargo/` at the root carries build configuration, and `[patch.crates-io]`
pins forked dependencies to exact revisions rather than branches.

## 3 — What to take

### `-sys` crates contain bindings and nothing else
Separating `cuda_types` (plain types) from `cuda_base` (bindings) from the
implementation means the generated surface never mixes with logic. Regenerating
bindings cannot clobber hand-written code, because there is none in those
crates.

**Adopted** verbatim: `mua-sys` is generated and logic-free, and is cited in
[ADR-0002](https://github.com/MUAEngine/docs/blob/main/adr/0002-rust-first-core-with-c-abi.md)
rule 2.

### One safe wrapper per `-sys` crate
`level_zero-sys` → `level_zero`. The wrapper is the single place where
invariants are documented and `unsafe` terminates.

**Adopted** as rule 3 of the same ADR. This is the pattern that keeps NFR-03
achievable in a project with five languages.

### `default-members` keeps the common build small
A workspace with fourteen crates where `cargo build` compiles four. Developer
build time is a design parameter, not an accident.

**Adopted** — directly serves goal G2 and NFR-02.

### Exact-revision pinning for forked dependencies
`rev = '9826e59a...'`, never a branch. A branch is a mutable reference and
makes builds unreproducible.

**Adopted** as NFR-08.

### A dedicated diagnostics crate
`zluda_dump` exists solely to make the system observable at the boundary.
Debugging an FFI layer without one is guesswork.

**Adopted in spirit**: the profiler (FR-53) and `make doctor` serve this role,
and an FFI trace mode belongs in `native` when the boundary grows.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| Multiple injection/redirection crates (`zluda_inject`, `zluda_redirect`, `detours-sys`) | Solving a problem we do not have — ZLUDA must intercept another process's calls. We own our call sites. |
| Implementing someone else's ABI | ZLUDA's hardest constraint. Ours is the reverse: we *define* the ABI, so we can keep it small and version it. Worth noting explicitly, because it means ZLUDA's hardest lessons do not transfer. |
| Git submodules for dependencies | Same objection as elsewhere: a clone that needs `--recursive` is a clone that fails. |

## 5 — Open question it leaves

**How much of the CUDA surface does an engine actually need?** ZLUDA
implements a vast API because it must be a drop-in replacement. MUA Engine
needs a small subset — allocation, async copy, kernel launch, streams, events —
and the survey gives no guidance on where the natural minimal boundary is. That
subset has to be discovered by writing the `2027.06` particle demo, not by
reading.
