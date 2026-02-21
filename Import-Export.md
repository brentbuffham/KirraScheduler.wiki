# Import / Export

The **IMPORT / DXF** tab provides three import workflows and a JSON export.

## Import Workflows

### 1. DXF Blast Hole Import

Drop a `.dxf` file containing blast hole collar points. The parser extracts point entities and groups them by layer name to create blast records.

**Supported data:** 3D point entities from AutoCAD DXF files.

### 2. Kirra Config Import

Drop a `.json` file exported from the Kirra Blast Design application containing charge configurations and blast settings.

### 3. Kirra Project Import

Drop a `.json` or `.kirra` file — a full project export from the Kirra application's IndexedDB. The importer extracts:

| Data Type | What's Imported |
|---|---|
| **Blast Holes** | Grouped by `entityName` into blast records. Calculates total drill meters, D65/PV percentages, hole type breakdown. |
| **KAD Polygons** | Boundary polygons matched to blasts by name. Lines, text, and point KAD entities are logged but not imported. |
| **Surfaces** | Metadata only: name, point count, triangle count, bounds, texture status. |
| **Solids** | Metadata only: name, volume, bounds, texture status. |

**Unsupported data types** (images, point clouds, LAS files) generate a console warning listing the skipped types.

After parsing, a preview dialog shows the imported blasts and lets you confirm before merging them into the schedule.

#### Blast Hole Grouping

Holes are grouped by `entityName`. For each group:

- Total drill meters = sum of each hole's `holeLengthCalculated` (or calculated from collar-to-toe distance if not provided)
- Hole diameters determine D65 vs PV classification:
  - D65: diameter <= 165mm
  - PV: diameter > 165mm
- Percentages (`pctD65`, `pctPV`) are calculated from the meter split
- Hole types are summarized with counts, diameters, and drill meters

## Export

Click the **Export** button in the header to download the current schedule as a JSON file. The export includes:

- All blast records with current dates, assignments, and drill blocks
- Equipment fleet (drills, MPUs, personnel)
- Dependency settings
- Application configuration

## File Formats

| Extension | Format | Direction |
|---|---|---|
| `.dxf` | AutoCAD DXF (point entities) | Import |
| `.json` | Kirra config or project | Import |
| `.kirra` | Kirra project (renamed .json) | Import |
| `.json` | Schedule export | Export |
