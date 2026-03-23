# Import / Export

The **IMPORT / DXF** tab provides four import workflows. Export is available via the header button.

## Import Workflows

### 1. DXF Blast Hole Import

Drop a `.dxf` file containing blast hole collar points. The parser extracts point entities and groups them by layer name to create blast records.

**Supported data:** 3D point entities from AutoCAD DXF files.

**Layer naming convention:**
```
BLASTNAME-HOLETYPE{[Burden][Spacing][BenchHt][Subdrill][Diameter]}
```

Example: `S4_226_413-PRODUCTION{[4.5][5.2][12][1.5][0.311]}`

### 2. Kirra Charge Config Import

Drop a `.json` file exported from the Kirra Blast Design application containing charge configurations and blast settings.

### 3. Kirra Scheduler Project Import (.kgp / .kirra / .json)

Drop a project file to restore or import blast data:

| Extension | Behaviour |
|---|---|
| `.kgp` | **Full restore** -- Replaces all scheduler state (blasts, equipment, patterns, dependencies, surfaces, solids). This is the native Kirra Scheduler project format. |
| `.kirra` / `.json` | **Kirra App import** -- Extracts blast holes, KAD polygons, surfaces (full geometry), solids (full geometry), and charge configs. |

#### Blast Hole Grouping (from .kirra / .json)

Holes are grouped by `entityName`. For each group:

- Total drill meters = sum of each hole's `holeLengthCalculated`
- Hole diameters determine D65 vs PV classification:
  - D65: diameter <= 165mm
  - PV: diameter > 165mm
- Percentages (`pctD65`, `pctPV`) are calculated from the meter split
- Hole types are summarized with counts, diameters, and drill meters

#### Surface Geometry Preservation

Kirra project imports preserve the **full** points and triangles arrays for surfaces and solids, storing them in `APP.kirraProjectSurfaces` and `APP.kirraProjectSolids`. This enables 3D rendering in the [[3D-Playback]] tab.

After parsing, a preview dialog shows the imported blasts and lets you confirm before merging them into the schedule.

### 4. Kirra Application Project (.kap) {#kap-import}

Drop a `.kap` file exported from the Kirra App. KAP is the Kirra App's native project archive format -- a ZIP file containing JSON data.

#### What's Inside a KAP File

```
project.kap (ZIP archive, DEFLATE compression)
├── manifest.json       Version, project name, content counts
├── holes.json          Blast holes array (full Kirra data model)
├── drawings.json       KAD entities [entityName, entityObject] pairs
├── surfaces.json       Triangulated surfaces with full vertex geometry
├── products.json       Explosive products
├── charging.json       Per-hole charging data
├── configs.json        Charge configurations
├── layers.json         Drawing and surface layer organisation
├── textures/           OBJ texture blobs (if any)
└── images/             GeoTIFF imagery blobs (if any)
```

#### What Gets Imported

| Data | Destination | Usage |
|---|---|---|
| **Surfaces** | `APP.kirraProjectSurfaces` | 3D pit shell rendering in [[3D-Playback]] |
| **Blast Holes** | `APP.kapHoleData` | Grouped by entity name, matched to existing scheduled blasts |
| **Drawings** (polygons) | Matched to blasts or `APP.kapPolygons` | Blast boundary outlines for 3D view |
| **Charge Configs** | `APP.chargeConfigs` | Merged into the scheduler's config library |
| Products, charging, layers | Not imported | Not needed for scheduling |

#### KAP Triangle Format

KAP surfaces store triangles in **vertex-per-triangle** format where each triangle embeds its own vertex coordinates:

```json
{
  "vertices": [
    {"x": 477083.017, "y": 6770447.99, "z": 337.24},
    {"x": 477089.003, "y": 6770448.399, "z": 337.286},
    {"x": 477091.996, "y": 6770448.603, "z": 337.309}
  ],
  "minZ": 337.24,
  "maxZ": 337.309
}
```

This differs from the indexed format (`{a, b, c}` referencing a separate `points[]` array) used by `.kirra` project files. The `PitShellRenderer` handles both formats transparently.

#### Performance

KAP files can be large. A typical mine-site project may have 80MB+ of uncompressed surface data (compressed to ~12MB in the ZIP). Parsing takes 30-60 seconds in the browser due to JSON decompression and vertex processing.

#### Dependency

KAP import uses [JSZip](https://stuk.github.io/jszip/) for ZIP decompression, matching the library used by the Kirra App itself.

## Export

The **Export** button in the header opens a dropdown menu with the following export options:

### Kirra Gantt Project (.kgp)

Saves the complete scheduler state as a JSON file:

- All blast records with dates, assignments, drill blocks, and drill rates
- Equipment fleet (drills, MPUs, ancillary, personnel)
- Pattern library
- Dependency settings and application configuration
- Maintenance windows and personnel roster
- Conformance data (targets and actuals)
- Product library
- Surface and solid geometry (full arrays for 3D playback round-trip)

The `.kgp` file can be re-imported to fully restore the scheduler to its saved state.

### Schedule Spreadsheet (.csv)

A spreadsheet-friendly summary of all blasts with columns for: name, status, mode, surface area, volume, explosive mass, drill meters, hole count, hole types, dates, assignments, load rate, dependency settings, predecessor, and drill/load progress.

### Pattern Library Template (.csv)

A blank CSV template with example rows and comment lines explaining each column. Users fill in their site-specific patterns and import the file via the Pattern Library tab. See [[Pattern-Library]] for details.

### Pattern Library (.csv)

Exports the current pattern library as a CSV file.

### Equipment Library Template (.csv)

A blank CSV template for defining drill rigs, MPUs, ancillary equipment, and personnel. Fill in and import via the Equipment tab.

### Equipment Library (.csv)

Exports the current equipment fleet as a CSV file.

### Calendar Export (iCal / CSV)

From the Blast Calendar sub-tab of the [[Blast-Overview]], a calendar export dialog offers:

**Mode selection:**
- **Per-phase** -- One event per phase per blast (Prep, Drill, Load, Blast)
- **Per-blast** -- One event per blast spanning its full date range

**Export formats:**
- **iCal (.ics)** -- Standard calendar format compatible with Outlook, Google Calendar, Apple Calendar, and other calendar applications. Events include blast details (volume, explosive mass, assigned equipment, hole types) in the description field.
- **Calendar CSV (.csv)** -- Per-phase format includes: Blast Name, Phase, Start Date, End Date, Days, Status, Volume, Surface Area, Exp Mass, Assigned Drills, Assigned MPUs, Hole Types. Per-blast format includes all phase date columns in a single row per blast.

## File Formats Summary

| Extension | Format | Direction | Description |
|---|---|---|---|
| `.dxf` | AutoCAD DXF | Import | Blast hole collar points grouped by layer |
| `.json` | Kirra config | Import | Charge configurations from Kirra App |
| `.json` / `.kirra` | Kirra project | Import | Full project with holes, surfaces, solids, polygons |
| `.kap` | Kirra Application Project | Import | ZIP archive with surfaces, holes, drawings, configs |
| `.kgp` | Kirra Gantt Project | Import / Export | Full scheduler state (round-trip) |
| `.csv` | Schedule spreadsheet | Export | Blast summary table with all metrics |
| `.csv` | Pattern template | Export | Blank pattern template for CSV import |
| `.csv` | Pattern library | Export | Current pattern definitions |
| `.csv` | Equipment template | Export | Blank equipment template for CSV import |
| `.csv` | Equipment library | Export | Current fleet definitions |
| `.csv` | Calendar CSV | Export | Schedule for calendar/spreadsheet apps |
| `.ics` | iCal | Export | Calendar events for Outlook / Google Calendar |
