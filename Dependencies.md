# Dependencies

The dependency engine automatically calculates loading start dates and blast dates based on configurable thresholds and constraints. It runs whenever the Gantt is rendered or the user clicks **Recalc Dates**.

## Dependency Chain

```
Pattern Prep ──> Drilling ──(drillPctForLoad)──> Loading ──(loadPctForBlast + minLeadDays)──> Blasting
```

Pattern Preparation is an optional phase that precedes drilling. It has no automated dependency linkage — the user sets `prepStart` and `prepDays` manually. The remaining phases cascade based on configurable completion percentages.

## Global Settings

These are set in the Gantt settings bar and apply to all blasts unless overridden:

| Setting | Default | Description |
|---|---|---|
| Drill % for Load | 0% | Percentage of drilling that must be complete before loading can start. 0% means loading can start on the first drill day. |
| Drill % for Blast | 100% | Percentage of drilling that must be complete before blasting. |
| Load % for Blast | 100% | Always 100% (all loading must finish). |
| Min Lead Days | 0 | Minimum calendar days between load completion and blast date. |
| Enforce Sequence | off | When on, prevents manual date overrides that breach dependencies. |

## Per-Blast Overrides

Each blast can override the global thresholds via its `deps` object:

```
deps: {
  drillPctForLoad: null,   // null = use global
  drillPctForBlast: null,
  loadPctForBlast: null,
  minLeadDays: null,
  predecessor: null,       // name of a predecessor blast
  predType: "blast-before-drill"
}
```

## Calculation Flow

For each blast, the engine calculates in order:

1. **Sync blocks** -- If the blast has drill blocks, derive blast-level drillStart and drillDays from blocks.
2. **Loading start** -- `drillStart + ceil(drillDays x drillPctForLoad)`. For block-aware blasts with 100% threshold, uses the latest block end date.
3. **Predecessor check** -- If the blast has a predecessor, validate that timing constraints are met.
4. **Manual override** -- If `loadStartManual` is set, keep the user's date but warn if it breaches the calculated earliest date.
5. **Loading days** -- Calculated using the combined rate of all assigned MPUs:
   - Look up each MPU in `blast.assignedMPUs` (with fallback to legacy `blast.assignedMPU`)
   - Sum their `rateKg_per_day` values to get `combinedLoadRate`
   - `loadDays = ceil(expMass / combinedLoadRate)`
   - If no MPU is assigned or the combined rate is zero, falls back to `ceil(expMass / blast.loadRate)`
   - Example: 2 MPUs at 100,000 kg/day each = 200,000 kg/day combined, halving the loading duration
6. **Blast date** -- The later of: drill ready date (`drillStart + ceil(drillDays x drillPctForBlast)`) and load ready date (`loadStart + loadDays`), plus `minLeadDays`.
7. **Manual blast override** -- If `blastDateManual` is set, keep the user's date but warn on breach.
8. **Maintenance check** -- Flag warnings if any assigned drill's maintenance window overlaps the drilling period.

## Breach Warnings

When a manually set date violates a dependency threshold:

- A `_depWarning` string is attached to the blast
- A warning triangle icon appears in the Gantt Info column
- The tooltip shows the specific breach detail
- Dependency connectors change from green to red

## Predecessor Types

| Type | Constraint |
|---|---|
| `blast-before-drill` | Predecessor must fire before this blast's drilling starts |
| `blast-before-load` | Predecessor must fire before this blast's loading starts |
| `drill-before-drill` | Predecessor's drilling must finish before this blast's drilling starts |

## Block-Aware Behaviour

When a blast has drill blocks:

- The engine calls `syncBlastFromBlocks()` first to derive blast-level values
- For 100% drill thresholds, the **latest-ending block** determines when drilling is considered complete
- Maintenance checks run per-block against each block's specific drill assignments
- The dependency connector anchors to the last-ending block sub-row in the Gantt

## Auto Schedule

The **Auto Schedule** function (`autoSchedule()` in `dependencyEngine.js`) automatically stacks and sequences drilling across the schedule:

1. Sorts blasts by their current drill start date
2. Tracks each drill rig's availability end date
3. For each blast, finds the earliest date when all assigned rigs are available
4. Applies the **Drill Overlap %** setting -- this controls how much of the previous blast's drilling can overlap with the next blast on the same rig (e.g., 0% = no overlap, 50% = next blast can start when the previous is 50% drilled)
5. Sets the new drill start date and recalculates all downstream dates via the dependency engine

Auto Schedule preserves equipment assignments -- it only adjusts timing. It is useful for quickly building an initial schedule or rebalancing after equipment changes.

## Auto Calc

The **Recalc** function (`recalcBlastAuto()` in `autoCalc.js`) recalculates drill days, load days, and prep days for a blast based on current equipment rates. It accounts for:

- Combined penetration rates of all assigned drills (using effective hours)
- Combined loading rates of all assigned MPUs
- Drill and load progress -- only the remaining work is recalculated (e.g., if 40% drilled, recalculates based on the remaining 60% of metres)

## Fleet Conflict Detection

The fleet conflict system (`fleetConflicts.js`) detects when drill rigs are over-allocated:

1. Builds a daily usage map showing which drills are assigned to which blasts on each day
2. Identifies **per-drill conflicts** -- a single rig assigned to two or more blasts on the same day
3. Identifies **per-model conflicts** -- more rigs of a given type assigned than exist in the fleet on a given day

Conflict cells are highlighted on the Gantt chart with a warning visual. The conflict data is recalculated each time the Gantt renders.
