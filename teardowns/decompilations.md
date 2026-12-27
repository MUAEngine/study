<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: Game decompilations (reVC, nfsmw)

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/maifeeulasad/reVC · https://github.com/maifeeulasad/nfsmw |
| Licence | reVC: see upstream · nfsmw: CC0-1.0 (the decompilation only) |
| Language | C++ |
| Read at | 2026-12-27 |
| Status | Living document |

> These are community decompilation projects, the work of their respective
> contributors. They require the user's own legally obtained copy of the
> original game and distribute no assets. Cited as a source of ideas. No code
> is vendored or derived into MUA Engine.
>
> **Legal note:** decompilation projects occupy contested ground. We read them
> as historical documentation of how shipped engines were built. We take no
> code, and nothing here informs a feature that could not have been designed
> without them.

---

## 1 — What they are, and what they optimize for

Matching decompilations: reVC reconstructs GTA: Vice City's engine; nfsmw
targets Need for Speed: Most Wanted across multiple versions. Both optimize for
**exactness** — producing source that compiles to the original binary — which
is a different goal from producing good source.

## 2 — How they are structured

Mirrors of the original binaries' structure: one module per original
compilation unit, with original naming preserved even where it is poor. nfsmw
additionally handles multiple game versions in one tree.

## 3 — What to take

### What shipped engines actually looked like
These are primary sources for mid-2000s AAA engine architecture: fixed memory
pools sized at build time, manual lifetime management, platform-specific code
interleaved with logic, aggressive use of the knowledge that the target
hardware is exactly one machine.

**Taken as context, not as pattern.** The most transferable observation is how
much of that complexity existed to work around *fixed, known* hardware — and
how much of modern engine complexity exists to work around *unknown* hardware.
That is a useful lens for deciding what the RHI must abstract and what it can
assume.

### Fixed-size pools sized at build time
These engines allocated everything up front, from pools whose sizes were
known. Nothing was dynamic because nothing could afford to be.

**Partially adopted:** per-worker command buffers and arenas are pre-reserved
at startup and reset per frame (performance model, memory budget). The
constraint that produced this in 2004 — no allocation on the hot path — is
still the right constraint, for different reasons.

### Multi-version handling in one tree
nfsmw tracking several game versions simultaneously is a real engineering
problem handled explicitly rather than by branching.

**Noted** — relevant if the engine ever needs to support multiple ABI versions
concurrently.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| Matching-decompilation structure | The structure exists to match a binary, not to be good. Original naming, original file boundaries, original duplication — all preserved deliberately. |
| Global state everywhere | Universal in engines of that era, incompatible with parallel scheduling. |
| Platform code interleaved with logic | The exact thing our L1 platform layer exists to prevent. |
| Any code at all | Legally and ethically, these are read-only for us. |

## 5 — Open question it leaves

**How much engine complexity is essential versus historical?** These engines did
far less than a modern engine with far less code, on hardware thousands of times
slower. Some of the difference is genuine capability; some is accumulated
abstraction. Nothing in the survey separates the two, and the honest position is
that we do not know which category most of our own planned abstractions fall
into — which is precisely why risk R10 (premature abstraction) is on the
register and why `2027.01` exists to load-test the abstractions early.
