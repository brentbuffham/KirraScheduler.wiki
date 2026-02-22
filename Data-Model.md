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

  // Equipment
  assignedDrills: ["PV271-01", "PV271-02", "PV271-03"],
  assignedMPU: "MPU-02",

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
  type: "Emulsion",
  capacity_kg: 20000,
  rateKg_per_day: 100000,
  status: "available",
  maintenance: []
}
```

## Person Object

```javascript
{
  id: "P001",
  name: "John Smith",
  role: "Drill Operator",
  certifiedTypes: ["D65", "PV271"]
}
```

## Coordinate Conventions

- Dates are ISO strings: `"2026-02-23"`
- Times are 24h format: `"06:00"`
- Diameters in `holeTypes` are in metres (e.g., 0.229 = 229mm)
- Diameters in equipment are in millimetres (e.g., 229)
- Penetration rates are m/hr everywhere
- Load rates are kg/day
- Mass is kg, volume is bcm, area is m2
