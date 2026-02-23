# Gantt Chart

The Gantt chart is the primary scheduling view. It displays all blasts across four collapsible sections: **PATTERN PREP**, **DRILLING**, **LOADING**, and **BLASTING**.

## Layout

```
+------------------+------+--- Feb 19 --- Feb 20 --- Feb 21 --- Feb 22 ---...
| Blast            | Info | 
+------------------+------+
| > PATTERN PREP   |      |
|  S4_226_410_V1   | ...  | ===[prep bar]===
+------------------+------+
| > DRILLING       |      |
|  [A] S4_226_410  | ...  |          ====[drill bar]====
|  [B] S4_226_410  | ...  |               ====[drill bar]====
|  S4_214_411P     | ...  |          ====
+------------------+------+
| > LOADING        |      |
|  S4_226_410_V1   | ...  |                    ====[load bar]====
+------------------+------+
| > BLASTING       |      |
|  S4_226_410_V1   | ...  |                             <>
+------------------+------+
```

### Columns

- **Blast** (sticky) -- Blast name with an inline pencil edit icon. For split blasts, block sub-rows show a `[A]` / `[B]` label prefix.
- **Info** (sticky) -- Contextual data per section:
  - PATTERN PREP: Assigned ancillary equipment IDs, prep duration (days)
  - DRILLING: Assigned drill IDs, total meters, dependency/maintenance warning icons
  - LOADING: Assigned MPU IDs, explosive mass (kg), dependency warning icons
  - BLASTING: Volume (bcm)
- **Date columns** -- One column per calendar day. Weekend columns are dimmed.

### Bar Types

| Bar | Section | Colour | Description |
|---|---|---|---|
| Prep | PATTERN PREP | Teal | Spans prepStart to prepStart + prepDays |
| Drill | DRILLING | Blue | Spans drillStart to drillStart + drillDays |
| Load | LOADING | Gold/amber | Spans loadStart to loadStart + loadDays |
| Milestone | BLASTING | Red diamond | Single-day blast event |
| Overlap | DRILLING | Blue/gold hatched | When loading starts before drilling finishes |

### Visual Indicators

- **Pattern Prep bars** -- Teal bars (CSS variable `--accent-prep`) showing the floor preparation phase. Only appear for blasts that have prep data set.
- **Dependency connectors** -- SVG arrows from drill-end to load-start and load-end to blast-date. Green when dependencies are met, red when breached.
- **Warning triangle** -- Shown in the Info column when a dependency is breached or a drill is in maintenance.
- **Start time label** -- On the first day of a drill bar, shows the scheduled start time (e.g., "06:00").
- **Dependency threshold markers** -- Small vertical lines on drill bars showing the % completion point where loading or blasting can begin.
- **Maintenance shading** -- Light red background on date cells where an assigned drill is in scheduled maintenance.

## Interactions

### Drag to Reschedule

Click and drag any bar to shift its dates:

- **Pattern Prep bars** shift `prepStart`. Only available for blasts that have prep data set.
- **Drilling bars** shift `drillStart`. If the blast has blocks, all blocks shift together. Loading and blasting dates cascade via the dependency engine.
- **Block bars** shift only that block's `drillStart` independently.
- **Loading bars** shift `loadStart` as a manual override. A warning appears if the new date breaches the drill completion threshold.
- **Blasting milestone** shifts `blastDate` as a manual override with breach warnings.

### Resize to Adjust Duration

Drag the left or right edge of any bar to adjust its start date or duration:

- **Pattern Prep bars** -- Resize to adjust `prepStart` (left edge) or `prepDays` (right edge).
- **Drilling bars** -- Resize to adjust start date or duration.

### Collapsible Sections

Click any section header (PATTERN PREP, DRILLING, LOADING, BLASTING) to collapse/expand its rows. The collapse state persists across re-renders within the session.

### Horizontal Scrolling

Hold **Shift+Scroll** or **Alt+Scroll** to scroll the Gantt timeline left/right.

### Context Menu

Right-click any blast name to access:

- Edit Blast
- Set Drilling / Loading / Fired status
- Split Drill (creates two blocks) or Add Block (if already split)
- Edit Block (opens the block editor for that specific block)
- Merge Blocks (combines all blocks back to a single schedule)
- Duplicate / Remove
