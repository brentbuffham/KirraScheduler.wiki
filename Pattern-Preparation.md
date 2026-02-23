# Pattern Preparation

Pattern Preparation is an optional scheduling phase that appears **before drilling** in the Gantt chart. It represents the floor preparation work that must happen before drill rigs can safely access a blast pattern.

## Why Pattern Prep?

In open-cut mining, the bench floor is rarely ready for drilling immediately after the previous blast fires. Common preparatory tasks include:

- Removing overhanging wall material
- Loading out batter trims and debris
- Rough-grading the floor for rig access
- Final grading and compaction

Neglecting to schedule this work is a common source of drilling delays. By giving Pattern Preparation its own Gantt phase, planners can see the full timeline and avoid scheduling conflicts with ancillary equipment.

## Typical Prep Sequence

The machines involved in floor preparation typically work in this order:

| Step | Equipment | Task |
|---|---|---|
| 1 | **Excavator** | Pull the walls and remove overhanging material |
| 2 | **Loader** | Load out batter trims and debris |
| 3 | **Dozer** | Rough-prep the floor for drilling access |
| 4 | **Grader** | Grade the floor to a smooth surface |
| 5 | **Roller** | Compact the floor for final preparation |

Not every blast needs all five steps. The user can assign any combination of ancillary equipment (or none at all) depending on site conditions.

## Setting Up Pattern Prep

### Via the Blast Modal

1. Open the blast modal (click **+ Add Blast** or the pencil icon on an existing blast)
2. Scroll to the **Pattern Preparation** section
3. Set:
   - **Prep Start** -- The date floor prep begins (ISO date picker)
   - **Prep Days** -- How many calendar days the prep work will take
   - **Assigned Ancillary** -- Multi-select list of ancillary equipment to assign
4. Click **Save**

### Via the Sidebar Palette

1. The sidebar palette beside the Gantt chart has an **ANCILLARY** section listing all available ancillary units
2. Drag an ancillary chip onto a **PATTERN PREP** row in the Gantt chart
3. The equipment is added to that blast's `assignedAncillary` array
4. Duplicate assignments are prevented — dropping the same unit twice shows a warning

## Gantt Rendering

### Section

The **PATTERN PREP** section appears at the top of the Gantt chart, above DRILLING. It only shows rows for blasts that have `prepStart` set.

### Bar Appearance

- Colour: **Teal** (CSS variable `--accent-prep: #14b8a6`)
- CSS class: `.gantt-bar.prep`
- Spans from `prepStart` to `prepStart + prepDays`

### Info Column

The Info column for PATTERN PREP rows displays:

- Assigned ancillary equipment IDs (comma-separated)
- Prep duration in days

### Interactions

- **Drag** -- Move the prep bar left/right to shift `prepStart`
- **Resize** -- Drag the left edge to change `prepStart`, or the right edge to change `prepDays`

## Data Model

The following fields are added to the blast object:

```javascript
{
  prepStart: "2026-02-19",                        // ISO date string
  prepDays: 2,                                    // Calendar days
  assignedAncillary: ["EX-01", "DZ-01", "GR-01"] // Ancillary equipment IDs
}
```

All three fields are optional. If `prepStart` is not set, the blast has no prep phase and does not appear in the PATTERN PREP section.

See [[Data-Model]] for the full blast object definition and [[Equipment]] for the ancillary equipment object structure.

## Dependency Behaviour

Pattern Preparation is currently **not linked** to the automated dependency engine. The prep start and duration are set manually by the planner. The prep phase is intended as a visual planning aid — it does not automatically cascade into drilling start dates.

Future enhancement: an option to enforce that drilling cannot start until prep is complete (`drillStart >= prepStart + prepDays`).

## CSS Theming

The prep phase colour is defined as a CSS custom property so it adapts to theme changes:

```css
:root {
  --accent-prep: #14b8a6;
  --gantt-prep: #14b8a6;
}
```

The `.gantt-bar.prep` class uses `background: var(--gantt-prep)` and participates in the standard drag-to-move and active states alongside drill, load, and blast bars.
