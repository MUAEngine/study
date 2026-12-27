<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: Nuklear

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/Immediate-Mode-UI/Nuklear |
| Licence | MIT / Unlicense (dual) |
| Language | C (C89) |
| Read at | 2026-12-27 |
| Status | Living document |

> Nuklear is the work of Micha Mettke and the Immediate-Mode-UI contributors,
> dual MIT/Unlicense. Cited as a source of ideas. No code is vendored.

---

## 1 — What it is, and what it optimizes for

A single-header immediate-mode GUI library in ANSI C with **no dependencies at
all** — not even libc, optionally. It optimizes for *embeddability into anything*,
and it achieves that by knowing nothing about the platform or the GPU.

## 2 — How it is structured

```
nuklear.h              the amalgamated single header (generated)
src/
  nuklear_*.c          ~40 files, one per widget or concern
  nuklear_internal.h
  nuklear.h            the amalgamation source
  build.py             regenerates the single header
demo/, example/        one per backend: GL2, GL3, GL4, D3D9, D3D11, SDL, X11, GDI, …
```

The structure worth noticing: the library is developed as ~40 separate
translation units (`nuklear_buffer.c`, `nuklear_layout.c`, `nuklear_draw.c`,
`nuklear_text_editor.c`, …) and *distributed* as one generated header. Authoring
granularity and distribution granularity are decoupled by `build.py`.

The core produces a **draw command list** — or optionally converts it to vertex
buffers — and stops. Every backend in `demo/` consumes that output. No backend
is a dependency; each is an example.

## 3 — What to take

### A UI core that links no graphics API
This is the single most valuable idea in the survey for how `gui` should relate
to `render`. Nuklear emits commands; someone else draws them. The consequence is
that the UI can be tested without a GPU, retargeted without modification, and
embedded in a host that already owns the device.

**Adopted** as invariant I2 and as the `gui → render` contract. `gui` links no
graphics API; it produces draw commands that `render` consumes. This also makes
the debug UI (FR-52) work on the null backend.

### Command submission as the general inter-subsystem pattern
Having seen it work for UI, we generalized it: `core → render` and
`core → compute` are also command streams, not direct calls. This is what keeps
the layering honest and the threading tractable at once.

**Adopted** as invariant I2, generalized beyond UI.

### Caller-provided memory
Nuklear can run entirely from a fixed buffer the caller supplies, with no
allocation of its own.

**Adopted** in the arena model — per-worker command buffers are pre-reserved
and reset per frame, never grown mid-frame (performance model, memory budget).

### Authoring granularity ≠ distribution granularity
`build.py` generating `nuklear.h` from 40 files is a genuinely good idea that
most single-header libraries skip, to their cost.

**Noted.** Relevant later if we ever ship an amalgamated C header for the ABI.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| Single-header distribution | Brilliant for a UI library; hostile to incremental compilation at engine scale. One header means every change recompiles everything. We take the *decoupling*, not the packaging. |
| C89 | A portability target from a different era. We have C11 and C++20 available on every tier-1 platform. |
| Backends as examples only | Fine for a library with no opinion. An engine must ship supported backends with parity guarantees (invariant I4), not demos. |
| `.travis.yml` | Hosted CI of a previous generation, and unmaintained. We have no hosted CI at all ([ADR-0005](https://github.com/MUAEngine/docs/blob/main/adr/0005-no-github-actions-local-ci.md)). |
| Immediate mode for *all* UI | Right for debug overlays and inspectors. A full scene editor with persistent state is a harder fit, and we have not decided that case. |

## 5 — Open question it leaves

**Does immediate mode scale to a scene editor?** Nuklear demonstrates it for
tool UI, which is exactly our `2027.03` need. It does not demonstrate it for
a persistent, multi-panel, undo-capable editor, which is the `2027.12` need.
Unresolved, and deliberately deferred by non-goal N5.
