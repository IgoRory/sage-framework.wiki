# SAGE Hone

SAGE Hone is the self-improving subsystem of the SAGE Framework. It observes every session via telemetry, evaluates AI performance, and proposes targeted improvements to the framework's own AI instructions based on evidence. Every change requires human approval before being applied.

---

## Table of Contents

- [What SAGE Hone owns](#what-sage-hone-owns)
- [The evaluation cycle](#the-evaluation-cycle)
- [AI performance metrics](#ai-performance-metrics)
- [Skill update workflow](#skill-update-workflow)
- [Approval routing](#approval-routing)
- [Safeguards](#safeguards)

---

## What SAGE Hone owns

**Evaluation components:**
- **`skill:`** `session-performance-evaluator` + **`agent:`** `session-performance-evaluator` — evaluates agent execution quality after every work cycle
- **`skill:`** `skill-effectiveness-evaluator` + **`agent:`** `skill-effectiveness-evaluator` — evaluates skill instructions every 5 cycles and applies approved changes

**Telemetry:**
- `telemetry.jsonl` — per-phase event log written by **`hook:`** `telemetry-logger` on every hook fire
- `workflow-telemetry.jsonl` — session-scoped aggregate across all parallel lanes
- `skill-update-history.jsonl` — permanent record of all proposed, approved, rejected, and applied changes

**Skill update machinery:**
- `.sage/skill-update-staging/` — staged skill diffs pending approval
- `.skill-update-triggers/` — trigger files written by webhook receiver on approval
- `webhook_receiver.py` — receives Linear webhook on skill update approval
- `setup_webhook_receiver.ps1` — deploys receiver as Windows Scheduled Task
- **`hook:`** `skill-update-trigger-watcher` — detects trigger files and launches apply step

---

## The evaluation cycle

### After every work cycle

The **`agent:`** `session-performance-evaluator` runs automatically when all phase issues reach Build Complete. Reads all `telemetry.jsonl` files, phase artifacts, and the **`ref:`** `session-manifest`.

**Produces:** Session performance report · Linear violation issues for systematic violations (assigned to Lead Dev)

### Every 5 work cycles

The **`agent:`** `skill-effectiveness-evaluator` runs automatically. A skill must have been invoked in at least 3 of the 5 sessions to qualify.

**Produces (if patterns found):** Proposed skill diffs staged to `.sage/skill-update-staging/` · Linear issues at Pending Approval status

---

## AI performance metrics

Collected from telemetry and PR data after every work cycle:

| Metric | What it measures | Published to |
|---|---|---|
| Agent code ratio | Agent lines added / (agent + human lines added) | Documentation system + issue tracker |
| Agent quality rate | Agent code that survived to merge without human correction | Documentation system + issue tracker |
| TDD first-pass rate | Proportion of RGR cycles where GREEN passed on first attempt | Documentation system + issue tracker |
| Hook compliance rate | Gate rejection count; whether any were systematic | Documentation system + issue tracker |
| Simplification revert rate | How often code-simplifier changes broke tests and were rolled back | Documentation system + issue tracker |
| Rework rate | Proportion of steps re-entered after initial completion | Documentation system + issue tracker |

---

## Skill update workflow

```
SAGE Hone identifies a pattern across sessions
        ↓
Proposes a specific change to a SKILL.md file
        ↓
Stages the diff in .sage/skill-update-staging/
        ↓
Creates a Linear issue at Pending Approval status
        ↓
Approver reviews and approves (or rejects) in Linear
        ↓
On approval: Linear webhook fires → webhook_receiver.py
        ↓
Trigger file written to .skill-update-triggers/
        ↓
hook: skill-update-trigger-watcher detects trigger file
        ↓
agent: skill-effectiveness-evaluator applies diff to SKILL.md
        ↓
Commits with message: skill-update([skill]): [summary]
        ↓
Updates Linear issue to Applied
        ↓
Writes to skill-update-history.jsonl
```

**On rejection:** Issue moved to Rejected—recorded. Change suppressed for 2 evaluation cycles (10 sessions).

---

## Approval routing

| Skill | Approver |
|---|---|
| **`skill:`** `prd-interviewer` | Product Manager |
| **`skill:`** `prd-completeness-check` | Product Manager |
| **`skill:`** `phase-splitter` | Lead Dev |
| All other skills | Lead Dev |

---

## Safeguards

| Safeguard | Detail |
|---|---|
| Human approval required | No change applied without a confirmed approved Linear issue |
| Evidence threshold | Minimum 3 sessions of evidence required |
| Change limits | Max 3 changes per skill per cycle · Max 5-point threshold movement per cycle |
| Suppression on rejection | Rejected changes suppressed for 2 evaluation cycles |
| Immutable audit trail | `skill-update-history.jsonl` records every proposed, approved, rejected, and applied change permanently |

---

*See also: [What is SAGE](What-is-SAGE) · [SAGE Intel](SAGE-Intel) · [Skill Library](Skill-Library) · [Hook Reference](Hook-Reference)*
