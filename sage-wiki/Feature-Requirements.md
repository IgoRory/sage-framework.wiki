# Phase 01 — Feature Requirements

Feature Requirements is the framework's first quality gate. Its purpose is to ensure that when the team assembles for the kick-off session, they are working from a specification that is complete, unambiguous, and machine-readable.

This phase applies to **`mode:`** `Sprint`, **`mode:`** `Mob`, and **`mode:`** `Pair`. It is async — no synchronous session required.

---

## Table of Contents

- [Starting point — initial requirements](#starting-point--initial-requirements)
- [The prd-interviewer skill](#the-prd-interviewer-skill)
- [The Product Requirements Document](#the-product-requirements-document)
- [The Component Specification](#the-component-specification)
- [Mockups and reference files](#mockups-and-reference-files)
- [The Automated Completeness Check](#the-automated-completeness-check)
- [The 48-hour review window](#the-48-hour-review-window)
- [Ready status](#ready-status)

---

## Starting point — initial requirements

The **`skill:`** `prd-interviewer` skill does not create requirements from nothing. Before the skill is invoked, the Product Manager assembles the initial requirements input: an issue tracker brief, stakeholder notes, a business case document, user feedback, or a combination. There is no mandated format for this input.

The skill takes that raw input and transforms it into a structured, scored, machine-readable specification. It presses for specificity wherever the input is vague or incomplete.

The Product Manager should not invoke the **`skill:`** `prd-interviewer` until they have enough clarity on the feature to answer specific questions about its behaviour. The skill is a structuring tool, not a discovery tool.

---

## The prd-interviewer skill

The **`skill:`** `prd-interviewer` skill is invoked in Cursor. It conducts a structured interview through nine phases — from codebase reconnaissance through to component specification — and writes the completed PRD directly to the team's documentation system via the Notion MCP connection.

The interview is iterative. The Product Manager can run the skill multiple times as the feature is refined. Each run updates the PRD in place.

> ⚡ **Product Manager — Cursor**
> Type exactly: *"Let's write a PRD for [feature name]"*

---

## The Product Requirements Document

The PRD has a defined structure. Every section that the completeness check scores must be present and must meet the specificity threshold for that dimension.

**PRD contents:**
- Feature overview and business context
- Functional requirements — written as testable acceptance criteria, not descriptions of intent
- Screen inventory — every view, modal, and state the feature introduces or modifies
- Edge cases and error states — explicit handling for boundary conditions and failure scenarios
- Out-of-scope section — what this feature deliberately does not address

**Where it lives:** Authored as a Notion page via the Notion MCP connection. The **`skill:`** `prd-completeness-check` skill and **`skill:`** `phase-splitter` skill access it directly — no export or copy-paste required.

---

## The Component Specification

The component specification is a separate Notion child page linked from the PRD. Every new or modified UI component must have an entry. Each entry requires six elements:

| Element | What it defines |
|---|---|
| Name and type | Component identifier and component type |
| Functional description | What the component does — written as a predicate, not a visual description |
| States and transitions | Every state and the trigger that causes each transition |
| User interactions | Every user action and its outcome |
| Selectable options | All valid values or options (where applicable) |
| Data binding | Specific data fields the component reads from and writes to |

A missing component specification page automatically scores D5 as 0/25, making 80/100 mathematically impossible.

---

## Mockups and reference files

Every screen in the PRD screen inventory must have a corresponding mockup file committed to the codebase repository. The **`skill:`** `prd-interviewer` skill manages this process directly in Cursor.

When the interview reaches the screen inventory section, the skill prompts the Product Manager to place mockup files into the designated folder:

```
mockups/[feature-issue-id]/[screen-name].[ext]
```

> ⚡ **Product Manager — File Explorer**
> Drag mockup files into `mockups/[feature-issue-id]/` in your local repository clone.

> ⚡ **Product Manager — Cursor**
> Type exactly: *"The mockup files are in place"*

The skill then validates every screen has a file, commits the files, records paths in the PRD, and continues the interview.

**Acceptable formats:** HTML (preferred) · PNG / JPG · PDF

---

## The Automated Completeness Check

The **`skill:`** `prd-completeness-check` skill scores the PRD and component specification across six dimensions.

> ⚡ **Product Manager — Cursor**
> Type exactly: *"Please run prd-completeness-check for [paste Notion PRD URL]"*

| Dimension | Weight | What is checked |
|---|---|---|
| D1 — Requirement coverage | 15 pts | All functional requirements present as testable acceptance criteria |
| D2 — Acceptance criteria specificity | 15 pts | Criteria are binary pass/fail testable |
| D3 — Edge and error coverage | 15 pts | Boundary conditions and failure scenarios explicitly defined |
| D4 — Mockup completeness | 15 pts | All screens have corresponding committed mockup files |
| D5 — Component specification | 25 pts | All six required elements present for every new or modified UI component |
| D6 — Out-of-scope clarity | 15 pts | What the feature does not address is explicitly stated |

**D5 carries the highest weight** because incomplete component specifications are the highest-impact failure mode in feature delivery.

**On pass (≥ 80/100):** The skill automatically sets the feature issue to Ready status.

**On fail:** A remediation report identifies each gap by dimension. Address gaps and re-run.

---

## The 48-hour review window

Once the PRD reaches Ready status, share it with the full team a minimum of 48 hours before the kick-off session.

> ⚡ **Product Manager — Teams or email**
> Share the Notion PRD link with the full team and note the planned kick-off date.

This window is for reading only — no discussion, no questions. Concerns are surfaced at the kick-off session.

---

## Ready status

Ready is set automatically by the **`skill:`** `prd-completeness-check` skill. A feature at Ready status means:
- PRD has scored ≥ 80/100
- Component specification exists and meets the six-element requirement for every component
- All mockup files are committed to the repository at the correct paths
- The feature can be selected at the next planning cycle without additional preparation

---

*See also: [Sprint Workflow](Sprint-Workflow) · [Sprint Kick-off](Sprint-Kickoff) · [Skill Library](Skill-Library)*
