<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Teardown: DLA-Future

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Upstream | https://github.com/eth-cscs/DLA-Future |
| Licence | BSD-3-Clause |
| Language | C++ |
| Read at | 2026-12-27 |
| Status | Living document |

> DLA-Future is the work of ETH Zurich / CSCS and contributors, BSD-3-Clause.
> Cited as a source of ideas. No code is vendored or derived.

---

## 1 — What it is, and what it optimizes for

A distributed linear-algebra library built on task-based asynchronous execution
(via `pika`, descended from HPX). It optimizes for **keeping heterogeneous
compute resources busy** — many CPU cores and multiple GPUs, across nodes —
by expressing work as a dependency graph of tasks with explicit data
dependencies, rather than as a sequence of synchronized phases.

That is the frame graph's problem, stated in HPC terms.

## 2 — How it is structured

```
include/  src/  test/
miniapp/        small standalone programs, each exercising one algorithm
external/  cmake/  spack/  ci/  scripts/
doc/
BUILD.md  DOCUMENTATION.md  RELEASE_PROCEDURE.md  CHANGELOG.md  CITATION.cff
.clang-format  .cmake-format.py  .codecov.yml  .git-blame-ignore-revs
```

The process documents are the striking part: `BUILD.md`, `DOCUMENTATION.md`,
`RELEASE_PROCEDURE.md` and `CHANGELOG.md` as separate first-class files, plus
`CITATION.cff`. This is a research-software culture where reproducibility is
a requirement rather than an aspiration, and it shows in the repository layout.

## 3 — What to take

### Work is a dependency graph, not a phase sequence
Tasks declare what they read and write; the runtime derives the ordering and
schedules whatever is ready. The scheduler extracts parallelism the programmer
did not have to find.

**Adopted** as the frame graph (FR-03) and the job system (FR-02). Our systems
declare component access — read/write per component type — and the scheduler
derives the dependency edges and *refuses to run two writers of the same
component concurrently*. This turns a data race from a heisenbug into a
startup-time scheduling error, which is the single most valuable property we
took from this survey.

### `miniapp/` — one small program per algorithm
Each is standalone, runnable and benchmarkable, and serves as both example and
performance regression test.

**Adopted** as the `samples` repository's structure, and as the reason
benchmarks accompany subsystems at merge time (NFR-11) rather than arriving
later.

### Process documents as first-class files
A separate `RELEASE_PROCEDURE.md` makes releasing a repeatable procedure rather
than institutional memory — which matters enormously with a bus factor of one
(risk R9).

**Adopted:** our
[release process](https://github.com/MUAEngine/docs/blob/main/process/release-process.md),
[documentation standards](https://github.com/MUAEngine/docs/blob/main/design/documentation-standards.md)
and [versioning](https://github.com/MUAEngine/docs/blob/main/process/versioning.md)
are separate documents for this reason.

### `.git-blame-ignore-revs`
Keeps bulk reformatting from destroying `git blame`. A small file that preserves
a lot of history.

**Adopted** — to be added when the first bulk reformat happens.

## 4 — What not to take

| Pattern | Why not for us |
|---------|----------------|
| `pika` / HPX as the task runtime | A large C++ runtime dependency aimed at distributed execution. Our scheduler is single-node and in Rust. |
| Distributed execution (MPI) | Out of scope entirely; a game engine is single-node. |
| `spack/` packaging | HPC-specific. |
| Codecov and hosted CI configuration | We have no hosted CI ([ADR-0005](https://github.com/MUAEngine/docs/blob/main/adr/0005-no-github-actions-local-ci.md)). |

## 5 — Open question it leaves

**What is the right task granularity for a 16 ms frame?** DLA-Future's tasks
are large — matrix tiles, milliseconds each — so a few microseconds of
scheduling overhead is free. An engine's jobs may be microseconds, where a 1 µs
scheduling cost is a significant fraction. Our budget (< 1 µs per job,
< 200 ns per parallel-for chunk) is an educated guess taken from this gap, and
`bench-jobs` in `2027.01` is specifically designed to test it.
