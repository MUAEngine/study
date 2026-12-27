<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Projects considered and set aside

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Living document |
| Date | 2026-12-27 |
| License | MIT |

The starting set for this survey was a list of previously forked repositories.
Most are unrelated to engines, graphics or GPU runtimes. They are recorded here
with a reason, so that "was this looked at?" has an answer, and so the
exclusions are visible rather than silent.

Exclusion means **not relevant to this project's design questions**. It implies
nothing about a project's quality.

---

## Not engine-related

| Project | Upstream | Reason |
|---------|----------|--------|
| awesome-android-ui | [wasabeef/awesome-android-ui](https://github.com/wasabeef/awesome-android-ui) | A curated list of Android UI libraries. Mobile UI, not engines. |
| Codex | [maifeeulasad/Codex](https://github.com/maifeeulasad/Codex) | Note-taking application, JavaScript. |
| Cream | [maifeeulasad/Cream](https://github.com/maifeeulasad/Cream) | Screen recorder, C#. |
| DesktopScreenRecorder | [maifeeulasad/DesktopScreenRecorder](https://github.com/maifeeulasad/DesktopScreenRecorder) | Screen recorder, C#. |
| docker-compose-collection | [maifeeulasad/docker-compose-collection](https://github.com/maifeeulasad/docker-compose-collection) | Compose file collection. |
| droidReverse | [maifeeulasad/droidReverse](https://github.com/maifeeulasad/droidReverse) | Android reverse-engineering tooling. |
| Duplicate-File-Finder-Console | [maifeeulasad/Duplicate-File-Finder-Console](https://github.com/maifeeulasad/Duplicate-File-Finder-Console) | File utility, C#. |
| event-scheduler | [maifeeulasad/event-scheduler](https://github.com/maifeeulasad/event-scheduler) | TypeScript scheduling app. Unrelated to job scheduling. |
| evince | [maifeeulasad/evince](https://github.com/maifeeulasad/evince) | GNOME document viewer. GPL-2.0, and licence-incompatible regardless. |
| gnome-mua-desktop | [maifeeulasad/gnome-mua-desktop](https://github.com/maifeeulasad/gnome-mua-desktop) | Desktop environment experiment. |
| hny2022 | [maifeeulasad/hny2022](https://github.com/maifeeulasad/hny2022) | CSS new-year page. |
| how-do-i-install | [maifeeulasad/how-do-i-install](https://github.com/maifeeulasad/how-do-i-install) | Installation notes. |
| iotel | [maifeeulasad/iotel](https://github.com/maifeeulasad/iotel) | IoT telemetry. |
| ipmctl | [maifeeulasad/ipmctl](https://github.com/maifeeulasad/ipmctl) | Intel persistent-memory tooling. Interesting memory hardware, no engine relevance. |
| LOLBAS | [maifeeulasad/LOLBAS](https://github.com/maifeeulasad/LOLBAS) | Security research catalogue. |
| mailman | [maifeeulasad/mailman](https://github.com/maifeeulasad/mailman) | Mailing list software. |
| node-tileserver | [maifeeulasad/node-tileserver](https://github.com/maifeeulasad/node-tileserver) | Map tile server. Tiled streaming is conceptually adjacent to asset streaming, but the domain and constraints do not transfer. |
| open-jamboard | [maifeeulasad/open-jamboard](https://github.com/maifeeulasad/open-jamboard) | Collaborative whiteboard, JavaScript. |
| qss-mua | [maifeeulasad/qss-mua](https://github.com/maifeeulasad/qss-mua) | Qt stylesheet experiments. |
| reVC assets, satapi, sof-jobs-scraper | — | Scrapers and APIs. |
| Stacks | [maifeeulasad/Stacks](https://github.com/maifeeulasad/Stacks) | Stack Overflow's web design system. Reviewed briefly for design-token structure; the web-component layer does not transfer to an immediate-mode engine UI. The token *approach* did inform our [design system](https://github.com/MUAEngine/docs/blob/main/design/design-system.md). |
| Teebay | [maifeeulasad/Teebay](https://github.com/maifeeulasad/Teebay) | E-commerce experiment. |
| tstl | [maifeeulasad/tstl](https://github.com/maifeeulasad/tstl) | TypeScript STL port. |
| reVC (the engine portion is covered) | — | Covered in [decompilations.md](teardowns/decompilations.md). |

## Adjacent but not used

| Project | Upstream | Reason |
|---------|----------|--------|
| reactos | [maifeeulasad/reactos](https://github.com/maifeeulasad/reactos) | An impressive OS reimplementation and a genuine source of Win32 knowledge. Excluded because GPL-2.0 is incompatible with MIT, so it cannot even be read closely without contamination risk for the Windows platform shim. |
| LA104 | [maifeeulasad/LA104](https://github.com/maifeeulasad/LA104) | Logic-analyser firmware. Embedded constraints, not engine constraints. |
| Jumping-Jampak | [maifeeulasad/Jumping-Jampak](https://github.com/maifeeulasad/Jumping-Jampak) | A game rather than an engine, in C#. Useful as a reminder that games ship on small engines; no architectural content. |
| Zen-C | [maifeeulasad/Zen-C](https://github.com/maifeeulasad/Zen-C) | A high-level language compiling to C. Relevant only to scripting, which is non-goal N3. |
| flex-bison-llvm-boilerplate | [maifeeulasad/flex-bison-llvm-boilerplate](https://github.com/maifeeulasad/flex-bison-llvm-boilerplate) | Compiler frontend scaffolding. Would matter if we were writing a shading language; we are not, yet. |
| uCML | [maifeeulasad/uCML](https://github.com/maifeeulasad/uCML) | Markup/config language. Possibly relevant to scene serialization later. |
| PyBindToGPUs | [maifeeulasad/PyBindToGPUs](https://github.com/maifeeulasad/PyBindToGPUs) | CUDA/C++ kernels called from Python. The binding direction is the inverse of ours (we export C, not consume from Python), so [ZLUDA](teardowns/zluda.md) covers this ground better. |
| xeus-cling | [maifeeulasad/xeus-cling](https://github.com/maifeeulasad/xeus-cling) | C++ Jupyter kernel. Interactive C++ is interesting; not an engine concern. |
| sgpp | [maifeeulasad/sgpp](https://github.com/maifeeulasad/sgpp) | Sparse-grid numerics. Scientific computing; [DLA-Future](teardowns/dla-future.md) covers the scheduling lesson. |
| reVC / quietude | [maifeeulasad/quietude](https://github.com/maifeeulasad/quietude) | AGPL-3.0, which is incompatible with MIT. Not examined. |
| Fission, FlaxEngine, FluidX3D, mitsuba3, nuklear, PowerInfer, DLA-Future, lc3-vm, ash-engine, ezEngine, SanAndreasUnity, nfsmw, ZLUDA | — | **Included** — see the [teardowns](README.md#teardowns). |

---

## A note on licence hygiene

Three projects in the original list are copyleft (`evince`, `reactos`, `quietude`)
and two are non-commercial or source-available (`FluidX3D`, `FlaxEngine`).

For the copyleft ones we **did not read the source closely**, because MUA
Engine is MIT and close reading of GPL code creates a contamination argument
that is easier to avoid than to rebut. `reactos` is the painful exclusion — it
is the best open documentation of Win32 internals there is, and we will need
Win32 knowledge for the Windows platform shim. We will use Microsoft's own
documentation instead.

For the non-commercial ones we read the architecture and took ideas only, with
no code and no assets. Ideas are not copyrightable; expression is. The
distinction is maintained deliberately and stated in each teardown.
