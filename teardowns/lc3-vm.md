<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: lc3-vm

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/rpendleton/lc3-vm |
| Licence | see upstream |
| Language | C |
| Read at | 2026-12-27 |
| Status | Living document |

> lc3-vm is the work of Ryan Pendleton and contributors. Cited as a source of
> ideas. No code is vendored or derived.

---

## 1 — What it is, and what it optimizes for

An LC-3 virtual machine in a few hundred lines of C. It optimizes for being
**small enough to hold entirely in your head** — a complete, working
instruction-dispatch loop with nothing extra.

It is in this survey as a counterweight. Everything else here is large.

## 2 — How it is structured

A handful of C files: memory as a flat array, registers as an array, a fetch-
decode-execute loop, and a `switch` over opcodes.

## 3 — What to take

### A dispatch loop you can fully verify by reading
The entire execution model fits on a screen. You can reason about every state
transition without tooling.

**Adopted as an aspiration for the frame loop.** The frame graph will be
complex, but the *top-level* frame loop — declare, compile, execute, present —
should be readable in one screen, with complexity pushed into named phases
rather than inlined. If `Engine::frame()` is not comprehensible at a glance,
something is in the wrong place.

### Flat arrays and integer indices
No pointers, no allocation, no indirection. State is arrays and indices into
them.

**Reinforces** the generational-handle model (invariant I3) and columnar
storage. The same instinct at a different scale.

### Completeness at small scale beats partial coverage at large scale
A working VM for a small instruction set is more useful than a half-finished VM
for a large one.

**Adopted** as the roadmap rule: every milestone ends in something runnable.
A milestone that produces only infrastructure has failed.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| Global mutable state | Fine at this scale, impossible with a work-stealing scheduler. |
| `switch`-based dispatch for everything | Does not generalize to an extensible system. |
| No error handling | A teaching artifact, not a production one. |

## 5 — Open question it leaves

**Can an engine keep a comprehensible core at all?** Every large engine in this
survey became incomprehensible as a whole, and none of them appear to have
intended that. Whether it is avoidable through discipline, or an inevitable
consequence of scope, is the question behind goal G2 — and nothing in the
survey suggests anyone has solved it.
