# Phase 03 — Build Phase

The Build Phase is where the feature is built. Each developer works independently in their own Cursor instance, pointed at their own git worktree, running the same eight-step build cycle. Steps are not instructions to follow — they are structural gates enforced by hook scripts. A step cannot be skipped, and a phase cannot be declared complete without evidence that every gate has been cleared.

This page documents the S1–S8 build cycle that applies to all workflow modes.

---

## Table of Contents

- [Starting a phase](#starting-a-phase)
- [S1 — Dev interview](#s1--dev-interview)
- [S2 — Implementation plan](#s2--implementation-plan)
- [S3 — Traceability review](#s3--traceability-review)
- [S4 — Plan validation](#s4--plan-validation)
- [S5 — Build](#s5--build)
- [S6 — Code review](#s6--code-review)
- [S7 — Agent testing](#s7--agent-testing)
- [S8 — Completion report](#s8--completion-report)
- [Dependent phase sequencing](#dependent-phase-sequencing)
- [Gate summary](#gate-summary)

---

## Starting a phase

> ⚡ **Developer — Cursor**
> Open Cursor, navigate to your assigned worktree at `C:\Sage\worktrees\[LIN-feature-id]\phase-N\`, and type exactly: *"Please begin S1 dev interview for phase [N]"*

If the phase issue is not yet at Approved status, the **`hook:`** `phase-approval-gate` blocks the session from starting.

---

## S1 — Dev interview

The **`agent:`** `dev-interview` agent runs in Plan mode. File writes are structurally blocked — the **`hook:`** `plan-mode-enforcer` rejects any file-write tool call during this step. The agent asks targeted technical questions about the phase, refines TDD spec scenarios, and asks the developer to choose their build mode.

**Gate in:** Phase issue at Approved status  
**Produces:** `phase-N-dev-interview-summary.md`  
**Gate out:** Dev interview summary must exist before S2 can start

> ⚡ **Developer — Cursor**
> When prompted, type exactly: *"Autonomous build"* or *"Checkpoint build"*

---

## S2 — Implementation plan

The **`agent:`** `implementation-planner` agent maps every TDD scenario to a specific test file and assertion method, lists all files to create or modify, and populates phase issue tasks. In Checkpoint build mode, it generates the batch breakdown and writes batch definitions to the **`ref:`** `session-manifest`.

**Gate in:** S1 complete — dev interview summary exists  
**Produces:** `phase-N-implementation-plan.md` · Issue tracker tasks  
**Gate out:** Implementation plan must exist before S3 can start

> ⚡ **Developer — Cursor**
> Review the implementation plan. If correct, type: *"The implementation plan looks correct, please proceed to S3"*.

---

## S3 — Traceability review

The **`agent:`** `traceability-reviewer` agent runs a bidirectional check between the PRD and the implementation plan. The agent is read-only — it cannot modify any file.

**Gate in:** S2 complete  
**Produces:** `phase-N-traceability-review.md`  
**Gate out:** Zero Blocker findings required before S4 can start

| Severity | Definition | Gate impact |
|---|---|---|
| Blocker | Requirement with no implementation coverage, or implementation contradicting a requirement | Must reach zero before S4 |
| Major | Ambiguous mapping or scope extension without justification | Should be resolved or deferred |
| Minor | Naming inconsistencies or structural suggestions | Logged only |

If Blockers are found:

> ⚡ **Developer — Cursor**
> Address each Blocker, then type: *"Blockers resolved, please re-run traceability review"*

---

## S4 — Plan validation

The **`agent:`** `validation-generator` agent produces a validation mockup — either an HTML layout mockup or a calculation proof. The developer must explicitly confirm the mockup before **`step:`** `S5` can begin.

**Gate in:** S3 complete, zero Blocker findings  
**Produces:** Validation mockup HTML file  
**Gate out:** Developer must set `validation_confirmed = true` in the **`ref:`** `session-manifest` — this cannot be auto-set

> ⚡ **Developer — Session manifest**
> Open `[SESSION_ROOT]/session-manifest.md` → find `phases[N].runtime.validationConfirmed` → change `false` to `true` → save the file

---

## S5 — Build

The build agent runs the red-green-refactor cycle for each task. The **`agent:`** `code-simplifier` agent runs automatically after each completed task.

**Gate in:** All required reference files read (confirmed in telemetry) AND `validation_confirmed = true`  
**Produces:** Source code · `phase-N-tdd-results.md`  
**Gate out:** `tdd-results.md` must contain `STATUS: PASS` before S6 can start

**In Autonomous build mode:** No developer action required during S5.

**In Checkpoint build mode:** The agent pauses after each batch:

> ⚡ **Developer — Session manifest**
> After reviewing `phase-N-batch-M-review.md`, open the session manifest → find `phases[N].runtime.batches[M-1].confirmed` → change `false` to `true` → save the file

---

## S6 — Code review

The **`agent:`** `code-reviewer` agent checks for quality, security, performance, and edge case handling. Read-only.

**Gate in:** `tdd-results.md` contains `STATUS: PASS` (enforced by **`hook:`** `tdd-results-gate`)  
**Produces:** `phase-N-code-review.md`  
**Gate out:** Zero Critical findings required before S7 can start

If Critical findings are surfaced:

> ⚡ **Developer — Cursor**
> Address each Critical finding, then type: *"Critical findings resolved, please re-run code review"*

---

## S7 — Agent testing

The **`agent:`** `test-runner` agent runs the full TDD suite. The **`agent:`** `gap-analyzer` agent runs exploratory testing on scenarios not covered in the TDD spec. Both are fully automated.

**Gate in:** `code-review.md` has Critical findings: 0 (enforced by **`hook:`** `code-review-gate`)  
**Produces:** `phase-N-test-results.md`  
**Gate out:** `test-results.md` must contain `STATUS: PASS` before S8 can start

If tests fail:

> ⚡ **Developer — Cursor**
> Review the failing scenarios and instruct the agent to address them, then type: *"Please re-run agent testing"*

---

## S8 — Completion report

The **`agent:`** `orchestrator` generates the completion report. The **`hook:`** `completion-report-stop-gate` fires when the agent tries to end its turn and blocks if `test-results.md` does not exist with `STATUS: PASS`. There is no code path around this check.

**Gate in:** `test-results.md` contains `STATUS: PASS`  
**Produces:** `phase-N-completion-report.md` · Phase handoff document  
**Gate out:** Phase issue set to Build Complete in issue tracker (auto-set by stop hook)

> ⚡ **Developer — Cursor**
> Type exactly: *"Please post the completion report to the Linear phase issue"*

---

## Dependent phase sequencing

Dependent phases may complete S1–S4 before Foundation and Independent phases have merged. **`step:`** `S5` is the only step blocked.

When a developer in a Dependent phase completes **`step:`** `S4` and Foundation phases have not yet merged:

> ⚡ **Developer — Cursor**
> Type exactly: *"S4 is complete. I will wait for Foundation phases to merge before starting S5."*

The **`hook:`** `foundation-verified-gate` automatically blocks **`step:`** `S5` until `sessionState.foundationVerified = true`. The **`agent:`** `orchestrator` sets this flag after regression passes. No further developer action required.

---

## Gate summary

| Step | Gate in | Enforcing hook | Gate out |
|---|---|---|---|
| S1 Dev interview | Phase issue at Approved | **`hook:`** `phase-approval-gate` | dev-interview-summary.md exists |
| S2 Implementation plan | S1 complete | **`hook:`** `manifest-step-gate` | implementation-plan.md exists |
| S3 Traceability review | S2 complete | **`hook:`** `manifest-step-gate` | Zero Blocker findings |
| S4 Plan validation | Zero Blockers | **`hook:`** `manifest-step-gate` | validation_confirmed = true (manual) |
| S5 Build | References read + validation confirmed | **`hook:`** `required-references-gate` · **`hook:`** `validation-confirmed-gate` · **`hook:`** `foundation-verified-gate` | tdd-results.md STATUS: PASS |
| S6 Code review | tdd-results STATUS: PASS | **`hook:`** `tdd-results-gate` | Zero Critical findings |
| S7 Agent testing | Zero Critical findings | **`hook:`** `code-review-gate` | test-results.md STATUS: PASS |
| S8 Completion report | test-results STATUS: PASS | **`hook:`** `completion-report-stop-gate` | Phase issue set to Build Complete |

---

*See also: [Sprint Workflow](Sprint-Workflow) · [Mob Workflow](Mob-Workflow) · [Build Modes](Build-Modes) · [Phase Types](Phase-Types) · [Enforcement](Enforcement) · [Hook Reference](Hook-Reference) · [Agent Catalogue](Agent-Catalogue)*
