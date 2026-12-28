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
| Read at | 2026-12-27 (README level), **2026-12-28 (source level)** |
| Source read | `a000d03b` (master, 2026-12-23) and `98a8ecb2` (2022-07-25), via the mirror `maifeeulasad/mitsuba3` |
| Status | Living document |

> Mitsuba 3 is the work of the Realistic Graphics Lab at EPFL and contributors,
> copyright (c) 2017 Wenzel Jakob, BSD-3-Clause. Cited as a source of ideas.
> No code is vendored or derived.

### On using the code rather than the ideas

BSD-3-Clause is compatible with MIT and **permits** taking code, under three
conditions: the copyright notice and the licence text must be retained in any
file that carries it, and neither EPFL nor the authors may be used to endorse
this project.

Nothing here has been taken. That is a choice, not a constraint — the patterns
below are architectural, and a C++17 template-heavy renderer organised around a
tracing JIT has no line of code worth transplanting into a Rust game engine.
**Ideas transfer; this code does not.** If that ever changes, the file taking it
carries the upstream notice, and this section stops being hypothetical.

### Reading two points four years apart

`98a8ecb2` (July 2022) and `a000d03b` (December 2026) are **1,952 commits**
apart. Diffing them is the most useful thing in this teardown: it shows what a
mature, well-staffed renderer decided it had got *wrong* and rewrote — which is
worth more than any snapshot, because we are at the stage where those mistakes
are still ahead of us.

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

## 5 — What four years changed, and why it matters to us

```
include/mitsuba/core/xml.h        deleted   →  core/parser.h        added
include/mitsuba/render/kdtree-ish inline    →  render/accel.h       added
                                             + accel_{embree,metal,optix,native}.h
                                             + render/scene_ir.h    added
                                core/traverse.h  added
```

Both changes are the same change: **a neutral intermediate layer appeared
between the front end and the back ends, once there was more than one back
end.** We have four graphics backends already and are about to have a scene.
The lesson arrives exactly on time.

### 5.1 — `SceneIR`: the scene is *lowered*, not walked

`render/scene_ir.h` defines a backend-neutral description — flat vectors of
`ShapeIR`, `BlasEntry` and `InstanceEntry`, with raw pointers, strides and
column-major 3×4 affines — and `SceneIRBuilder::build(scene)` walks the scene
**once** to produce it. Embree, Metal, OptiX and the native builder then consume
the IR. None of them touches the scene graph.

The shape of the thing is worth copying:

- **Flat, not recursive.** The hierarchy is resolved during lowering; the IR is
  arrays.
- **Bucketed by what the backend cares about.** Geometry is partitioned by kind
  and visibility mask, one bucket per acceleration structure, because that is
  the grouping the hardware wants — not the grouping the author used.
- **Transforms are flattened into instances.** An `InstanceEntry` is a 3×4
  affine plus an index. The *tree* exists above the IR and nowhere inside it.
- **Move-only, with an explicit destructor** that releases the JIT handles it
  owns. The IR is a resource, not a value.

> This is the pattern MUA Engine already uses between the frame graph and the
> RHI, and the one we should use between a scene and the renderer. It is also an
> argument for invariant I2 from a codebase that arrived at it independently.

### 5.2 — The parser became a three-stage pipeline

`xml.h` was one XML reader that produced objects. `parser.h` is:

```
parse_file / parse_string / parse_dict   →  SceneNode tree    (variant-independent)
transform_upgrade / _resolve / _merge_*  →  SceneNode tree    (variant-independent)
instantiate                              →  real objects      (variant-specific, parallel)
write_file / write_string                →  back to XML
```

Five things in that pipeline are directly applicable to a scene format we have
not written yet:

| Their decision | Why it matters here |
|---|---|
| The intermediate node carries **file index and byte offset** | Error reporting that names the file and the position. Our importers already hold this line; a scene format must too |
| `transform_upgrade` is a **pipeline stage** | Scene-format versioning designed in from the start, not bolted on at the first breaking change |
| References are `Reference` (by name) then `ResolvedReference` (by index) | Two distinct property types, so an unresolved reference is a *type error* rather than a lookup that silently returns nothing |
| `merge_equivalent` and `merge_meshes` act on the IR | Deduplication before anything is instantiated, where it is cheap and reversible |
| `write_file` round-trips the IR back out | **The editor's save path, for free.** An editor that can only load is a viewer |

The round trip is the part we would most likely fail to design in. An editor
edits the intermediate representation and writes it back; it does not
reconstruct a file from live objects, because live objects have lost the things
a file needs — ordering, comments, which values were defaulted.

### 5.3 — `ParameterTable`: a flattened, dotted-key view of everything

`core/traverse.h` builds a map of every parameter in the scene by walking
`Object::traverse()` in depth-first order, keyed `"shape.0.bsdf.reflectance"`.
It supports lookup, read, write, "which object owns this key", and
`set_dirty(index)` — which marks a parameter **and its ancestors** and then
notifies the modified objects **children first**.

That is a property inspector, and it is also the undo system's data model. We
will want exactly this for the editor, and the ordering detail is the kind that
is obvious only after getting it wrong: notifying a parent before its child
means the parent recomputes from stale data.

### 5.4 — The scene has no transform tree, deliberately

`Scene` holds flat vectors partitioned by category — `m_shapes`, `m_emitters`,
`m_sensors`, `m_shapegroups` — and each `Shape` carries a single `to_world`.
There are **no parent pointers and no hierarchy**; reuse comes from one level of
instancing (`ShapeGroup` + `Instance`).

For a renderer that is right, and it is the single most useful negative result
in this teardown. A game engine cannot copy it — a gun attached to a hand, and
Virtua Cop 2's rigid segmented enemies, are hierarchy — but it tells us *where*
the hierarchy belongs:

> The transform tree is an **authoring and animation** structure. It is
> flattened into world space on the way to the renderer, once per frame, and the
> renderer never sees it.

Which makes our own glTF importer's behaviour a timing bug rather than a design
one. It flattens the node hierarchy **at import**, which is too early: that is
the hierarchy animation needs. The flattening belongs at the same place Mitsuba
puts it — in the lowering step, per frame — and the importer should preserve
what it is currently baking away.

### 5.5 — `ObjectType` is a closed enum

Fourteen categories — `Scene`, `Sensor`, `Film`, `Emitter`, `Shape`, `Texture`,
`BSDF`, `Integrator`, … — on a system whose whole identity is "everything is a
plugin". The plugins are open; the *categories* are closed.

That is ADR-0009's reviewer test reached from the other direction: a closed set
dispatches through an enum at the outermost layer, and the open-ended part sits
underneath it.

---

## 6 — Open question it leaves

**Where is the boundary between a device abstraction and a compiler?** Mitsuba
answers "compiler" and pays for it with Dr.Jit. We answer "abstraction" and will
pay for it in per-backend kernel duplication. Which cost is lower at engine
scale is genuinely unknown, and `2027.06` is where we find out — specifically,
whether maintaining CUDA and RHI-compute versions of each kernel stays tolerable
once there are more than a handful.

And a second one, from the source read:

**How much of the scene should the IR flatten?** Mitsuba's `SceneIR` flattens
everything, because an offline renderer builds it once per scene. A game
rebuilds it sixty times a second, and flattening a thousand-node hierarchy every
frame is a cost it may not want to pay — which is what incremental or cached
lowering exists to avoid, at the price of a dirty-tracking scheme that is itself
a source of bugs.

**Answered, 2026-12-28: flatten everything, every frame.** `mua-scene`'s
lowering pass measures at **0.025 µs per node**, linear — 6,000 nodes in 149 µs,
which is 0.9% of a 16 ms frame for a 500-figure crowd
([`samples/articulated`](https://github.com/MUAEngine/samples/tree/main/examples/articulated)
prints the table). The dirty-tracking scheme is not worth its own bugs at
anything near this scale, and the question can be reopened by the same
measurement if a scene ever gets large enough to change the answer.

---

## 7 — What this changes about the work in front of us

Three concrete decisions came out of this read, recorded here so the scene work
does not have to rediscover them:

1. **Keep the hierarchy at authoring time, flatten it at lowering time.** The
   scene owns a transform tree; a per-frame lowering pass produces flat draw
   items; the renderer sees only the latter.
2. **The importer should stop flattening.** glTF nodes are the hierarchy, and
   `mua-assets` currently bakes them into vertices at import — which is the
   right answer for a static prop and the wrong one for anything animated.
3. **Design the scene format's load path as parse → transform → instantiate,
   with a write-back from the intermediate form.** The editor's save path is
   the same pipeline run in reverse, and it is far cheaper to have it from the
   start than to retrofit it onto a loader that only loads.
