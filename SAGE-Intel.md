# SAGE Intel

SAGE Intel is the delivery intelligence subsystem of the SAGE Framework. It records empirical delivery data from every session, builds an ever-growing dataset, and uses that dataset to answer planning questions with increasing accuracy over time.

---

## Table of Contents

- [What SAGE Intel owns](#what-sage-intel-owns)
- [Metrics collected](#metrics-collected)
- [The intel-advisor query modes](#the-intel-advisor-query-modes)
- [Confidence levels](#confidence-levels)
- [Mode-specific calibration](#mode-specific-calibration)
- [Reporting surfaces](#reporting-surfaces)
- [Why this matters for leadership](#why-this-matters-for-leadership)

---

## What SAGE Intel owns

**Collection and storage:**
- **`skill:`** `intel-recorder` + **`agent:`** `intel-recorder` — collects, calculates, and stores delivery telemetry after every work cycle
- `velocity-history.jsonl` — one record per completed phase, tagged with workflow mode
- `release-history.jsonl` — one record per completed release
- `calibration.json` — regenerated after every cycle; separate datasets per mode

**Query and application:**
- **`skill:`** `intel-advisor` + **`agent:`** `intel-advisor` — answers planning questions on demand

**Reference materials:**
- **`ref:`** `metric-definitions` — authoritative definitions for all metrics
- **`ref:`** `notion-metrics-template` — structure for the SAGE Intel metrics dashboard
- Release Calendar (Notion) — source for planned release dates used in forecasting

---

## Metrics collected

### Phase execution

| Metric | Published |
|---|---|
| Phase effort accuracy | Documentation system + issue tracker |
| Phase cycle time | Documentation system + issue tracker |
| Parallel execution efficiency (Sprint only) | Documentation system + issue tracker |

### Code quality and AI contribution

| Metric | Published |
|---|---|
| Agent code ratio | Documentation system + issue tracker |
| Agent quality rate | Documentation system + issue tracker |

### Approval and coordination

| Metric | Published |
|---|---|
| Approval turnaround | **Internal only** — never published to leadership |
| PR review duration | Internal |

### Feature and release

| Metric | Published |
|---|---|
| Feature cycle time | Documentation system + issue tracker |
| Release date accuracy | Documentation system |
| Scope delivery rate | Documentation system |

---

## The intel-advisor query modes

### Weekly planning

> ⚡ **Product Manager or Lead Dev — Cursor**
> Type exactly: *"Please run intel-advisor — weekly planning"*

**Output:** Recommended features ranked by fit given developer availability and in-flight work.

### Release date estimation

> ⚡ **Product Manager or Lead Dev — Cursor**
> Type exactly: *"Please run intel-advisor — release date estimate for [release name]"*

**Output:** P50 and P80 estimated completion date with a confidence band and **On Track / At Risk / Delayed** indicator.

### Scope change analysis

> ⚡ **Product Manager or Lead Dev — Cursor**
> Type exactly: *"Please run intel-advisor — scope change: [feature name] added or removed"*

**Output:** For a feature added — revised P50/P80 and what needs to move out. For a feature removed — revised estimates and what could fill the capacity.

---

## Confidence levels

| Sample count (per layer, per mode) | Confidence | Behaviour |
|---|---|---|
| Fewer than 5 | Very low | Uses heuristic estimates with explicit warning |
| 5 to 9 | Moderate | Uses velocity history with low confidence flag |
| 10 to 19 | Good | Uses velocity history with moderate confidence flag |
| 20 or more | High | Full empirical estimates, narrow confidence band |

---

## Mode-specific calibration

| File | Mode |
|---|---|
| `mob_calibration.json` | Mob |
| `sprint_calibration.json` | Sprint |
| `pair_calibration.json` | Pair |

Mob and Sprint data are never blended. Mob phases are measured in team-hours (participants × elapsed duration) — not comparable to single-developer hours used in Sprint.

---

## Reporting surfaces

| Surface | Audience | What appears |
|---|---|---|
| SAGE Intel metrics dashboard (Notion) | Leadership | Agent code ratio trend, release date accuracy, feature cycle time, scope delivery rate, velocity trend |
| Issue tracker metric comments | Lead Dev + Developers | Phase effort accuracy, agent code ratio, hook compliance rate, TDD first-pass rate |
| intel-advisor query outputs | Product Manager + Lead Dev | Planning recommendations, P50/P80 release dates, scope change impact |

---

## Why this matters for leadership

**SAGE Intel is the first development framework component that measures AI performance objectively.** The agent code ratio, TDD first-pass rate, and hook compliance rate don't exist in a traditional development workflow. A team using SAGE can answer: what proportion of your production code was AI-written? Is that proportion growing? Is AI-written code surviving to merge more frequently this quarter than last?

**Release forecasting without estimation.** No story points. No planning poker. The intel-advisor derives every estimate from completed delivery history. P50 and P80 dates are statistical summaries of what the team has actually delivered — not opinions.

---

*See also: [What is SAGE](What-is-SAGE) · [SAGE Hone](SAGE-Hone) · [Skill Library](Skill-Library) · [Agent Catalogue](Agent-Catalogue)*
