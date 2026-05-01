# The Mob Workflow

The Mob workflow is SAGE's co-located or synchronous screenshare delivery mode. One terminal, one Driver, sequential phase execution. The team works collectively through every phase — Navigators guide decisions while the Driver controls the agent in a single Cursor instance.

---

## Table of Contents

- [Roles](#roles)
- [The five phases](#the-five-phases)
- [Phase Chat architecture](#phase-chat-architecture)
- [SAGE Hone and SAGE Intel in Mob mode](#sage-hone-and-sage-intel-in-mob-mode)
- [Issue tracker states](#issue-tracker-states)

---

## Roles

| Role | Responsibility |
|---|---|
| Driver | Controls the keyboard and the Cursor agent. One Driver at a time. |
| Navigator(s) | Guides decisions, reads the code, catches errors before the Driver submits. |
| BA/Product | Confirms product intent and raises scope concerns. |
| QA/Observer | Reviews quality as the build progresses (optional). |

Driver rotation at phase boundaries is a best practice but is not mandatory or enforced.

---

## The five phases

| Phase | Owner | Type | Duration |
|---|---|---|---|
| Phase 01 — Feature Requirements | Product Manager | Async | Variable |
| Feature Walkthrough | Full team | Synchronous | ~1 hour |
| Phase 02 — Mob Kick-off | Full team | Synchronous | ~2 hours |
| Phase 03 — Build Phase | Driver + team | Sequential Phase Chats | Variable |
| Phase 04 — Review & Merge | Lead Dev + Product Manager | Async | Variable |

---

### Phase 01 — Feature Requirements

Identical to the Sprint workflow. Full detail: [Feature Requirements](Feature-Requirements).

---

### Feature Walkthrough

**Mandatory for Mob mode. Duration: ~1 hour. Timing: day before the Mob Kick-off.**

All participants review the Ready PRD together. Questions are raised. Everyone arrives at the Mob Kick-off already familiar with the feature. This is an active discussion — not the silent 48-hour reading window.

---

### Phase 02 — Mob Kick-off

**Duration: ~2 hours.** Three sequential steps:

**PRD discussion (~45 min)**

> ⚡ **Session host — Microsoft Teams**
> Click **Start recording** before discussion begins.

> ⚡ **Session host — Microsoft Teams**
> Click **Stop recording** when discussion reaches a natural pause. Keep team on the call.

> ⚡ **Session host — Cursor**
> Type exactly: *"Please run kickoff-dev-review for this meeting: [paste Teams meeting URL]"*

**Phase breakdown (~45 min)**

> ⚡ **Session host — Cursor**
> Type exactly: *"Please run phase-splitter for this PRD: [paste Notion PRD URL]"*

> ⚡ **Product Manager — Linear**
> For each phase issue: change status from **Pending Approval** to **Approved**

> ⚡ **Lead Dev — Linear**
> For each phase issue: change status from **Pending Approval** to **Approved**

**Session setup (~30 min)**

> ⚡ **Session host — Cursor**
> Type exactly: *"Please generate the session manifest and prepare Phase Chat prompts"*

---

### Phase 03 — Build Phase

The **`agent:`** `orchestrator` automatically opens each Phase Chat when the prior phase is complete, acknowledges the transition in the Orchestrator Chat, and manages progression via gates.

The same **`step:`** `S1`–**`step:`** `S8` step gates, hook scripts, and gate conditions apply to Mob phases as to Sprint phases. Full detail: [Build Phase](Build-Phase).

---

### Phase 04 — Review & Merge

Identical to the Sprint workflow. Full detail: [Review and Merge](Review-and-Merge).

---

## Phase Chat architecture

The Mob mode uses a multi-chat model with automatic orchestration:

- The Orchestrator Chat handles session-level coordination throughout the session
- Phase Chat N closes when **`step:`** `S8` is complete and the completion report is posted
- The Orchestrator Chat acknowledges the Phase N completion
- Phase Chat N+1 is opened automatically by the **`agent:`** `orchestrator`
- The team continues in the new Phase Chat

> ⚠️ **Open Item:** The precise technical mechanism by which the orchestrator opens a Phase Chat — whether it posts a prompt the Driver pastes, issues a command, or uses a Cursor API — was confirmed as automatic (Option C) but the exact implementation is to be defined during the build phase.

---

## SAGE Hone and SAGE Intel in Mob mode

Both subsystems operate in Mob mode with these key differences:

**SAGE Intel calibration:** Mob mode uses a separate calibration dataset (`mob_calibration.json`) that is never blended with Sprint data.

**Phase effort measurement:** In Mob mode, phase effort is measured in team-hours (number of participants × elapsed duration), not individual developer hours.

**Hook compliance rate:** In Mob mode, gate rejections reflect the Driver's behaviour as guided by the Navigators. A high rejection rate may indicate the team is moving too fast rather than an agent compliance issue.

---

## Issue tracker states

**Mob phase issues:** `Pending Approval` → `Approved` → `In Progress` → `Build Complete` → `Done`

Foundation Verified status does not apply to Mob mode — phases are sequential with no parallel dependency structures.

---

*See also: [Modes](Modes) · [Feature Requirements](Feature-Requirements) · [Build Phase](Build-Phase) · [SAGE Hone](SAGE-Hone) · [SAGE Intel](SAGE-Intel)*
