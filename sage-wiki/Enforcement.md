# Enforcement

The enforcement layer is what distinguishes SAGE from instructional AI development approaches. Every step transition in the build cycle is gated by a Python hook script that fires on Cursor tool events. Gates cannot be bypassed by agent instruction — they operate at the execution layer.

---

## Table of Contents

- [How hooks work](#how-hooks-work)
- [Hook event types](#hook-event-types)
- [The twelve hooks](#the-twelve-hooks)
- [The utility module](#the-utility-module)
- [Gate condition pattern](#gate-condition-pattern)
- [Telemetry](#telemetry)

---

## How hooks work

Cursor fires hook events when specific actions occur. SAGE's `hooks.json` configuration maps each hook event to a Python script.

When a hook fires:
1. The hook script reads the current **`ref:`** `session-manifest` to determine the current step
2. The hook evaluates its gate condition
3. If the condition is not met, the hook exits with code `1` — Cursor rejects the action and displays the hook's error message
4. If the condition is met, the hook exits with code `0` — Cursor permits the action to proceed

No agent can instruct its way past a gate. The hooks operate at the execution layer, not the instruction layer.

---

## Hook event types

| Event | When it fires |
|---|---|
| `preToolUse` | Before a tool call executes |
| `beforeShellExecution` | Before a shell command runs |
| `afterFileEdit` | After a file is edited |
| `stop` | When an agent tries to end its turn |

---

## The twelve hooks

| Hook | Event | Purpose |
|---|---|---|
| **`hook:`** `plan-mode-enforcer` | `preToolUse` | Blocks file writes during S1 dev interview |
| **`hook:`** `manifest-step-gate` | `preToolUse` | Enforces S1→S8 progression by checking prior step artifacts |
| **`hook:`** `required-references-gate` | `preToolUse` | Blocks S5 build until all required reference files have been read |
| **`hook:`** `validation-confirmed-gate` | `preToolUse` | Blocks S5 build until developer sets `validationConfirmed = true` |
| **`hook:`** `phase-approval-gate` | `preToolUse` | Blocks S1 start until both Product Manager and Lead Dev have approved |
| **`hook:`** `tdd-results-gate` | `preToolUse` | Blocks S6 code review until `tdd-results.md` contains `STATUS: PASS` |
| **`hook:`** `code-review-gate` | `preToolUse` | Blocks S7 agent testing until `code-review.md` has Critical findings: 0 |
| **`hook:`** `foundation-verified-gate` | `preToolUse` | Blocks Dependent phases from starting S5 until `foundationVerified = true` |
| **`hook:`** `batch-confirmation-gate` | `preToolUse` | Blocks next batch in Checkpoint build mode until developer confirms |
| **`hook:`** `completion-report-stop-gate` | `stop` | Blocks agent turn-end until `test-results.md` exists with `STATUS: PASS` |
| **`hook:`** `telemetry-logger` | Multiple | Writes structured telemetry events to `telemetry.jsonl` on every hook fire |
| **`hook:`** `skill-update-trigger-watcher` | `afterFileEdit` | Detects trigger files and launches the skill update apply step |

Full detail on each hook: [Hook Reference](Hook-Reference)

---

## The utility module

`hooks_utils.py` is a shared utility module used by all hook scripts. It provides:
- `find_repo_root()` — walks up from `cwd` until it finds `.git`
- `get_session_root()` — reads `.sage/sessions/active-session.txt` from repo root
- `get_phase_id()` — identifies the current phase from context
- `read_manifest()` — reads and parses the session manifest
- `block()` — exits with code 1 and logs the rejection
- `permit()` — exits with code 0

---

## Gate condition pattern

Every gate script follows the same pattern:

```python
def main():
    # 1. Load context (repo root, session root, phase ID, manifest)
    # 2. Check if this hook is relevant to the current tool call
    #    (if not relevant, permit immediately)
    # 3. Evaluate the gate condition
    # 4. If condition not met: call block() with a descriptive message
    # 5. If condition met: call permit()
```

---

## Telemetry

The **`hook:`** `telemetry-logger` writes a structured event to `telemetry.jsonl` for every hook fire. Events include: `preToolUse`, `beforeShellExecution`, `afterShellExecution`, `afterFileEdit`, `afterMCPExecution`, `stop`, `sessionStart`, `sessionEnd`, `subagentStart`, `subagentStop`.

This telemetry data is the primary input for [SAGE Hone](SAGE-Hone) evaluation.

---

*See also: [Hook Reference](Hook-Reference) · [Build Phase](Build-Phase) · [SAGE Hone](SAGE-Hone)*
