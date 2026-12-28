<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# MUA Engine — Prior-art study

> Author: **Maifee Ul Asad** · License: **MIT** · Status: **living document**

Teardowns of existing engines, renderers and GPU runtimes, read so that MUA
Engine does not rediscover what is already known.

The condensed conclusions are in
[`docs/analysis/02-prior-art.md`](https://github.com/MUAEngine/docs/blob/main/analysis/02-prior-art.md).
This repository holds the working notes behind them.

---

## Attribution

Every project studied here is the work of its own authors, under its own
licence. **We cite them as sources of ideas.**

- No upstream code is vendored into this repository or into MUA Engine.
- No MUA Engine source file is derived from any of them, unless that file says
  so explicitly and carries the upstream notice.
- Where a project is non-commercially or restrictively licensed, we have read
  it and taken nothing but understanding.

The MIT licence on *this* repository covers the analysis text, authored by
Maifee Ul Asad. It does not and cannot cover the projects described.

Every teardown states the upstream repository, its licence, and the commit or
date it was read at — because these projects move, and a note without a date is
a note about a project that no longer exists.

---

## Teardowns

| Project | Language | Licence | Teardown |
|---------|----------|---------|----------|
| ezEngine | C++ | MIT | [ezengine.md](teardowns/ezengine.md) |
| Flax Engine | C++ / C# | custom, source-available | [flax.md](teardowns/flax.md) |
| ash-engine | C++ / Qt | MIT | [ash-engine.md](teardowns/ash-engine.md) |
| FluidX3D | C++ / OpenCL | custom, non-commercial | [fluidx3d.md](teardowns/fluidx3d.md) |
| Mitsuba 3 | C++ / Python | BSD-3-Clause | [mitsuba3.md](teardowns/mitsuba3.md) — **source-level** |
| ZLUDA | Rust | Apache-2.0 / MIT | [zluda.md](teardowns/zluda.md) |
| Nuklear | C | MIT / Unlicense | [nuklear.md](teardowns/nuklear.md) |
| Fission | C++ | MIT | [fission.md](teardowns/fission.md) |
| SanAndreasUnity | C# / Unity | MIT | [sanandreasunity.md](teardowns/sanandreasunity.md) |
| PowerInfer | C++ / CUDA | MIT | [powerinfer.md](teardowns/powerinfer.md) |
| DLA-Future | C++ | BSD-3-Clause | [dla-future.md](teardowns/dla-future.md) |
| lc3-vm | C | — | [lc3-vm.md](teardowns/lc3-vm.md) |
| Game decompilations | C++ | CC0 / mixed | [decompilations.md](teardowns/decompilations.md) |

Projects considered and set aside: [EXCLUDED.md](EXCLUDED.md).

---

## Method

Each teardown answers the same five questions, in the same order, so that the
projects are comparable rather than merely described:

1. **What is it, and what was it optimizing for?** A design is only judgeable
   against its own goals.
2. **How is it structured?** Repository and module layout, with paths cited.
3. **What does it do well that we should take?**
4. **What does it do that we should not?** Including things that are right for
   that project and wrong for ours.
5. **What question does it leave open?**

Point 4 matters most. A survey that only admires its subjects produces an
engine that is a collage of other people's constraints.
