<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: SanAndreasUnity

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/GTA-ASM/SanAndreasUnity |
| Licence | MIT (the reimplementation; **not** the game assets) |
| Language | C# / Unity |
| Read at | 2026-12-27 |
| Status | Living document |

> SanAndreasUnity is the work of the GTA-ASM contributors, MIT licensed. It
> requires the user's own legally obtained copy of the original game; no assets
> are distributed. Cited as a source of ideas. No code is vendored or derived.

---

## 1 — What it is, and what it optimizes for

An open-source reimplementation of GTA: San Andreas's engine on Unity, reading
the original game's data files at runtime. It optimizes for **fidelity to an
existing asset format** — the code exists to serve data it did not define.

## 2 — How it is structured

A standard Unity project (`Assets/`, `Packages/`, `ProjectSettings/`), with
the interesting work in the asset-format readers: IMG archives, DFF models, TXD
textures, COL collision, IPL/IDE scene definitions.

## 3 — What to take

### Assets are not distributed; the loader is
The repository ships code that reads the user's own copy of the game. This is
the only lawful and ethical shape for a project like this, and it is executed
cleanly.

**Adopted as a principle:** `samples` ships only assets we can license, and the
asset pipeline is designed to read from a user-provided location rather than to
bundle content. It also reinforces why non-goal N4 declines proprietary formats.

### Archive mounting as a first-class concept
IMG archives are mounted and read by path, so the rest of the engine does not
know whether a file came from a directory or an archive.

**Adopted** as the virtual filesystem with mountable archives (FR-41). The
`Mount` trait is one of the seven OOP seams in
[ADR-0006](https://github.com/MUAEngine/docs/blob/main/adr/0006-ecs-core-with-oop-seams.md)
for exactly this reason.

### Separating scene definition from scene instance
IPL (placement) and IDE (definitions) are different files with different
lifetimes — one describes what a thing *is*, the other where instances of it
*are*.

**Adopted** in the scene serialization design (FR-11): prefab-like definitions
are separate from placement.

### Streaming a world larger than memory
The original game streams a large world on constrained hardware, and the
reimplementation has to honour that.

**Noted, not learned.** See the open question.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| Unity as the host | Not applicable, but worth stating: this project only had to reimplement *game logic and formats*, not an engine. It is a study of formats, not of engines. |
| Reverse-engineered formats as a primary input | We consume open formats (non-goal N4). |
| `Assets/` monolith | Unity's layout, not transferable. |

## 5 — Open question it leaves

**How does asset streaming actually work at scale?** This is the question we
most wanted answered and the one the project cannot answer, because the
streaming is Unity's. The hard parts — budget management, prioritization,
eviction policy, hitch avoidance — are all behind an engine boundary. Recorded
in the
[prior-art summary](https://github.com/MUAEngine/docs/blob/main/analysis/02-prior-art.md)
as unsettled.
