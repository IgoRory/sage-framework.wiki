# The Sprint Workflow

The Sprint workflow is SAGE's distributed parallel delivery mode. It is designed for features that span multiple layers of a codebase — requiring database, backend, and UI changes that can be built in parallel rather than sequentially.

The defining characteristic of Sprint is that planning happens once, collectively, before any developer starts building. By the time the parallel build begins, every developer knows exactly what they own, what they must not touch, and what quality gates they need to clear.

---

## Table of Contents

- [The four phases](#the-four-phases)
- [Phase overview](#phase-overview)
- [Phase types and build sequencing](#phase-types-and-build-sequencing)
- [What the Product Manager does](#what-the-product-manager-does)
- [Issue tracker states](#issue-tracker-states)

---

## The four phases

| Phase | Owner | Type | Duration |
|---|---|---|---|
| Phase 01 — Feature Requirements | Product Manager | Async | Variable |
| Phase 02 — Sprint Kick-off | Full team | Synchronous | ~75 min |
| Phase 03 — Build Phase | Developers (parallel) | Async | Development team's working hours |
| Phase 04 — Review & Merge | Lead Dev + Product Manager | Async | Variable |

---

## Phase overview

### Phase 01 — Feature Requirements

The Product Manager authors the PRD using the **`skill:`** `prd-interviewer` skill, commits all referenced mockup files to the repository, and runs the automated completeness check using **`skill:`** `prd-completeness-check`. The feature does not enter the planning cycle until the PRD scores 80/100 or above.

The team receives the PRD at least 48 hours before the kick-off session — reading only, no discussion during this window.

**Gate out:** PRD scores ≥ 80/100 · All mockup files committed · 48-hour review window elapsed

Full detail: [Feature Requirements](Feature-Requirements)

---

### Phase 02 — Sprint Kick-off

The only synchronous event in the Sprint workflow. The team meets to discuss the PRD, raise concerns, and agree on the phase breakdown. Three steps happen in sequence:

**Dev review (~35 min)** — Team discusses concerns on a recorded call. The **`skill:`** `kickoff-dev-review` skill fetches the transcript via Microsoft 365 MCP, categorises concerns, and asks targeted follow-up questions with the team still on the call.

**Phase breakdown (~30 min)** — The **`skill:`** `phase-splitter` skill analyses the PRD and codebase to generate candidate phases, each scored for independence. The team confirms the breakdown. Both the Product Manager and Lead Dev approve phase issues in the issue tracker before the session closes.

**Manifest generation (~10 min)** — The **`ref:`** `session-manifest` is created, phase issues are confirmed at Approved status, and git worktrees are initialised — one per phase lane.

**Gate out:** Zero unresolved conflicts · PRD ≥ 80/100 after any updates · All phase issues Approved by both Product Manager and Lead Dev · Session manifest finalised and committed

Full detail: [Sprint Kick-off](Sprint-Kickoff)

---

### Phase 03 — Build Phase

Each developer opens their assigned phase worktree in their own Cursor instance and works through the **`step:`** `S1`–**`step:`** `S8` build cycle independently. Phases run simultaneously — one developer's progress does not depend on or affect another's, because their files are structurally isolated in separate git worktrees.

The developer chooses their build mode at **`step:`** `S1` — Autonomous or Checkpoint — before the implementation plan is produced.

**Gate out:** All S8 completion reports posted · All tests `STATUS: PASS` · No unresolved Critical code review findings

Full detail: [Build Phase](Build-Phase)

---

### Phase 04 — Review & Merge

The Product Manager reviews completion reports and confirms product correctness. The Lead Dev reviews pull requests and merges in dependency order — Foundation and Independent phases first, Dependent phases after Foundation has merged and passed regression.

Integration tests run automatically after each merge. The **`agent:`** `feature-doc-generator` agent generates feature documentation from all session artifacts.

**Gate out:** All pull requests merged · Integration tests pass · Feature issues set to Done

Full detail: [Review and Merge](Review-and-Merge)

---

## Phase types and build sequencing

Not all phases in a Sprint session may begin **`step:`** `S5` build at the same time. The **`skill:`** `phase-splitter` assigns each phase one of three types:

| Phase type | Condition | S5 behaviour |
|---|---|---|
| Foundation | No upstream dependencies, has downstream consumers | Starts immediately |
| Independent | No upstream dependencies, no downstream consumers | Starts immediately |
| Dependent | Has upstream dependencies | S1–S4 unrestricted — S5 blocked until Foundation and Independent phases merge and pass regression |

After all Foundation and Independent phases merge, the **`agent:`** `orchestrator` runs the full regression suite on the main branch. If it passes, `sessionState.foundationVerified` is set to `true` and Dependent phase issues are updated to Foundation Verified status. The **`hook:`** `foundation-verified-gate` enforces this.

Full detail: [Phase Types](Phase-Types)

---

## What the Product Manager does

| Phase | Activity |
|---|---|
| Feature Requirements | Author PRD · run completeness check · share for 48-hour review |
| Sprint Kick-off | Attend synchronously · respond to follow-up questions · approve phase breakdown |
| Build Phase | Available for clarification questions · no active requirement |
| Review & Merge | Review completion reports · confirm product correctness |

---

## Issue tracker states

**Feature issues:** `Backlog` → `PRD In Progress` → `PRD Under Review` → `Ready` → `Planned`

**Sprint phase issues:** `Pending Approval` → `Approved` → `Foundation Verified` → `In Progress` → `Build Complete` → `Done`

Full detail: [Issue Tracker States](Issue-Tracker-States)

---

*See also: [Feature Requirements](Feature-Requirements) · [Sprint Kick-off](Sprint-Kickoff) · [Build Phase](Build-Phase) · [Review and Merge](Review-and-Merge) · [Phase Types](Phase-Types) · [Modes](Modes)*
