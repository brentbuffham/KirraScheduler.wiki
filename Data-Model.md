# Data Model

All application state lives in the `APP` object defined in `src/state/appState.js`. Equipment state is in `src/state/equipmentState.js`.

## APP Object

```javascript
APP = {
  planStart: Date,           // Gantt timeline start
  ganttWeeks: 6,             // Weeks to display
  rigHours: 24,              // Scheduled hours per day
  availability: 0.85,        // Equipment availability factor
  utilisation: 0.75,         // Equipment utilisation factor

  deps: {                    // Global dependency thresholds
    drillPctForLoad: 0,      // 0 = load can start immediately
    drillPctForBlast: 1,     // 1 = 100% drill before blast
    loadPctForBlast: 1,
    minLeadDays: 0,
    enforceSequence: false
  },

  blasts: [ ... ],           // Array of blast objects (see below)

  // Spatial data for 3D Playback
  kirraProjectSurfaces: [],  // Array of surface objects (see below)
  kirraProjectSolids: [],    // Array of solid objects (same structure)

  // KAP import data
  kapHoleData: {},           // { entityName: [holeObject, ...] }
  kapPolygons: [],           // Unmatched polygons from KAP drawings

  // Import/config state
  chargeConfigs: [],         // Charge configurations from Kirra or KAP
  importedBlasts: []         // Blasts pending merge confirmation
}
```

## Surface Object

Stored in `APP.kirraProjectSurfaces` (populated by Kirra project or KAP import):

```javascript
{
  name: "DXF_Surface_123",   // Display name
  points: [{x, y, z}, ...],  // Vertex array (may be empty for KAP format)
  triangles: [ ... ],        // See triangle formats below
  bounds: {                   // Computed on import
    minX, maxX, minY, maxY, minZ, maxZ
  },
  gradient: "hillshade",     // Colour gradient type
  visible: true,             // Sidebar toggle state
  opacity: 0.85              // Sidebar opacity slider (0-1)
}
```

### Triangle Formats

Surfaces from different sources use different triangle structures:

**Indexed** (from `.kirra` / `.json`):
```javascript
{ a: 0, b: 1, c: 2 }       // Indices into points[] array
```

**Vertex-per-triangle** (from `.kap`):
```javascript
{
  vertices: [
    {x: 477083, y: 6770447, z: 337},
    {x: 477089, y: 6770448, z: 337},
    {x: 477091, y: 6770448, z: 337}
  ],
  minZ: 337, maxZ: 337
}
```

The `PitShellRenderer` auto-detects and handles both formats.

## Blast Object

```javascript
{
  name: "S4_226_410_V1",     // Unique blast identifier
  mode: "Auto",              // "Auto" (from Kirra) or "Manual"
  surfaceArea: 0,            // m2
  pattern: "",               // Pattern code reference
  status: "active",          // "active", "planned", "drilling", "loading", "fired"

  // Drill/PV split
  pctD65: 0,                 // Fraction drilled by D65 rigs
  pctPV: 1,                  // Fraction drilled by PV271 rigs
  rateD65: 19,               // D65 penetration rate (m/hr)
  ratePV: 20,                // PV penetration rate (m/hr)
  numD65: 0,                 // Number of D65 rigs assigned
  numPV: 3,                  // Number of PV rigs assigned

  // Meters and mass
  d65Meters: 2333,           // Meters drilled by D65
  pvMeters: 7461.8,          // Meters drilled by PV271
  volume: 165245,            // bcm
  expMass: 326375,           // Explosive mass in kg
  loadRate: 100000,          // Loading rate in kg/day

  // Schedule
  drillStart: "2026-02-23",  // ISO date string
  drillStartTime: "10:00",   // HH:MM start time
  drillDays: 7,              // Calendar days of drilling
  loadStart: "2026-02-27",   // Set by dependency engine or manual
  loadDays: 4,               // Calculated from expMass / loadRate
  blastDate: "2026-03-02",   // Set by dependency engine or manual

  // Manual override flags
  loadStartManual: false,    // True if user dragged the load bar
  blastDateManual: false,    // True if user dragged the blast milestone

  // Pattern Preparation (optional)
  prepStart: "2026-02-19",     // ISO date string — start of floor prep
  prepDays: 2,                 // Duration of prep work in calendar days
  assignedAncillary: ["EX-01", "DZ-01", "GR-01"],  // Ancillary equipment IDs

  // Equipment
  assignedDrills: ["PV271-01", "PV271-02", "PV271-03"],
  assignedMPUs: ["MPU-01", "MPU-02"],  // Array of MPU IDs (multiple MPUs reduce load time)

  // Per-blast dependency overrides (null = use global)
  deps: {
    drillPctForLoad: null,
    drillPctForBlast: null,
    loadPctForBlast: null,
    minLeadDays: null,
    predecessor: null,
    predType: "blast-before-drill"
  },

  // Drill blocks (optional — only present when blast is split)
  drillBlocks: [ ... ],      // See Block Object below

  // Hole type breakdown
  holeTypes: [
    { type: "BUFFER", diam: 0.127, burden: 3, spacing: 1.6,
      holes: 24, drillMeters: 324.1, expMass: 1461 },
    { type: "PRODUCTION", diam: 0.229, burden: 4.9, spacing: 4.4,
      holes: 563, drillMeters: 7461.8, expMass: 287420 }
  ],

  // Computed by dependency engine (not persisted)
  _computed: { ... },
  _depWarning: "",
  _maintWarnings: []
}
```

## Block Object

Present in `blast.drillBlocks` when a blast has been split:

```javascript
{
  id: "block-0",              // Unique within the blast
  label: "A",                 // Display label (A, B, C, ...)
  drillStart: "2026-02-23",   // Block-specific start date
  drillStartTime: "10:00",    // Block-specific start time
  drillDays: 3,               // Calculated: ceil(meters / (sumRates x effHrs))
  meters: 5000,               // Drill meters for this block
  assignedDrills: ["PV271-01", "PV271-02"],
  drillRates: {               // Per-drill pen rate overrides (m/hr)
    "PV271-01": 55,
    "PV271-02": 55
  }
}
```

## Drill Rig Object

From `equipmentState.js`:

```javascript
{
  id: "PV271-01",
  name: "PV271 #1",
  type: "PV271",
  minDiam: 200,               // Minimum hole diameter (mm)
  maxDiam: 311,               // Maximum hole diameter (mm)
  rateM_per_day: 20,          // Penetration rate (m/hr despite field name)
  status: "available",
  maintenance: [
    { start: "2026-03-15", end: "2026-03-17", reason: "Track replacement" }
  ]
}
```

## MPU Object

```javascript
{
  id: "MPU-01",
  name: "MPU #1",
  type: "Emulsion",
  capacity_kg: 20000,
  rateKg_per_day: 100000,
  status: "available",
  maintenance: []
}
```

### Multi-MPU Loading

When multiple MPUs are assigned to a blast (`assignedMPUs: ["MPU-01", "MPU-02"]`), the dependency engine sums their `rateKg_per_day` values to calculate a combined load rate:

```
combinedRate = sum(mpu.rateKg_per_day for each assigned MPU)
loadDays = ceil(expMass / combinedRate)
```

For example, 2 MPUs at 100,000 kg/day each = 200,000 kg/day combined, halving the loading duration. Some mines run 5+ MPUs on a single bench.

## Ancillary Equipment Object

Ancillary equipment is used during the Pattern Preparation phase before drilling begins:

```javascript
{
  id: "DZ-01",
  name: "D9 Dozer #1",
  type: "Dozer",           // "Dozer", "Grader", "Loader", "Excavator", "Roller"
  rateM2_per_day: 8000,    // Area prep rate in square metres per day
  status: "available",     // "available" or "demobilised"
  maintenance: []
}
```

### Default Ancillary Fleet

| ID | Name | Type | Rate (m2/day) |
|---|---|---|---|
| DZ-01 | D9 Dozer #1 | Dozer | 8,000 |
| DZ-02 | D9 Dozer #2 | Dozer | 8,000 |
| GR-01 | Grader #1 | Grader | 12,000 |
| EX-01 | Excavator #1 | Excavator | 5,000 |
| LD-01 | Loader #1 | Loader | 6,000 |
| RL-01 | Roller #1 | Roller | 15,000 |

### Typical Prep Sequence

The pattern preparation workflow on a mining bench typically follows this order:

1. **Excavator** — Pulls the walls and removes overhanging material
2. **Loader** — Loads out the batter trims and debris
3. **Dozer** — Rough-preps the floor for drilling access
4. **Grader** — Grades the floor to a smooth surface
5. **Roller** — Compacts the floor for final preparation

Any or none of these can be assigned to a blast's prep phase depending on site conditions.

## Person Object

```javascript
{
  id: "P001",
  name: "John Smith",
  role: "Drill Operator",
  certifiedTypes: ["D65", "PV271"]
}
```

## Pattern Object

Stored in `APP.patterns`:

    {
      id: "PROD-229-12",
      type: "PRODUCTION",
      benchHt: 12,
      diam: 229,
      pf: 0.7,
      burden: 7.1,
      spacing: 8.2,
      subdrill: 1.5,
      stemming: 4.0,
      holeAngle: 90,
      visibleToGantt: true
    }

Available types: PRODUCTION, BUFFER, BATTER, STAB, FACE, CONTOUR, TOE, RAMP, SUMP, ORE, WASTE, PRESPLIT, YELLOW, or any custom string.

See [[Pattern-Library]] for the full pattern management system.

## Delay Types

Delays are schedule interruptions that can be added to Gantt bars via the drag-and-drop palette. Defined in `src/state/delayTypes.js`:

| Code | Label | Colour | Category |
|---|---|---|---|
| UD | Unscheduled Down | Red (#ef4444) | Down |
| SD | Scheduled Down | Orange (#f97316) | Down |
| SM | Scheduled Maintenance | Purple (#a855f7) | Maintenance |
| UM | Unscheduled Maintenance | Pink (#ec4899) | Maintenance |
| UP | Unscheduled Process | Cyan (#06b6d4) | Process |
| SP | Scheduled Process | Teal (#14b8a6) | Process |
| UW | Unscheduled Weather | Slate (#64748b) | Weather |
| SW | Scheduled Weather | Grey (#94a3b8) | Weather |
| LP | Low People | Yellow (#eab308) | People |

Delay object structure:

    {
      id: "delay-1711234567890-1",
      type: "UD",
      label: "Unscheduled Down",
      start: "2026-03-05",
      days: 1,
      section: "drilling"
    }

## Crew Roles

Crew allocation for drill and loading phases. Defined in `src/state/crewRoles.js`:

| Code | Label | Colour |
|---|---|---|
| OP | Operator | Cyan (#22d3ee) |
| FT | Field Technician | Purple (#a78bfa) |
| SF | Shot Firer | Orange (#fb923c) |

Each drill and MPU can specify `crewRequired: { OP: 1, FT: 0, SF: 0 }`. The crew system calculates how many operators, technicians, and shot firers are needed per blast phase and displays allocation badges on the Gantt chart.

Blast-level crew allocation structure:

    {
      crewAllocated: {
        drilling: { OP: 2, FT: 0, SF: 0 },
        loading:  { OP: 1, FT: 0, SF: 1 }
      }
    }

## Conformance Data

Stored in `APP.conformance`:

    {
      targetBCM: 200000,
      actualBCM: 0,
      actuals: [
        {
          blastName: "S4_226_410_V1",
          actualBCM: 165000,
          actualExpKg: 320000,
          actualBlastDate: "2026-03-02",
          status: "fired",
          actualDrillMeters: 9800,
          actualLoadKg: 315000
        }
      ],
      dateLocale: "australia"
    }

See [[Conformance]] for the full conformance tracking system.

## Coordinate Conventions

- Dates are ISO strings: `"2026-02-23"`
- Times are 24h format: `"06:00"`
- Diameters in `holeTypes` are in metres (e.g., 0.229 = 229mm)
- Diameters in equipment are in millimetres (e.g., 229)
- Penetration rates are m/hr everywhere
- Load rates are kg/day
- Mass is kg, volume is bcm, area is m2
