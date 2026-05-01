# Skill Library

Skills are reusable instruction sets that tell AI agents how to complete specific workflow-level tasks. Unlike agents — which are step-specific executors within the build cycle — skills handle workflow-level activities that are invoked deliberately by a human or triggered automatically at specific workflow events.

Eight skills are defined in the framework. Each has a defined approver who approves changes through the SAGE Hone self-improving system.

All skill source files are in `.cursor/skills/[skill-name]/SKILL.md` in the implementation repository.

---

## Table of Contents

- [Skills at a glance](#skills-at-a-glance)
- [Skill detail](#skill-detail)

---

## Skills at a glance

| Skill | Invoked by | Approver | Subsystem |
|---|---|---|---|
| **`skill:`** `prd-interviewer` | Product Manager (Cursor) | Product Manager | — |
| **`skill:`** `prd-completeness-check` | Product Manager (Cursor) · Automatic post-PRD-update | Product Manager | — |
| **`skill:`** `kickoff-dev-review` | Automatic (kick-off recording stop) | Product Manager | — |
| **`skill:`** `phase-splitter` | Automatic (after kickoff-dev-review) | Lead Dev | — |
| **`skill:`** `session-performance-evaluator` | Automatic post-cycle | Lead Dev | SAGE Hone |
| **`skill:`** `skill-effectiveness-evaluator` | Automatic every 5 cycles | Product Manager / Lead Dev | SAGE Hone |
| **`skill:`** `intel-recorder` | Automatic post-cycle | — | SAGE Intel |
| **`skill:`** `intel-advisor` | Product Manager or Lead Dev (Cursor) | — | SAGE Intel |

---

## Skill detail

### prd-interviewer

Conducts a structured interview to transform initial requirements into a complete PRD and companion component specification.

**Interview phases:** Codebase reconnaissance → Feature overview → Functional scope → Affected pages and screens → Component inventory → Component specification → Edge/empty/error states → Acceptance criteria → Out-of-scope boundaries → Mockup confirmation

**Manages mockup files in Cursor:** Instructs the PM to place files in the local repository, then commits them automatically.

**Approver:** Product Manager  
**Reference files:** `question-sets.md` · `prd-template.md` · `component-spec-template.md`

> ⚡ **Product Manager — Cursor**
> Type exactly: *"Let's write a PRD for [feature name]"*

---

### prd-completeness-check

Scores a PRD and its component specification across six dimensions. Sets the feature issue to **Ready** status automatically on pass.

| Dimension | Weight | What is checked |
|---|---|---|
| D1 — Requirement coverage | 15 pts | All functional requirements present as testable acceptance criteria |
| D2 — Acceptance criteria specificity | 15 pts | Criteria are binary pass/fail testable |
| D3 — Edge and error coverage | 15 pts | Boundary conditions and failure scenarios explicitly defined |
| D4 — Mockup completeness | 15 pts | All screens have corresponding committed mockup files |
| D5 — Component specification | 25 pts | All six required elements present for every new or modified UI component |
| D6 — Out-of-scope clarity | 15 pts | What the feature does not address is explicitly stated |

**Pass threshold:** 80/100. Cannot be overridden. A missing component specification page scores D5 as 0/25, making 80/100 mathematically impossible regardless of other dimensions.

**Approver:** Product Manager  
**Reference files:** `scoring-rubric.md`

> ⚡ **Product Manager — Cursor**
> Type exactly: *"Please run prd-completeness-check for [paste Notion PRD URL]"*

---

### kickoff-dev-review

Processes the kick-off session recording transcript, categorises every developer concern, asks targeted follow-up questions, and applies required PRD updates — with the team still on the call.

Not a pre-scripted questionnaire. Concerns emerge from the team's reading of a specific PRD.

**Concern categories:** `PRD_UPDATE` · `PHASE_IMPLICATION` · `CLARIFICATION_NEEDED` · `CODEBASE_CONFLICT` · `ADDRESSED_IN_PRD` · `OUT_OF_SCOPE` · `NO_ACTION`

**Produces:** Concern log · PRD updates (via Notion MCP) · Phase breakdown briefing note for **`skill:`** `phase-splitter`

**Approver:** Product Manager  
**Reference files:** `concern-log-template.md`

---

### phase-splitter

Analyses the updated PRD and the actual codebase to generate a recommended phase breakdown. Scores each phase for independence (0–100). Creates the **`ref:`** `session-manifest`, opens phase issues, and initialises git worktrees.

**Design principle:** A good phase has exactly one objective, is independently testable, and can be owned entirely by one developer.

**Phase type assignment:** Foundation · Independent · Dependent

**Independence scoring:** Phases scoring below 60 are flagged for team discussion before the breakdown is confirmed.

**Constraints:**
- Cannot generate phases without reading the actual codebase
- Cannot finalise the manifest if any file path is missing
- Phases below independence score 60 must be flagged, not silently included

**Approver:** Lead Dev  
**Reference files:** `splitting-heuristics.md` · `phase-breakdown-template.md`

---

### session-performance-evaluator

Evaluates agent execution quality after every completed work cycle. Reads session telemetry and phase artifacts. Surfaces systematic violations as issue tracker items for the Lead Dev.

**Evaluation dimensions:**

| Dimension | What is measured |
|---|---|
| Step compliance | Did the agent follow S1–S8 without attempting to skip steps? |
| Hook discipline | How many gate rejections occurred and were any systematic? |
| TDD cycle quality | What proportion of RGR cycles passed on the first GREEN attempt? |
| Review finding rates | How many Critical and Major findings appeared at S6 and S7? |
| Effort accuracy | How close were actual phase durations to estimated durations? |

**Approver (for skill changes):** Lead Dev  
**Reference files:** `scoring-dimensions.md`

---

### skill-effectiveness-evaluator

Analyses patterns across multiple work cycles and proposes targeted improvements to skill files. All proposals require human approval before being applied. Also handles the apply step when approved changes are ready.

**Evaluation cycle:** Every 5 completed work cycles. A skill must have been invoked in at least 3 of the 5 sessions to qualify.

**Change limits per cycle:** Maximum 3 changes per skill · Maximum 5-point threshold movement · Minimum 3 sessions of evidence · Suppression after rejection: 2 cycles (10 sessions)

**Approval routing:**

| Skill | Approver |
|---|---|
| prd-interviewer | Product Manager |
| prd-completeness-check | Product Manager |
| phase-splitter | Lead Dev |
| All other skills | Lead Dev |

**Reference files:** `per-skill-criteria.md`

---

### intel-recorder

Collects, calculates, and stores all delivery telemetry after every completed work cycle. The data collection engine of [SAGE Intel](SAGE-Intel).

**Produces:** `velocity-history.jsonl` entries (tagged with workflow mode) · `release-history.jsonl` entries · Regenerated `calibration.json` per mode · Updated SAGE Intel metrics dashboard

**Mode calibration:** Maintains separate calibration datasets per mode (`mob_calibration.json`, `sprint_calibration.json`, `pair_calibration.json`). Mob and Sprint data are never blended.

**Reference files:** `metric-definitions.md` · `notion-metrics-template.md`

---

### intel-advisor

Answers planning questions using the empirical dataset built by **`skill:`** `intel-recorder`. No human estimation used at any stage.

**Three query modes:**

| Mode | Output |
|---|---|
| Weekly planning | Recommended features to pull into the work cycle, ranked by fit |
| Release date estimation | P50 and P80 completion date with confidence band and On Track / At Risk / Delayed indicator |
| Scope change analysis | Impact of adding or removing a feature from a release |

**Confidence levels:**

| Sample count (per layer, per mode) | Confidence |
|---|---|
| Fewer than 5 | Very low — uses heuristic estimates with explicit warning |
| 5 to 9 | Moderate |
| 10 to 19 | Good |
| 20 or more | High |

**Reference files:** `metric-definitions.md` · `notion-metrics-template.md`

> ⚡ **Product Manager or Lead Dev — Cursor**
> Type exactly: *"Please run intel-advisor — [weekly planning / release date estimate for [release name] / scope change: [feature name] added or removed]"*

---

*See also: [Agent Catalogue](Agent-Catalogue) · [SAGE Hone](SAGE-Hone) · [SAGE Intel](SAGE-Intel)*
