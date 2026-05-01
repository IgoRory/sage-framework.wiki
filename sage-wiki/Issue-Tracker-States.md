# Issue Tracker States

SAGE uses the issue tracker (Linear) as the primary state machine for all workflow transitions. Hook scripts read issue states to enforce gates. The orchestrator updates issue states as workflow events occur.

---

## Feature issues

```
Backlog → PRD In Progress → PRD Under Review → Ready → Planned
```

| Status | Set by | Meaning |
|---|---|---|
| Backlog | Manual | Feature identified, not yet in specification |
| PRD In Progress | Manual | Product Manager has started the prd-interviewer process |
| PRD Under Review | Manual | PRD draft complete, undergoing team review |
| Ready | Automatic — **`skill:`** `prd-completeness-check` | PRD scored ≥ 80/100, all mockups committed, ready for planning cycle |
| Planned | Manual | Feature selected at planning cycle |

---

## Sprint phase issues

```
Pending Approval → Approved → Foundation Verified → In Progress → Build Complete → Done
```

| Status | Set by | Meaning |
|---|---|---|
| Pending Approval | Automatic — **`skill:`** `phase-splitter` at kick-off | Phase issue created, awaiting approval |
| Approved | Manual — Product Manager AND Lead Dev | Both approvers confirmed the phase breakdown |
| Foundation Verified | Automatic — **`agent:`** `orchestrator` | Dependent phases only — Foundation/Independent phases merged and passed regression |
| In Progress | Manual — Developer | Developer has opened worktree and begun the build cycle |
| Build Complete | Automatic — **`hook:`** `completion-report-stop-gate` | S8 completion report posted, all tests STATUS: PASS |
| Done | Manual — Lead Dev | PR merged to main, integration tests passed |

**Note:** Foundation Verified applies to Dependent phase issues only. Foundation and Independent phases proceed directly from Approved to In Progress.

---

## Mob / Pair / Solo phase issues

```
Pending Approval → Approved → In Progress → Build Complete → Done
```

Foundation Verified does not apply — phases are sequential with no parallel dependency structure.

---

## Skill update issues

```
Pending Approval → Approved → Applied → Rejected—recorded → Apply Failed
```

| Status | Set by | Meaning |
|---|---|---|
| Pending Approval | Automatic — **`agent:`** `skill-effectiveness-evaluator` | Skill diff staged, awaiting approver review |
| Approved | Manual — Product Manager or Lead Dev | Approver confirmed the change |
| Applied | Automatic — **`agent:`** `skill-effectiveness-evaluator` (apply step) | SKILL.md updated and committed |
| Rejected—recorded | Manual | Change rejected; suppressed for 2 evaluation cycles; written to history log |
| Apply Failed | Automatic | Webhook received but apply step failed — requires manual investigation |

---

## Violation issues

```
Needs Review → Closed
```

| Status | Set by | Meaning |
|---|---|---|
| Needs Review | Automatic — **`agent:`** `session-performance-evaluator` | Systematic violation detected; Lead Dev must review |
| Closed | Manual — Lead Dev | Violation reviewed and addressed |

---

## Labels on phase and skill update issues

Linear does not support arbitrary custom properties. SAGE uses two mechanisms instead: labels for the `mode` field, and a structured metadata block in the issue description for `worktree_path`, `diff_path`, and `evaluation_cycle`.

**Mode labels** — applied automatically by the `phase-splitter` skill at kick-off, grouped under the **SAGE Workflow Mode** label group:

| Label | Applied to |
|---|---|
| `mode:mob` | Mob phase issues |
| `mode:sprint` | Sprint phase issues |
| `mode:pair` | Pair phase issues |
| `mode:solo` | Solo phase issues |

**Skill update labels** — applied automatically by the `skill-effectiveness-evaluator` agent, grouped under the **SAGE Hone** label group:

| Label | Applied to |
|---|---|
| `skill-update` | All skill update proposal issues |
| `violation` | All systematic violation issues |

**Metadata block** — written by the creating agent to the top of the issue description. Agents and skills read these values via the Linear MCP description field:

```
---
sage_metadata:
  worktree_path: C:\Sage\worktrees\LIN-4821\phase-1\
  diff_path: .sage/skill-update-staging/LIN-512-diff.md
  evaluation_cycle: 3
---
```

Fields that do not apply to a given issue type are omitted. A Sprint phase issue carries only `worktree_path`. A skill update issue carries `diff_path` and `evaluation_cycle`. Solo phase issues carry no metadata block.

---

*See also: [Sprint Workflow](Sprint-Workflow) · [Mob Workflow](Mob-Workflow) · [SAGE Hone](SAGE-Hone) · [Phase Types](Phase-Types)*
