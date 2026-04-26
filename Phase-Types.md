# Phase Types

In **`mode:`** `Sprint`, the **`skill:`** `phase-splitter` assigns each phase one of three types based on its dependency relationships. Phase type determines when a phase may begin **`step:`** `S5` build and what happens after a phase merges.

Phase types apply to Sprint mode only. In Mob, Pair, and Solo modes, phases run sequentially with no dependency structure.

---

## The three types

### Foundation

**Condition:** No upstream dependencies AND has downstream consumers.

Starts immediately after async approvals. After a Foundation phase merges to main, it contributes to triggering the post-merge regression run.

### Independent

**Condition:** No upstream dependencies AND no downstream consumers.

Also starts immediately. Nothing specifically waits for it, but it participates in triggering the regression run. Only after all Foundation AND Independent phases have merged does the **`agent:`** `orchestrator` run the full regression suite.

### Dependent

**Condition:** Has one or more upstream dependencies.

May complete **`step:`** `S1`–**`step:`** `S4` while Foundation and Independent phases are building. Only **`step:`** `S5` build is blocked. Once all Foundation and Independent phases have merged and passed regression, the **`agent:`** `orchestrator` sets `sessionState.foundationVerified = true` in the **`ref:`** `session-manifest` and updates Dependent phase issues to **Foundation Verified** status. The **`hook:`** `foundation-verified-gate` then permits **`step:`** `S5` to begin.

---

## Phase type assignment

The **`skill:`** `phase-splitter` assigns type automatically:

| Condition | Assigned type |
|---|---|
| `upstreamDependencies = []` AND `downstreamConsumers` is non-empty | Foundation |
| `upstreamDependencies = []` AND `downstreamConsumers = []` | Independent |
| `upstreamDependencies` is non-empty | Dependent |

No human judgment required — type is a mechanical derivation from the dependency graph.

---

## Post-merge regression run

After all Foundation AND Independent phases have merged to main:

1. The **`agent:`** `orchestrator` detects all Foundation and Independent phase issues are at Done
2. Runs the full regression suite on the main branch
3. **On pass:** Sets `sessionState.foundationVerified = true` · Updates Dependent phase issues to **Foundation Verified** status · Notifies the team
4. **On fail:** Creates a Linear issue for the Lead Dev · Dependent phases remain blocked until resolved

---

## Summary table

| Type | Upstream deps | Downstream consumers | Starts S5 when | Participates in regression trigger |
|---|---|---|---|---|
| Foundation | No | Yes | Immediately after approvals | Yes |
| Independent | No | No | Immediately after approvals | Yes |
| Dependent | Yes | Any | After foundationVerified = true | N/A |

---

*See also: [Sprint Workflow](Sprint-Workflow) · [Build Phase](Build-Phase) · [Hook Reference](Hook-Reference) · [Issue Tracker States](Issue-Tracker-States)*
