# Phase 02 — Sprint Kick-off

The Sprint Kick-off is the only synchronous event in the Sprint workflow. It is the moment where the team's reading of the PRD becomes a shared technical understanding — where concerns are surfaced and resolved, the feature is broken into parallel build lanes, and every developer leaves with a clear, approved scope before any code is written.

**Duration:** ~75 minutes  
**Prerequisite:** PRD at Ready status · 48-hour review window elapsed

---

## Table of Contents

- [Before the session](#before-the-session)
- [Step 1 — Dev review (~35 min)](#step-1--dev-review-35-min)
- [Step 2 — Phase breakdown (~30 min)](#step-2--phase-breakdown-30-min)
- [Step 3 — Manifest generation (~10 min)](#step-3--manifest-generation-10-min)
- [After the session](#after-the-session)
- [Gate out](#gate-out)
- [Skills and agents active in this session](#skills-and-agents-active-in-this-session)

---

## Before the session

Two conditions must be true:
- The PRD has reached **Ready** status — scored ≥ 80/100, all mockup files committed
- The 48-hour review window has elapsed — all team members have had time to read the PRD

The kick-off is not a PRD walkthrough. It is a structured discussion of the concerns, implications, and technical questions that emerged from reading it.

---

## Step 1 — Dev review (~35 min)

> ⚡ **Session host — Microsoft Teams**
> Click **Start recording** before any discussion begins.

The team discusses the PRD openly. When the discussion reaches a natural pause:

> ⚡ **Session host — Microsoft Teams**
> Click **Stop recording**. Keep the team on the call.

> ⚡ **Session host — Cursor**
> Type exactly: *"Please run kickoff-dev-review for this meeting: [paste Teams meeting URL]"*

The **`skill:`** `kickoff-dev-review` skill fetches the transcript via Microsoft 365 MCP, categorises every concern, and surfaces targeted follow-up questions with the team still on the call.

**Concern categories:** PRD update needed · Phase implication · Codebase conflict · Clarification needed · Addressed in PRD · Out of scope · No action

After any PRD updates, the **`skill:`** `prd-completeness-check` skill runs silently to confirm the score has not dropped below 80.

---

## Step 2 — Phase breakdown (~30 min)

> ⚡ **Session host — Cursor**
> Type exactly: *"Please run phase-splitter for this PRD: [paste Notion PRD URL]"*

The **`skill:`** `phase-splitter` skill analyses the updated PRD and the actual codebase. Phases scoring below 60 for independence are flagged for team discussion.

**Phase type assignment:**

| Phase type | Condition | Effect on build sequencing |
|---|---|---|
| Foundation | No upstream dependencies, has downstream consumers | Starts immediately |
| Independent | No upstream dependencies, no downstream consumers | Starts immediately — participates in regression trigger |
| Dependent | Has upstream dependencies | S1–S4 unrestricted — S5 blocked until Foundation and Independent phases verified |

Once the team confirms the breakdown:

> ⚡ **Product Manager — Linear**
> For each phase issue: change status from **Pending Approval** to **Approved**

> ⚡ **Lead Dev — Linear**
> For each phase issue: change status from **Pending Approval** to **Approved**

The **`hook:`** `phase-approval-gate` checks both approvals — the build phase is blocked until both are recorded.

---

## Step 3 — Manifest generation (~10 min)

> ⚡ **Session host — Cursor**
> Type exactly: *"Please generate the session manifest and initialise the worktrees"*

The **`agent:`** `orchestrator` generates the **`ref:`** `session-manifest`, validates all file paths, commits the manifest to the repository, and initialises a git worktree for each phase lane at `C:\Sage\worktrees\[LIN-feature-id]\phase-N\`.

> ⚡ **Session host**
> Confirm aloud to the team that the session is ready. The call ends here.

---

## After the session

In the background, the **`agent:`** `orchestrator` generates TDD specifications for each phase lane — ready before developers open their worktrees at **`step:`** `S1`. All phase issues are at Approved status.

---

## Gate out

- Zero unresolved conflicts from the dev review
- PRD score ≥ 80/100 after any updates
- All phase issues approved by **both** Product Manager and Lead Dev
- Session manifest finalised, path-validated, and committed
- Git worktrees initialised for all phase lanes

---

## Skills and agents active in this session

| Step | Invoked by | Component | What it does |
|---|---|---|---|
| Dev review | Session host (Cursor) | **`skill:`** `kickoff-dev-review` | Processes transcript, categorises concerns, asks follow-ups, applies PRD updates |
| Dev review (auto) | Automatic | **`skill:`** `prd-completeness-check` | Silent re-check after PRD updates |
| Phase breakdown | Session host (Cursor) | **`skill:`** `phase-splitter` | Analyses PRD + codebase, generates phases with independence scores |
| Manifest generation | Session host (Cursor) | **`agent:`** `orchestrator` | Generates session manifest, validates paths, initialises worktrees, generates TDD specs |

---

*See also: [Sprint Workflow](Sprint-Workflow) · [Build Phase](Build-Phase) · [Phase Types](Phase-Types) · [Skill Library](Skill-Library) · [Agent Catalogue](Agent-Catalogue)*
