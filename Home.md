# SAGE — Semi-Autonomous Guided Execution

SAGE is a structural enforcement system for AI-assisted software delivery. It governs how the Profitability team builds features — from requirements through to production-ready code — by defining a fixed sequence of steps and mechanically blocking progression when the conditions for advancement have not been met.

This wiki is the complete documentation for the framework. It covers the workflow, the enforcement system, the AI agents and skills, the self-improving and delivery intelligence subsystems, and the setup required to operate it.

---

## Start here

| If you are... | Start with |
|---|---|
| New to SAGE | [What SAGE Is](1.1-What-SAGE-Is) → [Roles in SAGE](1.2-Roles-in-SAGE) → [The Session Lifecycle](2.1-The-Session-Lifecycle) |
| A **Product Manager** preparing a feature | [PRD Creation](3.1-PRD-Creation) → [Sprint Kick-off](3.2-Sprint-Kickoff) → [Phase Approval](3.3-Phase-Approval) |
| A **Developer** about to build | [Workflow Modes](2.2-Workflow-Modes) → [Build Steps Overview](4.0-Build-Steps-Overview) → [S1 Developer Interview](4.1-S1-Developer-Interview) |
| A **Lead Dev** setting up the framework | [Environment Setup](7.1-Environment-Setup) → [Linear Configuration](7.2-Linear-Configuration) → [External Integrations](7.3-External-Integrations) |
| Looking up a specific mechanism | [Enforcement Reference](6.2-Enforcement-Reference) · [Agent Catalogue](6.3-Agent-Catalogue) · [Skill Catalogue](6.4-Skill-Catalogue) · [Glossary](1.3-Glossary) |
| Planning a sprint or release | [SAGE Intel](5.3-SAGE-Intel) |

---

## Wiki structure

### 1. Foundation
- [What SAGE Is](1.1-What-SAGE-Is) — the framework, its layers, and what enforcement means
- [Roles in SAGE](1.2-Roles-in-SAGE) — who does what, decision ownership, scope per team
- [Glossary](1.3-Glossary) — every SAGE-specific term defined

### 2. Workflow Overview
- [The Session Lifecycle](2.1-The-Session-Lifecycle) — the full path from feature idea to merged code
- [Workflow Modes](2.2-Workflow-Modes) — Mob, Sprint, Pair, Solo: choosing and using each

### 3. Pre-Build Process
- [PRD Creation](3.1-PRD-Creation) — authoring requirements, completeness scoring, readiness
- [Sprint Kick-off](3.2-Sprint-Kickoff) — Mob and Sprint kick-off procedures, phase splitting
- [Phase Approval](3.3-Phase-Approval) — Linear approval gate, build sprint launch
- [Review, Merge, and Session Close](3.4-Review-Merge-Session-Close) — PRs, merge order, regression, archival

### 4. The Eight Build Steps
- [Build Steps Overview](4.0-Build-Steps-Overview) — S1 through S8 at a glance
- [S1 — Developer Interview](4.1-S1-Developer-Interview)
- [S2 — Implementation Plan](4.2-S2-Implementation-Plan)
- [S3 — Traceability Review](4.3-S3-Traceability-Review)
- [S4 — Plan Validation](4.4-S4-Plan-Validation)
- [S5 — Build](4.5-S5-Build)
- [S6 — Code Review](4.6-S6-Code-Review)
- [S7 — Agent Testing](4.7-S7-Agent-Testing)
- [S8 — Completion Report](4.8-S8-Completion-Report)

### 5. Post-Cycle Systems
- [SAGE Hone — Session Performance](5.1-SAGE-Hone-Session-Performance) — how agent performance is evaluated
- [SAGE Hone — Skill Improvement](5.2-SAGE-Hone-Skill-Improvement) — how AI instructions are updated
- [SAGE Intel — Delivery Metrics and Planning](5.3-SAGE-Intel) — empirical data, planning, forecasting

### 6. Reference
- [Session Manifest Reference](6.1-Session-Manifest-Reference) — the source of truth for session state
- [Enforcement Reference — All Gates](6.2-Enforcement-Reference) — every hook, what it checks, recovery
- [Agent Catalogue](6.3-Agent-Catalogue) — all 17 agents with roles and constraints
- [Skill Catalogue](6.4-Skill-Catalogue) — all 9 skills with invocation and outputs
- [Telemetry Reference](6.5-Telemetry-Reference) — event types, fields, consumers

### 7. Setup and Configuration
- [Environment Setup](7.1-Environment-Setup) — repository and developer machine prerequisites
- [Linear Configuration](7.2-Linear-Configuration) — issue states, labels, metadata
- [External Integrations](7.3-External-Integrations) — all connected tools and their status
