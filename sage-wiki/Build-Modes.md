# Build Modes

The build mode determines how the agent executes during **`step:`** `S5`. It is chosen by the developer at **`step:`** `S1` before the implementation plan is produced. It applies only to **`step:`** `S5`.

The default is **Autonomous**. Both modes use the **`agent:`** `code-simplifier` agent after each completed task.

---

## Autonomous build (default)

The agent completes all implementation tasks end-to-end without pausing for developer review. The developer's next interaction is at **`step:`** `S6` code review, after the full TDD suite has passed.

**How it works:**
1. The agent runs every red-green-refactor (RGR) cycle in sequence
2. After each task, the **`agent:`** `code-simplifier` applies simplification changes
3. When all tasks are done and tests pass, the agent writes `tdd-results.md` with `STATUS: PASS`
4. The **`hook:`** `tdd-results-gate` permits **`step:`** `S6` to begin

**When to use:** When the developer has reviewed and confirmed the implementation plan at **`step:`** `S4`.

---

## Checkpoint build

The agent builds one logical batch of tasks, runs the batch's tests, writes a batch review summary, and pauses. The developer reviews and confirms before the next batch begins.

**How it works:**
1. At **`step:`** `S2`, the **`agent:`** `implementation-planner` divides tasks into 2–4 logical batches and writes batch definitions to the **`ref:`** `session-manifest`
2. The agent builds Batch 1, runs its tests, and writes `phase-N-batch-1-review.md`
3. The agent pauses — the **`hook:`** `batch-confirmation-gate` blocks the next batch's build tool
4. The developer reviews and sets the confirmation flag:

> ⚡ **Developer — Session manifest**
> Open `session-manifest.md` → find `phases[N].runtime.batches[M-1].confirmed` → change `false` to `true` → save

5. Repeat until all batches complete

**When to use:** Unfamiliar code territory, sensitive business logic, or early framework adoption.

---

## Batch boundary rules by layer

| Layer | Batch 1 | Batch 2 | Batch 3 |
|---|---|---|---|
| Database | Schema + migrations | Core CRUD procedures | Edge case procedures + functions |
| API | Models + DAL | Service layer | Controllers + endpoints + error handling |
| UI | Component structure + data binding | State transitions + interactions | Error states + edge cases |
| Full-stack | Database layer | API layer | UI layer |

---

## Comparison

| Aspect | Autonomous | Checkpoint |
|---|---|---|
| Developer interaction during S5 | None (until S6) | After each batch |
| Speed | Faster | Slower |
| Problem detection | At S6 code review | Batch by batch |
| Hook enforcing pauses | None | **`hook:`** `batch-confirmation-gate` |

---

*See also: [Build Phase](Build-Phase) · [Hook Reference](Hook-Reference) · [Agent Catalogue](Agent-Catalogue)*
