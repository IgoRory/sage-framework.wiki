# SAGE — Semi-Autonomous Guided Execution

Mob programming gave development teams something genuinely valuable — shared context, collective ownership of the code, and built-in review as a natural part of building rather than a gate at the end. The limitation was always practical: it required the whole team, in the same room, at the same keyboard, at the same time. That made it powerful for the right moment but unsuitable as an everyday delivery model.

The SAGE (Semi-Autonomous Guided Execution) Framework takes the core principles of mob programming — shared context before building, structured collaboration, continuous quality — and rebuilds them for how product teams actually work: across four flexible delivery modes — **`mode:`** `Mob`, **`mode:`** `Sprint`, **`mode:`** `Pair`, and **`mode:`** `Solo` — that range from co-located single-terminal sessions to fully distributed parallel execution, delivering features week over week, with AI handling the implementation work.

The shared context that mob programming achieved by putting everyone at one screen is achieved here through a structured pre-session artifact chain and a synchronous kick-off that aligns the team before any code is written. The collective ownership mob programming achieved through real-time collaboration is achieved here through structured execution models where every developer — whether working alongside teammates at a single terminal or independently in their own environment — traces back to the same plan, the same standards, and the same quality gates. The continuous quality mob programming achieved through constant peer observation is achieved here through a sequence of enforced gates — not instructions to follow, but structural checks that nothing can bypass.

What the framework adds beyond mob programming's original scope is an AI execution layer that handles the build work itself, **[SAGE Hone](SAGE-Hone)** — a self-improving system that observes every session, measures how the AI is performing, and continuously refines its own instructions based on evidence — and **[SAGE Intel](SAGE-Intel)** — a delivery intelligence layer that turns every session's history into planning decisions and leadership reporting.

The result is a delivery model that carries the discipline and collective quality of mob programming into everyday product development — applicable to any team, any product, any feature size, and any working model from co-located to fully distributed.

---

## Table of Contents

- [What problem does SAGE solve?](#what-problem-does-sage-solve)
- [The five layers](#the-five-layers)
- [How it differs from instructional AI approaches](#how-it-differs-from-instructional-ai-approaches)
- [Wiki navigation](#wiki-navigation)

---

## What problem does SAGE solve?

| Problem | How SAGE addresses it |
|---|---|
| AI-assisted development without structural enforcement produces inconsistent results | Twelve hook scripts enforce every step transition at the execution layer — gates cannot be bypassed by instruction |
| Distributed teams lose the collective context and quality discipline of traditional mob development | Structured pre-session artifact chain and synchronous kick-off replace physical co-location |
| Planning depends on human estimation that accumulates inaccuracy over time | SAGE Intel replaces estimation with empirical delivery data derived from completed sessions |
| No standard way to measure AI performance inside a development workflow | SAGE Hone measures agent behaviour automatically every session — agent code ratio, quality rate, compliance rate |

---

## The five layers

**1. Execution structure** — Four workflow modes and eight structured build steps (**`step:`** `S1` through **`step:`** `S8`) per phase. The scaffolding that organises how work is picked up and delivered.

**2. Enforcement** — Twelve hook scripts that gate every step transition. Steps cannot be skipped. A phase cannot be declared complete without verifiable evidence. No agent can instruct its way past a gate. See [Enforcement](Enforcement).

**3. Agent specialisation** — Fifteen purpose-built agents, each with a defined scope and defined constraints enforced at the execution layer. See [Agent Catalogue](Agent-Catalogue).

**4. SAGE Hone** — The self-improving subsystem. Observes every session via telemetry, evaluates AI performance across five dimensions, and proposes evidence-backed improvements to AI instructions — every change requires human approval before being applied. See [SAGE Hone](SAGE-Hone).

**5. SAGE Intel** — The delivery intelligence subsystem. Records empirical delivery data from every session, powers planning decisions, and publishes metrics to leadership reporting surfaces. See [SAGE Intel](SAGE-Intel).

---

## How it differs from instructional AI approaches

Most AI-assisted development approaches are instructional — they tell the AI what to do and trust it to comply. The quality of the output depends entirely on whether the agent follows its instructions.

SAGE is structural. It does not rely on an agent's willingness to comply. A phase cannot be declared complete without passing tests — not because the agent is told to run tests, but because the completion report is blocked at the file system level until a passing test results file exists. An agent cannot skip the traceability review — not because it's instructed not to, but because the manifest step gate rejects the next step's tool call until the review artifact exists.

The consistency this produces is not dependent on how well-instructed the agent is on any given session. It is a property of the system.

---

## Wiki navigation

| Section | Pages |
|---|---|
| **Modes** | [Modes](Modes) · [Sprint Workflow](Sprint-Workflow) · [Mob Workflow](Mob-Workflow) · [Pair and Solo](Pair-and-Solo) · [Build Modes](Build-Modes) |
| **Build cycle** | [Build Phase — S1 to S8](Build-Phase) · [Phase Types](Phase-Types) |
| **Enforcement** | [Enforcement](Enforcement) · [Hook Reference](Hook-Reference) |
| **Components** | [Agent Catalogue](Agent-Catalogue) · [Skill Library](Skill-Library) |
| **Subsystems** | [SAGE Hone](SAGE-Hone) · [SAGE Intel](SAGE-Intel) |
| **Operations** | [Issue Tracker States](Issue-Tracker-States) · [Implementation](Implementation) |

---

*See also: [Modes](Modes) · [SAGE Hone](SAGE-Hone) · [SAGE Intel](SAGE-Intel) · [Implementation](Implementation)*
