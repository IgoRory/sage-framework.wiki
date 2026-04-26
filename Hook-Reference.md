# Hook Reference

This page documents all twelve hook scripts in the SAGE enforcement layer. Each hook is a Python script in `.cursor/hooks/scripts/`. All hooks depend on `hooks_utils.py`.

Full specification including Python source code: **`ref:`** `hook-scripts-spec`

---

## hook: plan-mode-enforcer

**Script:** `plan_mode_enforcer.py` · **Event:** `preToolUse` · **Blocking:** Yes

Enforces Plan mode during **`step:`** `S1`. Rejects any file-write tool call while `currentStep == "dev-interview"`.

---

## hook: manifest-step-gate

**Script:** `manifest_step_gate.py` · **Event:** `preToolUse` · **Blocking:** Yes

Enforces the S1→S8 progression. Before any step can begin, checks that the prior step's required artifact exists in `[SESSION_ROOT]/phase-N/`.

---

## hook: required-references-gate

**Script:** `required_references_gate.py` · **Event:** `preToolUse` · **Blocking:** Yes

Blocks **`step:`** `S5` build until all files listed in `phases[N].definition.requiredReferences` have been read in the current session (confirmed via `read_file` calls in telemetry).

---

## hook: validation-confirmed-gate

**Script:** `validation_confirmed_gate.py` · **Event:** `preToolUse` · **Blocking:** Yes

Blocks **`step:`** `S5` until `phases[N].runtime.validationConfirmed = true` in the **`ref:`** `session-manifest`. This flag cannot be set by any agent or hook — it is the developer's explicit confirmation.

---

## hook: phase-approval-gate

**Script:** `phase_approval_gate.py` · **Event:** `preToolUse` · **Blocking:** Yes

Blocks **`step:`** `S1` from starting until the phase issue is at Approved status in the issue tracker — confirming both the Product Manager and Lead Dev have approved.

---

## hook: tdd-results-gate

**Script:** `tdd_results_gate.py` · **Event:** `preToolUse` · **Blocking:** Yes

Blocks **`step:`** `S6` from beginning until `phase-N-tdd-results.md` exists and contains `STATUS: PASS` on its own line.

---

## hook: code-review-gate

**Script:** `code_review_gate.py` · **Event:** `preToolUse` · **Blocking:** Yes

Blocks **`step:`** `S7` from beginning until `phase-N-code-review.md` exists and contains `Critical findings: 0` on its own line.

---

## hook: foundation-verified-gate

**Script:** `foundation_verified_gate.py` · **Event:** `preToolUse` · **Blocking:** Yes

Blocks Dependent phases from starting **`step:`** `S5` until `sessionState.foundationVerified = true` in the **`ref:`** `session-manifest`. Foundation and Independent phases pass immediately.

**Gate condition:** If `phases[N].definition.phaseType == "dependent"` AND `sessionState.foundationVerified != true` → block.

---

## hook: batch-confirmation-gate

**Script:** `batch_confirmation_gate.py` · **Event:** `preToolUse` · **Blocking:** Yes

Enforces batch boundaries in Checkpoint build mode. Blocks the next batch's build tool until `phases[N].runtime.batches[M-1].confirmed = true`. Not active in Autonomous mode.

---

## hook: completion-report-stop-gate

**Script:** `completion_report_stop_gate.py` · **Event:** `stop` · **Blocking:** Yes

The hardest gate in the framework. Fires when any agent attempts to end its turn during **`step:`** `S8`. Blocks the turn-end unless `phase-N-test-results.md` exists and contains `STATUS: PASS`. There is no code path around this check.

A missing file, malformed file, or `STATUS: FAIL` all result in a block.

---

## hook: telemetry-logger

**Script:** `telemetry_logger.py` · **Event:** Multiple · **Blocking:** No

Writes structured telemetry events to `[SESSION_ROOT]/telemetry.jsonl` on every hook fire. Non-blocking. Primary input for [SAGE Hone](SAGE-Hone) evaluation.

---

## hook: skill-update-trigger-watcher

**Script:** `skill_update_trigger_watcher.py` · **Event:** `afterFileEdit` · **Blocking:** No

Watches `.skill-update-triggers/`. When a trigger file is written by the Linear webhook receiver (indicating an approved skill update), invokes the **`agent:`** `skill-effectiveness-evaluator` to apply the staged diff, commit it, and update the issue tracker status to Applied.

---

*See also: [Enforcement](Enforcement) · [Build Phase](Build-Phase) · [SAGE Hone](SAGE-Hone)*
