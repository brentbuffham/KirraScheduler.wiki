# Drill Blocks

Drill blocks allow a single blast's drilling to be split into multiple independently-scheduled segments. Each block can have its own start date, assigned drill rigs, and per-drill penetration rates.

## Why Split?

In practice, a large blast may be drilled in stages:

- Different sections of the pattern drilled by different rigs
- Scheduled around equipment maintenance windows
- Phased to allow partial loading to begin early
- Sequential blocks when rig availability is limited

## Creating Blocks

1. Right-click a blast name in the **DRILLING** section of the Gantt chart
2. Select **Split Drill**
3. The blast is divided into two blocks (A and B) with 50/50 meter allocation
4. Each block inherits the blast's assigned drills and uses equipment default penetration rates

To add more blocks after the initial split, right-click again and select **Add Block**.

## Block Properties

Each block has:

| Property | Description |
|---|---|
| `label` | Letter identifier (A, B, C, ...) |
| `drillStart` | Start date for this block |
| `drillStartTime` | Start time of day (e.g., "06:00") |
| `drillDays` | Calculated from meters and rates |
| `meters` | Drill meters allocated to this block |
| `assignedDrills` | Array of drill rig IDs for this block |
| `drillRates` | Per-drill penetration rates in m/hr |

## Editing Blocks

Click the pencil icon on a block sub-row, or right-click > **Edit Block**, to open the block editor. The editor allows:

- Changing start date and time
- Adjusting meters allocation (shows remaining meters available)
- Assigning/unassigning drill rigs via checkboxes
- Setting per-drill penetration rates (m/hr)
- Live preview of calculated drill days based on current settings

## Drill Days Calculation

```
effectiveHours = rigHours x availability x utilisation
mPerDay = sum(penRate_m_hr x effectiveHours) for each assigned drill
drillDays = ceil(meters / mPerDay)
```

With default settings (24h x 0.85 x 0.75 = 15.3 effective hours) and a drill at 20 m/hr, one rig produces 306 m/day.

## Blast-Level Sync

When blocks are modified, the parent blast automatically syncs:

- `drillStart` = earliest block start
- `drillDays` = span from earliest start to latest block end
- `assignedDrills` = union of all block drill assignments

## Dependency Awareness

The dependency engine uses the **latest-ending block** to determine when drilling is complete for loading and blasting threshold calculations. Maintenance warnings are checked per-block against each block's assigned drills.

## Gantt Rendering

Block sub-rows appear in the DRILLING section with:

- Indented blast name prefixed with the block label: `[A] S4_226_410_V1`
- Independent drill bars that can be dragged individually
- Per-block assigned drill IDs and meters in the Info column

Dependency connectors anchor to the last-ending block's row.

## Merging Blocks

To return to a single-schedule blast, right-click > **Merge Blocks**. This:

1. Sets `drillStart` to the earliest block start
2. Recalculates `drillDays` from total meters using effective hours
3. Unions all block drill assignments
4. Removes the `drillBlocks` array
