<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: Flax Engine

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/FlaxEngine/FlaxEngine |
| Licence | Custom, source-available (**not** OSI-approved) |
| Language | C++ core, C# scripting |
| Read at | 2026-12-27 |
| Status | Living document |

> Flax Engine is the work of Wojciech Figat and contributors, under a custom
> source-available licence. **Read for understanding only** — no code, no
> assets, no derivation. MUA Engine is MIT.

---

## 1 — What it is, and what it optimizes for

A multi-platform 3D engine with a native C++ core, C# scripting, and a full
editor. It optimizes for **a complete product**: a user downloads it, opens the
editor, and makes a game. Everything in the repository serves that.

## 2 — How it is structured

```
Source/          engine, editor, tools, platform code
Content/         built-in assets
Development/
Flax.flaxproj    the engine's own project file
global.json
GenerateProjectFiles.bat / .sh / .command
PackageAll.bat   PackageEditor.{bat,sh,command}   PackagePlatforms.{bat,sh,command}
RegisterEngineLocation.bat
.lfsconfig       Git LFS for binary assets
CONTRIBUTING.md  CODE_OF_CONDUCT.md  SECURITY.md  ISSUE_TEMPLATE.md
```

The shape of the root tells the story: it is dominated by *packaging and
project-generation scripts*, triplicated per host platform. That is what
shipping an editor as a product costs.

## 3 — What to take

### The editor is a consumer of the engine
Flax's editor is built on the engine rather than fused into it, which keeps the
engine coherent as a library.

**Adopted and tightened:** our editor is a *sample application* using only
public API. If the editor needs something the public API cannot express, the
API is wrong — and we find that out early rather than by growing a private
back channel.

### Git LFS for binary content
`.lfsconfig` keeps binary assets out of the main object store.

**Adopted** for `samples` when it acquires real assets. `core` and `render`
should never need it; if they do, something has gone wrong.

### Community documents from day one
`CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` present and real.

**Adopted** —
[CONTRIBUTING](https://github.com/MUAEngine/docs/blob/main/CONTRIBUTING.md)
and [security policy](https://github.com/MUAEngine/docs/blob/main/process/security.md)
exist before the code does, deliberately.

### Separate packaging per target
`PackagePlatforms`, `PackageEditor` as distinct operations.

**Noted** for the release process, though we are far from needing it.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| `GenerateProjectFiles.bat` / `.sh` / `.command` and `PackageEditor` ×3 | Three scripts per operation, one per host, that must be kept in step and will not be. One `Makefile` with platform detection. This is the clearest example in the survey of the problem Make solves. |
| `Flax.flaxproj` — an engine-owned project format | Directly conflicts with goal G4. A project format means the engine owns the project; we want the project to own the engine. |
| `RegisterEngineLocation.bat` — global machine registration | An engine that installs itself into the machine cannot be embedded, and cannot have two versions side by side. |
| C# scripting with a managed runtime | Solves a problem we deferred (non-goal N3), and adds a runtime and toolchain. We expose a C ABI and let the host choose. |
| Source-available licensing | Incompatible with MIT. Read-only for us. |
| `Content/` built-in assets in the engine repository | Couples engine version to asset version and bloats every clone. |

## 5 — Open question it leaves

**How much of an engine's complexity is the editor?** Judging by the root
directory, a large fraction of Flax's engineering is packaging, project
generation and editor plumbing rather than runtime. If that ratio is typical,
non-goal N5 (no full editor initially) is worth considerably more than it looks
— it may be the single largest scope saving available to this project.
