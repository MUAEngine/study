<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: ash-engine

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/afterthat97/ash-engine |
| Licence | MIT |
| Language | C++ / Qt 5 / OpenGL 3.3 |
| Read at | 2026-12-27 |
| Status | Living document |

> ash-engine is the work of Alex Fan (afterthat97) and contributors, MIT
> licensed. Cited as a source of ideas. No code is vendored or derived.

---

## 1 — What it is, and what it optimizes for

A cross-platform 3D engine built on Qt 5.9, OpenGL 3.3 and Assimp. Small,
readable, and complete enough to load and display a scene. It optimizes for
**comprehensibility** — it is the only project in the survey a person can read
in full.

## 2 — How it is structured

```
include/
  Core/      OpenGL/   UI/
src/         mirrors include/
3rdparty/    Assimp and friends
lib/  resources/  resources.qrc
doc/  screenshots/  deploy/
AshEngine.pro        Qt qmake project
CMakeLists.txt       and a CMake build
```

Three include directories — `Core`, `OpenGL`, `UI` — is the entire
architecture, and that is the point. The separation is exactly the one that
matters: engine concepts, graphics API, and interface.

## 3 — What to take

### Three directories is a complete architecture at this scale
`Core` / `OpenGL` / `UI` is the same separation ezEngine expresses across
nine modules. At ash-engine's scale, three is correct; the lesson is that the
*boundaries* matter and the count does not.

**Adopted as a check on ourselves:** our ten repositories need to justify
themselves against this. The justification is in
[ADR-0003](https://github.com/MUAEngine/docs/blob/main/adr/0003-polyrepo-layout.md),
and the Negative section there is written with ash-engine in mind.

### `include/` separate from `src/`
A clear public surface, visible from the directory listing.

**Adopted** in `native`: `include/` is C, self-contained, and each header
compiles alone.

### `screenshots/` in the repository
Trivial, and genuinely useful: a reader sees what the engine produces before
building it.

**Adopted** for `samples`.

### Legibility as a deliberate property
ash-engine is readable because it does not have an editor, a plugin system, a
scripting layer or a packaging pipeline. That absence is a feature.

**Taken seriously.** It is the strongest argument for non-goals N1 and N5, and
the reason every milestone must end in something runnable rather than in more
infrastructure.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| Qt as a dependency of the engine | Qt is excellent and very large, with its own build system, licensing considerations and object model. An engine core should not depend on a UI toolkit — hence `gui` links no graphics API and no toolkit. |
| OpenGL 3.3 | Deprecated on macOS, no multi-threaded recording, no modern binding model. |
| Both `AshEngine.pro` and `CMakeLists.txt` | Two builds that must agree. |
| `3rdparty/` vendored in-tree | Licence auditing by hand; clone size. |
| Graphics API named in the directory structure (`include/OpenGL`) | Bakes the API into the layout. Ours is `mua-rhi` plus per-backend crates, so a backend can be added without restructuring. |

## 5 — Open question it leaves

**Where exactly does legibility break down?** ash-engine is readable at its
size; ezEngine is not readable at its size; and nothing in the survey marks the
transition. Since MUA Engine's goal G2 is substantially about remaining
approachable, knowing where that cliff is would be valuable — and we do not
know. The nearest thing to a defence is the ten-minute clone-to-running test
(NFR-01), which at least measures the symptom.
