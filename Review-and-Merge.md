# Phase 04 — Review & Merge

Review & Merge is the final phase of the Sprint workflow. All build lanes are complete, all tests are passing, and all completion reports are posted. This phase confirms the feature is correct from a product perspective, merges all phase branches to main in dependency order, and generates feature documentation. Everything in this phase is asynchronous.

---

## Overview

Two activities happen in parallel once all completion reports are posted:

- The **Product Manager** reviews each completion report and confirms the feature is correct from a product perspective
- The **Lead Dev** reviews pull requests and merges them in dependency order

Neither needs to wait for the other.

---

## Step 1 — Product Manager review

> ⚡ **Product Manager — Linear**
> Open each phase issue → read the completion report → if the feature is correct, leave an approval comment and change the phase issue status to **Done**

If a completion report reveals a product issue — a behaviour that contradicts the PRD or a missing acceptance criterion — raise it with the Lead Dev before the PR is merged.

---

## Step 2 — Lead Dev PR review and merge

> ⚡ **Lead Dev — GitHub**
> Open the pull request for each Foundation and Independent phase → review the code → squash merge to main

After each merge, integration tests run automatically. If they pass, Dependent phase pull requests become eligible to merge.

> ⚡ **Lead Dev — GitHub**
> Once all Foundation and Independent phases have merged and integration tests pass, open each Dependent phase pull request → review → squash merge to main

**Merge strategy:** Squash and merge. One commit per phase on main.

If integration tests fail:

> ⚡ **Lead Dev — Cursor**
> Type exactly: *"Integration tests have failed after merging [phase name]. Please diagnose and suggest a fix."*

---

## Step 3 — Feature documentation (automatic)

Once all phases have merged, the **`agent:`** `feature-doc-generator` agent runs automatically and produces:

- **Technical wiki** — architecture, schema changes, API endpoints, UI components, calculation logic, integration points, validation rules, known limitations
- **User guide** — step-by-step procedures, field definitions, error messages and their meaning, permission requirements

Both saved as child pages of the feature's PRD in the documentation system. No action required.

---

## Step 4 — Feature closure

> ⚡ **Lead Dev — Linear**
> Set the feature issue status to **Done**

> ⚡ **Lead Dev — Cursor**
> Type exactly: *"Please close the SAGE session for [LIN-feature-id]"*

The **`agent:`** `orchestrator` archives the session and triggers [SAGE Hone](SAGE-Hone) and [SAGE Intel](SAGE-Intel) to run in the background.

---

## What runs automatically after closure

**Session performance evaluation** — the **`agent:`** `session-performance-evaluator` reads full session telemetry, scores the session across five dimensions, and raises Linear issues for systematic violations.

**Delivery recording** — the **`agent:`** `intel-recorder` reads session artifacts, calculates metrics, appends records to `velocity-history.jsonl`, regenerates the calibration dataset, and publishes updated metrics.

---

## Gate summary

| Condition | Required before |
|---|---|
| All S8 completion reports posted | PR review can begin |
| Foundation and Independent PRs merged | Dependent PR review can begin |
| Integration tests passing after each merge | Next phase can merge |
| All PRs merged + integration tests passing | Feature issue set to Done |

---

*See also: [Sprint Workflow](Sprint-Workflow) · [Build Phase](Build-Phase) · [SAGE Hone](SAGE-Hone) · [SAGE Intel](SAGE-Intel) · [Agent Catalogue](Agent-Catalogue)*
