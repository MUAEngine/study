<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: ezEngine

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/ezEngine/ezEngine |
| Licence | MIT |
| Language | C++ |
| Read at | 2026-12-27 |
| Status | Living document |

> ezEngine is the work of the ezEngine contributors, MIT licensed. Cited here
> as a source of ideas. No code is vendored or derived.

---

## 1 — What it is, and what it optimizes for

An open-source C++ game engine with an editor, aiming at general-purpose
3D game development. It optimizes for **breadth with structure**: a wide
subsystem surface held together by a disciplined module system, rather than a
narrow engine done perfectly.

Of everything surveyed, this is the closest analogue to what MUA Engine is
trying to be, and therefore the most instructive.

## 2 — How it is structured

Top level separates `Code`, `Data`, `Documentation`, `Utilities`, with CMake
presets at the root and `.clang-format` / `.clang-tidy` checked in.

`Code/` splits by role, which is the first good idea:

```
Code/
  BuildSystem/      build logic as a first-class citizen
  Engine/           the runtime
  EnginePlugins/    runtime extensions
  Editor/           the editor
  EditorPlugins/    editor extensions
  Samples/
  Tools/
  UnitTests/
  ThirdParty/
```

`Code/Engine/` is where the layering shows:

```
Foundation/           no engine concepts — containers, math, IO, threading
Core/                 engine concepts — World, ResourceManager, Input
RendererFoundation/   graphics abstraction, API-agnostic
RendererCore/         rendering features built on the abstraction
RendererDX11/         one backend
RendererVulkan/       another backend
ShaderCompilerDXC/    one shader compiler
ShaderCompilerHLSL/   another
ShaderCompilerVulkan/ another
Texture/  Utilities/  GameEngine/
```

`Foundation/` is 26 subdirectories — `Containers`, `Memory`, `SimdMath`,
`Threading`, `Profiling`, `Reflection`, `Serialization`, `Tracing`, `Types`
among them — and contains no engine concepts at all. `Core/` has
`World`, `ResourceManager`, `Input`, `Messages`, `Physics`, `Scripting`,
`WorldSerializer`.

## 3 — What to take

### The four-way renderer split
`RendererFoundation` (abstraction) / `RendererCore` (features) /
`RendererDX11`+`RendererVulkan` (backends) / `ShaderCompiler*` (per API).
Four concerns, four modules, each independently absent.

**Adopted.** `mua-rhi` / L4 rendering features / `mua-rhi-vulkan` and siblings
/ shader compilation per backend. Directly cited in
[ADR-0007](https://github.com/MUAEngine/docs/blob/main/adr/0007-rhi-and-backend-selection.md).

### Foundation that knows nothing about games
The strict rule that `Foundation` contains no engine concepts is what keeps it
reusable and testable. It is easy to state and hard to hold; ezEngine holds it.

**Adopted** as the L1/L2 boundary and enforced by the layering check in
`make lint` — because a rule that is only cultural will not survive.

### A separate shader compiler per backend
Three shader compilers is not duplication; it is the honest cost of three
bytecode formats. Pretending one compiler can serve all is how shader pipelines
become unfixable.

**Noted, not yet decided.** Deferred to a `render` ADR.

### Build logic as a module
`Code/BuildSystem/` treats the build as a thing with structure, not a pile of
CMake at the root.

**Adopted** as the [`build`](https://github.com/MUAEngine/build) repository.

### Formatter and linter configuration at the root, and a real guidelines file
`.clang-format`, `.clang-tidy` and `CodingGuidelines.md` as a document rather
than a README section.

**Adopted** — see
[coding standards](https://github.com/MUAEngine/docs/blob/main/design/coding-standards.md).

### Plugins split by host
`EnginePlugins` and `EditorPlugins` are different things with different
lifetimes and different ABI stability requirements. Conflating them is a
recurring source of pain in engines that do.

**Adopted** in the `extensions` design.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| `ez` type prefix throughout (`ezWorld`, `ezVec3`) | A workaround for C++ namespace ergonomics in a pre-modules codebase. Rust modules make it noise. The one place a prefix is justified is the C ABI (`mua_`), because C has no namespaces. |
| `Code/ThirdParty/` vendored in-tree | Makes the clone large and licence auditing manual. We resolve dependencies by lockfile. |
| `GenerateWin64vs2022.bat`, `GenerateWin64vs2026.bat`, `RunCMake.ps1`, `RunCMake.sh` | Four entry points to one build, one per platform and IDE generation, that must be kept in step. One `Makefile` with platform detection instead. |
| Inheritance-based component model | Right for a C++ engine of this generation; incompatible with the entity counts in our [performance model](https://github.com/MUAEngine/docs/blob/main/analysis/06-performance-model.md). See [ADR-0006](https://github.com/MUAEngine/docs/blob/main/adr/0006-ecs-core-with-oop-seams.md). |
| Engine owns `GameApplication` / `GameState` | Conflicts with goal G4 — the engine must not own `main()`. |

## 5 — Open question it leaves

**How do you keep three renderer backends at feature parity over years, with a
small team?** ezEngine has the structure for it, but structure is not the hard
part — sustained maintenance is, and the repository cannot show whether the
backends actually stayed level. This is risk R3, and the survey did not answer
it. Our only mitigation is sequencing: one backend until the abstraction has
been proven (`2027.03`), then the others.
