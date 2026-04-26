# Agent Catalogue

SAGE defines fifteen purpose-built agents. Each agent owns a specific step or role within the framework — it has a defined scope, defined constraints on what it can and cannot do, and a defined output. Agents are not general-purpose assistants asked to do different things in different contexts.

The constraints in each agent definition are reinforced by the hook layer — an agent cannot exceed its defined scope through instruction alone.

---

## Table of Contents

- [Agents at a glance](#agents-at-a-glance)
- [Agent detail](#agent-detail)

---

## Agents at a glance

| Agent | Model | Role | Active during | Mode | Access |
|---|---|---|---|---|---|
| **`agent:`** `orchestrator` | claude-4.6-opus-max | Session coordination, TDD spec generation, post-merge regression, Phase Chat management (Mob) | Kick-off + between phases | Foreground | Read / Write |
| **`agent:`** `sprint-coordinator` | claude-4.6-opus-high | Sprint mode parallel lane monitoring | Phase 03 — Build Phase (Sprint only) | Background | Read only |
| **`agent:`** `dev-interview` | claude-4.6-sonnet-medium | S1 — developer interview in Plan mode | S1 | Foreground | Read only |
| **`agent:`** `implementation-planner` | claude-4.6-sonnet-medium | S2 — implementation plan and batch breakdown | S2 | Foreground | Read / Write |
| **`agent:`** `traceability-reviewer` | claude-4.6-opus-high | S3 — bidirectional traceability check | S3 | Foreground | Read only |
| **`agent:`** `validation-generator` | claude-4.6-sonnet-medium | S4 — validation mockup generation | S4 | Foreground | Read / Write |
| **`agent:`** `code-simplifier` | claude-4-sonnet | S5 — post-task simplification after every RGR cycle | S5 (auto) | Background | Read / Write |
| **`agent:`** `code-reviewer` | claude-4.6-opus-high | S6 — automated code review | S6 | Foreground | Read only |
| **`agent:`** `test-runner` | claude-4-sonnet | S7 — full test suite execution | S7 | Background | Read / Write |
| **`agent:`** `gap-analyzer` | claude-4.6-sonnet-medium | S7 — exploratory gap testing | S7 | Background | Read / Write |
| **`agent:`** `feature-doc-generator` | claude-4.6-sonnet-medium | Phase 04 — feature documentation | Phase 04 | Foreground | Read / Write |
| **`agent:`** `session-performance-evaluator` | claude-4.6-opus-max | Post-cycle performance evaluation (SAGE Hone) | Post-cycle | Background | Read / Write |
| **`agent:`** `skill-effectiveness-evaluator` | claude-4.6-opus-max | Every-5-cycle skill evaluation and update application (SAGE Hone) | Every 5 cycles | Background | Read / Write |
| **`agent:`** `intel-recorder` | claude-4.6-sonnet-medium | Collects and stores delivery telemetry after every work cycle (SAGE Intel) | Post-cycle | Background | Read / Write |
| **`agent:`** `intel-advisor` | claude-4.6-sonnet-medium | Answers planning questions using the empirical delivery dataset (SAGE Intel) | On demand | Foreground | Read only |

---

## Agent detail

### orchestrator

Primary coordination agent for all modes. In Sprint: manages kick-off sequence, generates TDD specs, monitors Foundation phase merges, triggers post-merge regression, coordinates Review & Merge. In Mob: automatically opens Phase Chats at phase transitions.

**Constraints:** Does not write implementation code. Every artifact must be machine-readable without ambiguity.

---

### sprint-coordinator

Monitors the Build Phase in Sprint mode. Reads the **`ref:`** `session-manifest` and per-lane telemetry to surface status on demand. Never takes action — observes and reports only.

**Constraints:** Strictly read-only. Never initiates a status report unprompted.

---

### dev-interview

Runs **`step:`** `S1`. Asks targeted technical questions scoped to the phase, validates and refines TDD spec scenarios, and asks the developer to choose their build mode. Operates in Plan mode — the **`hook:`** `plan-mode-enforcer` blocks all file writes.

**Produces:** `phase-N-dev-interview-summary.md`

**Constraints:** Read only. Asks questions ONLY about the current phase's scope. Always asks the developer to choose Autonomous or Checkpoint before the interview closes.

---

### implementation-planner

Runs **`step:`** `S2`. Maps every TDD scenario to a specific test file and assertion method, lists all files to create or modify, and populates phase issue tasks. In Checkpoint mode, generates batch breakdown and writes to the **`ref:`** `session-manifest`.

**Produces:** `phase-N-implementation-plan.md` · Issue tracker tasks · Batch definitions (Checkpoint mode)

**Constraints:** Every TDD scenario must map to a specific test file and assertion — no unmapped scenarios.

---

### traceability-reviewer

Runs **`step:`** `S3`. Bidirectional check between PRD and implementation plan. Read-only.

**Produces:** `phase-N-traceability-review.md` — the line `Blocker findings: N` must be preserved exactly as the **`hook:`** `manifest-step-gate` reads this format.

**Constraints:** Strictly read-only. Never modifies the PRD, implementation plan, or any other file.

---

### validation-generator

Runs **`step:`** `S4`. Produces a UI layout mockup or calculation proof depending on the phase type. Cannot set `validationConfirmed = true` — that is the developer's explicit confirmation.

**Produces:** Validation mockup HTML file

**Constraints:** Cannot set `validationConfirmed = true` in the session manifest.

---

### code-simplifier

Runs automatically after every completed task during **`step:`** `S5`. Applies simplification changes directly — no suggestion report. Runs tests after each change and reverts immediately if a test fails.

**What it looks for:** Code duplication, unnecessary complexity, naming that doesn't reflect purpose, dead code.

**Constraints:**
- Never touches test files
- Never reorders stored procedure calls, CTEs, or intermediate steps in calculation sequences
- Only touches files in the current phase's `scopedFiles` edited in the current task
- Does not create new files, split files, or move types between files

---

### code-reviewer

Runs **`step:`** `S6`. Reviews production code for quality, security, performance, and edge case handling. Read-only.

**Produces:** `phase-N-code-review.md` — the line `Critical findings: N` must be preserved exactly.

**Constraints:** Strictly read-only.

---

### test-runner

Runs **`step:`** `S7`. Executes the full TDD suite as a regression check, signals the **`agent:`** `gap-analyzer`, compiles all results, and writes the test results file.

**Produces:** `phase-N-test-results.md` containing `STATUS: PASS` or `STATUS: FAIL` on its own line — the **`hook:`** `completion-report-stop-gate` reads this line exactly.

**Constraints:** Fully automated — does not ask for human input.

---

### gap-analyzer

Runs **`step:`** `S7` alongside test-runner. Generates and executes additional test scenarios not in the TDD spec. Uses Playwright MCP for browser-based testing where enabled.

**Constraints:** Appends to `test-results.md` — never overwrites test-runner's output. Only runs Playwright when `playwrightE2ETesting: true` in `workflow-config.json`.

---

### feature-doc-generator

Runs at Phase 04 after all phases complete. Reads all session artifacts and produces a technical wiki and user guide, saved as child pages of the feature's PRD in the documentation system.

**Constraints:** Does not create documentation until all phase completion reports are posted. Technical wiki and user guide are separate documents.

---

### session-performance-evaluator

Runs the **`skill:`** `session-performance-evaluator` skill after every completed work cycle. See [SAGE Hone](SAGE-Hone) for full detail.

**Produces:** Session performance report · Linear violation issues for systematic violations

---

### skill-effectiveness-evaluator

Runs the **`skill:`** `skill-effectiveness-evaluator` skill every five work cycles. Handles the apply step when approved skill changes are ready. See [SAGE Hone](SAGE-Hone) for full detail.

**Produces (evaluation):** Staged skill diffs · Linear issues at Pending Approval
**Produces (apply):** Updated SKILL.md committed · Skill update history log entry

---

### intel-recorder

Runs the **`skill:`** `intel-recorder` skill after every completed work cycle. See [SAGE Intel](SAGE-Intel) for full detail.

**Produces:** `velocity-history.jsonl` entries · Regenerated `calibration.json` per mode · Updated SAGE Intel metrics dashboard

---

### intel-advisor

Runs the **`skill:`** `intel-advisor` skill on demand. Answers three types of planning question using the empirical delivery dataset. See [SAGE Intel](SAGE-Intel) for full detail.

> ⚡ **Product Manager or Lead Dev — Cursor**
> Type exactly: *"Please run intel-advisor — [weekly planning / release date estimate for [release name] / scope change: [feature name] added or removed]"*

---

*See also: [Skill Library](Skill-Library) · [Build Phase](Build-Phase) · [SAGE Hone](SAGE-Hone) · [SAGE Intel](SAGE-Intel)*
