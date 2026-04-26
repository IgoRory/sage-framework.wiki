# Pair and Solo

Pair and Solo are the framework's lightweight workflow modes. Both apply the full S1–S8 build cycle and all hook script enforcement.

---

## Pair

### Overview

Two developers working on a feature that needs more than one person but doesn't justify the full parallel session structure. No synchronous kick-off — the team reviews the PRD and phase breakdown asynchronously. Phases run sequentially.

### When to use

| Factor | Value |
|---|---|
| Estimated effort | 1–2 days |
| Developers | 2 |
| Component scope | Single or few components |
| Kick-off | Async only |
| PRD required | Yes — at Ready status |
| Feature Walkthrough | No |

### Workflow structure

1. **Feature Requirements** — Same as Sprint. Full detail: [Feature Requirements](Feature-Requirements).
2. **Async kick-off** — The Lead Dev runs the **`skill:`** `phase-splitter` asynchronously. Both developers review and approve phase issues.
3. **Build Phase** — Each developer works on their assigned phase sequentially using the S1–S8 cycle.
4. **Review & Merge** — Same as Sprint. Full detail: [Review and Merge](Review-and-Merge).

### Issue tracker states

`Pending Approval` → `Approved` → `In Progress` → `Build Complete` → `Done`

> ⚠️ **Open Item:** The Pair mode async kick-off process — specifically how the phase-splitter is invoked without a session recording — was not fully specified. The general principle (async, no synchronous session) is confirmed, but the exact invocation steps are not documented.

---

## Solo

### Overview

A single developer picking up a contained piece of work directly from the issue tracker. No kick-off, no PRD required, no parallel execution. All S1–S8 step gates apply.

### When to use

| Factor | Value |
|---|---|
| Estimated effort | Less than 1 day |
| Developers | 1 |
| Component scope | Single component, contained |
| Kick-off | None |
| PRD required | No — issue tracker item sufficient |
| Feature Walkthrough | No |

### What changes for Solo

- No session manifest required
- No phase approval gate
- No Foundation/Dependent phase structure
- **`skill:`** `prd-interviewer` and **`skill:`** `prd-completeness-check` are not invoked

### What stays the same for Solo

All eight build steps apply. The **`hook:`** `completion-report-stop-gate` is active. TDD is required. The **`agent:`** `code-reviewer` runs at **`step:`** `S6`. SAGE Hone telemetry is collected.

### Issue tracker states

`In Progress` → `Build Complete` → `Done`

---

## Choosing between Pair and Solo

| Scenario | Recommended mode |
|---|---|
| One developer, contained change | Solo |
| Two developers, medium complexity, knowledge transfer adds value | Pair |
| Feature spans multiple components | Sprint |
| Team is co-located or benefits from collective judgment | Mob |

---

*See also: [Modes](Modes) · [Build Phase](Build-Phase) · [Sprint Workflow](Sprint-Workflow)*
