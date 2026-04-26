# Implementation

All implementation files are available in the handoff repository:

**[https://github.com/IgoRory/sage-framework](https://github.com/IgoRory/sage-framework)**

Start with `reference-docs/implementation-plan.md` for the full step-by-step sequence.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Repository structure](#repository-structure)
- [Implementation phases](#implementation-phases)
- [Developer machine setup](#developer-machine-setup)
- [Tech stack requirements](#tech-stack-requirements)
- [Key configuration files](#key-configuration-files)
- [Adapting for a new team](#adapting-for-a-new-team)

---

## Prerequisites

- [ ] All developers have Cursor installed
- [ ] Linear project created for the team
- [ ] GitHub repository accessible to the Lead Dev with admin rights
- [ ] MCP connections available for: Linear, Notion, Microsoft 365

**Pre-implementation check:** Confirm the `.cursor/rules/` directory is at the repository root. If a `Web/cursor rules/` directory exists in the repository tree, this is likely a misplaced `.cursor/rules/` folder — verify and correct before proceeding.

---

## Repository structure

```
AGENTS.md                              — All 15 agent definitions
cursor-directory-spec/
  cursor-directory-spec.md            — Full .cursor/ directory specification
  git-worktree-spec.md                — Git worktree setup and conventions
hooks-spec/
  hooks.json                          — 12 hook definitions
  hook-scripts-spec.md               — Python script specifications
  session-manifest-schema.md         — Session manifest structure
  workflow-config.json               — Workflow configuration
prd-interviewer/                      — SKILL.md + references
prd-completeness-check/               — SKILL.md + scoring rubric
kickoff-dev-review/                   — SKILL.md + concern log template
phase-splitter/                       — SKILL.md + splitting heuristics
session-performance-evaluator/        — SKILL.md + scoring dimensions
skill-effectiveness-evaluator/        — SKILL.md + per-skill criteria
sage-intel/
  intel-recorder/                     — SKILL.md + metric definitions
  intel-advisor/                      — SKILL.md + metric definitions
playwright-spec/
  playwright-mcp-spec.md             — Playwright MCP configuration
webhook/
  webhook_receiver.py                — Linear webhook receiver
  setup_webhook_receiver.ps1         — Deploys receiver as Windows Scheduled Task
  README.md                          — Webhook setup guide
reference-docs/
  implementation-plan.md             — Full 7-phase implementation plan
  terms-of-reference.md              — Framework terms of reference
```

---

## Implementation phases

| Phase | Owner | Effort | Dependency |
|---|---|---|---|
| 1 — Repository setup | Lead Dev | ~2 hours | None |
| 2 — Developer machine setup | Lead Dev (coordinates) | ~1 hour | Phase 1 complete |
| 3 — Linear configuration | Product Manager | ~3 hours | None (parallel with Phase 2) |
| 4 — Hook script validation | Lead Dev | ~1 day | Phases 1 + 2 complete |
| 5 — SAGE Intel + SAGE Hone setup | Lead Dev | ~1 day | Phase 4 complete |
| 6 — PRD authoring setup | Product Manager | ~3 hours | Phase 3 complete |
| 7 — First live session | Full team | ~1 day | All phases complete |

**Total Lead Dev effort:** ~5–6 days · **Total Product Manager effort:** ~6 hours · **Elapsed time:** ~6–7 working days

---

## Developer machine setup

### PowerShell commands

```powershell
# Clone the repository
cd C:\Users\[your-username]\
git clone https://github.com/[your-org]/sage-framework.git
cd sage-framework

# Extract the handoff package
Expand-Archive -Path "C:\Users\[your-username]\Downloads\sage-framework-handoff.zip" -DestinationPath "." -Force

# Commit all files
git add .
git commit -m "init: SAGE framework implementation files"

# Push to GitHub
git push origin main
```

### On every developer machine

```powershell
pip install filelock --break-system-packages

[System.Environment]::SetEnvironmentVariable("LINEAR_API_KEY", "lin_api_...", "User")
[System.Environment]::SetEnvironmentVariable("NOTION_API_KEY", "secret_...", "User")
[System.Environment]::SetEnvironmentVariable("M365_ACCESS_TOKEN", "...", "User")

# Restart Cursor after setting environment variables
```

> **M365 token note:** OAuth access tokens expire (typically 1 hour). Configure a service account with token refresh. The **`skill:`** `kickoff-dev-review` skill will fail to fetch the Teams transcript if this token has expired.

### Machine setup checklist

**All developers:**
- [ ] Main clone at `C:\Users\[name]\cursor-prof\[Codebase]\`
- [ ] `C:\Sage\worktrees\` directory exists
- [ ] Pull latest `main` — confirm `.sage/` and updated `.cursor/` present
- [ ] `pip install filelock` confirmed
- [ ] `LINEAR_API_KEY`, `NOTION_API_KEY`, `M365_ACCESS_TOKEN` env vars set
- [ ] Cursor restarted after env vars set
- [ ] Linear, Notion, and Microsoft 365 MCPs connected in Cursor settings
- [ ] `python --version` confirms 3.12.x
- [ ] `node --version` confirms v24.x

**Product Manager:** Same checklist. Primary use: **`skill:`** `prd-interviewer`, **`skill:`** `prd-completeness-check`, **`skill:`** `kickoff-dev-review`, **`skill:`** `intel-advisor`.

**Lead Dev:** Same checklist, plus GitHub admin access confirmed · branch protection rule on `main` confirmed · Linear ↔ GitHub integration configured.

---

## Tech stack requirements

| Tool | Version | Role |
|---|---|---|
| Python | 3.12.x | Hook script execution |
| Node.js | v24.x | Playwright MCP agent testing |
| Cursor | Latest | Primary IDE and agent execution environment |
| Linear | — | Issue tracking and workflow state management |
| Notion | — | PRD authoring and documentation system |
| Microsoft 365 / Teams | — | Kick-off session recording and transcript retrieval |
| GitHub | — | Version control and worktrees |
| Playwright MCP | Latest | Browser-based exploratory testing in S7 |

---

## Key configuration files

### workflow-config.json

Located at `.sage/workflow-config.json`. Key sections:

- `foundationDependentConfig` — regression trigger settings
- `buildMode.batchBoundaryRules` — batch definitions per layer for Checkpoint mode
- `linearWorkflowStates` — issue status names per workflow type
- `notionMetricsPageUrl` — SAGE Intel dashboard URL (set during Phase 5)
- `releaseCalendarUrl` — Release Calendar Notion page URL (set during Phase 5)
- `notionPRDParentUrl` — PRD storage location in Notion (set during Phase 6)
- `playwrightE2ETesting` — enable/disable Playwright agent testing

### session-manifest-schema.md

Documents the complete structure of `session-manifest.md`. Key fields:

- `sessionState.foundationVerified` — set by **`agent:`** `orchestrator` after Foundation regression passes
- `phases[N].runtime.validationConfirmed` — set manually by developer at S4
- `phases[N].runtime.batches[M].confirmed` — set manually by developer in Checkpoint mode

---

## Adapting for a new team

The enforcement layer, agent specialisation, and capacity intelligence are product-agnostic. The skills contain domain-specific knowledge and must be adapted:

**Domain-specific elements:**
- **`skill:`** `prd-interviewer` — question sets reference domain-specific components, stored procedures, and data structures
- **`skill:`** `prd-completeness-check` — D5 data binding examples reference domain-specific field names
- **`skill:`** `phase-splitter` — splitting heuristics reference the codebase's layer structure
- **`skill:`** `intel-recorder` and **`skill:`** `intel-advisor` — calibration data builds automatically from real sessions

**What does not need to change:** All 12 hook scripts · Session manifest schema · `workflow-config.json` (except URL fields) · The enforcement layer structure

The first few work cycles will operate at very low confidence for **`skill:`** `intel-advisor`. By approximately 10 completed work cycles, most layer types will have enough data for moderate-confidence estimates.

---

*See also: [What is SAGE](What-is-SAGE) · [Modes](Modes) · [SAGE Hone](SAGE-Hone) · [SAGE Intel](SAGE-Intel)*
