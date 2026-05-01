# Modes

SAGE provides two independent mode selections that together define how a feature is delivered.

**Workflow mode** determines the scale and structure of the work stream: how many developers are involved, whether a synchronous kick-off is required, and whether phases run in parallel or sequentially.

**Build mode** determines how the agent executes within **`step:`** `S5` — the build step — specifically whether it completes all tasks end-to-end or pauses for developer review after each logical batch.

These choices are independent. Any workflow mode can use either build mode.

---

## Table of Contents

- [Workflow modes](#workflow-modes)
- [Decision criteria](#decision-criteria)
- [Mode descriptions](#mode-descriptions)
- [Build modes](#build-modes)
- [Concurrent work streams](#concurrent-work-streams)

---

## Workflow modes

The workflow mode for a given feature is selected at the weekly planning cycle by the Product Manager and Lead Dev, based on the feature's scope, complexity, and available developer capacity.

| Mode | Execution model | Terminal | Location | Kick-off | PRD required | Feature Walkthrough |
|---|---|---|---|---|---|---|
| **`mode:`** `Mob` | Sequential phases, Driver/Navigator roles | Single | Co-located or remote screenshare | Mob Kick-off (~2 hrs) | Yes | Mandatory |
| **`mode:`** `Sprint` | Parallel worktrees, each developer independent | Multiple | Distributed | Sprint Kick-off (~75 min) | Yes | Optional |
| **`mode:`** `Pair` | Sequential phases, two developers | Multiple | Any | Async only | Yes | No |
| **`mode:`** `Solo` | Single developer | Single | Any | None | No — issue tracker item sufficient | No |

---

## Decision criteria

| Factor | Mob | Sprint | Pair | Solo |
|---|---|---|---|---|
| Work type | Feature, co-located or screenshare | Feature, multi-component | Medium complexity change | Hotfix or minor enhancement |
| Estimated effort | Any | 2+ days | 1–2 days | Less than 1 day |
| Component scope | Any | UI + API + database | Single or few components | Single component, contained |
| Developers needed | 2+ | 2–3 | 2 | 1 |
| Knowledge transfer value | High — collective judgment throughout | High — at kick-off, then independent | Moderate | Low |

---

## Mode descriptions

### Mob

The co-located or screenshare mode. One terminal, one Driver, sequential phase execution. The team works together through every phase — Navigators guide decisions while the Driver controls the agent. The Mob Kick-off is longer (~2 hours) because the phase breakdown is discussed and confirmed in full with the team present.

**Roles:** Driver (controls keyboard and agent), Navigator(s) (guides decisions), BA/Product, QA/Observer (optional). Driver rotation is a best practice but is not mandatory or enforced.

**Kick-off structure:** PRD discussion (~45 min) → Phase breakdown (~45 min) → Session setup (~30 min).

**Pre-session:** Feature Walkthrough is mandatory the day before (~1 hour). All participants review the Ready PRD together, raise questions, and arrive at kick-off prepared.

Full workflow: [Mob Workflow](Mob-Workflow)

---

### Sprint

The distributed parallel mode. Each developer owns one phase in their own Cursor instance and git worktree. After a ~75 minute Sprint Kick-off, phases run independently and asynchronously. Multiple layers of a feature build simultaneously once Foundation phases have merged and passed regression.

**Kick-off structure:** Dev review (~35 min) → Phase breakdown (~30 min) → Manifest generation (~10 min).

**Pre-session:** Feature Walkthrough is optional (~1 hour the day before).

Full workflow: [Sprint Workflow](Sprint-Workflow)

---

### Pair

Two developers working on a feature that needs more than one person but doesn't justify the full parallel session structure. No synchronous kick-off required — the team reviews the PRD and phase breakdown asynchronously before the build begins. Phases run sequentially.

Full workflow: [Pair and Solo](Pair-and-Solo)

---

### Solo

A single developer picking up a contained piece of work directly from the issue tracker. No kick-off, no PRD required, no parallel execution. The **`step:`** `S1` through **`step:`** `S8` step gates still apply — testing, code review, and the completion report stop hook are all active.

Full workflow: [Pair and Solo](Pair-and-Solo)

---

## Build modes

The build mode is chosen by the developer at **`step:`** `S1` before the implementation plan is produced. It applies to **`step:`** `S5` only. The default is Autonomous.

| Mode | Default | When to use |
|---|---|---|
| Autonomous | ✅ Yes | Developer has high confidence in the implementation plan. Agent builds end-to-end. |
| Checkpoint | No | Unfamiliar code territory, sensitive business logic, or early framework adoption. |

Full detail: [Build Modes](Build-Modes)

---

## Concurrent work streams

Work streams using different modes can run simultaneously. A Sprint feature build does not block a developer from running a Solo hotfix. Each work stream is structurally isolated — its own issue tracker project, git worktrees (Sprint/Pair), and **`ref:`** `session-manifest`.

---

*See also: [Sprint Workflow](Sprint-Workflow) · [Mob Workflow](Mob-Workflow) · [Pair and Solo](Pair-and-Solo) · [Build Modes](Build-Modes) · [Build Phase](Build-Phase)*
