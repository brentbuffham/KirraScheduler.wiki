# 3D Playback

The **3D PLAYBACK** tab provides a Three.js-powered 3D visualisation of pit shell surfaces, blast boundaries, drill holes, and equipment. It supports day-by-day schedule animation showing which blasts are being drilled, loaded, or fired on any given date.

## Getting Spatial Data

The 3D view requires surface geometry. There are two ways to load spatial data:

### 1. Kirra Application Project (.kap)

The primary workflow. Go to **IMPORT / DXF** and drop a `.kap` file exported from the Kirra App. The KAP file is a ZIP archive containing:

- **Surfaces** -- Triangulated pit shells with full vertex geometry (points and triangles)
- **Blast Holes** -- Grouped by entity name, matched to scheduled blasts
- **Drawings** -- KAD polygon boundaries matched to blasts
- **Charge Configs** -- Imported into the scheduler's charge configuration library

See [[Import-Export#kap-import]] for full details on the KAP format.

### 2. Kirra Scheduler Project (.kgp)

If surfaces were previously imported and saved as part of a `.kgp` project file, they are restored automatically when the project is loaded. The `.kgp` export includes `kirraProjectSurfaces` and `kirraProjectSolids` arrays with full geometry.

### 3. Kirra Project (.kirra / .json)

Kirra project files also carry surface and solid geometry. The importer preserves the full points and triangles arrays for 3D rendering.

## Scene Layout

```
+-------------------+---------------------------------------------+
| SCENE CONTROLS    |                                             |
| > Surfaces        |                                             |
|   [x] Surface_1   |          3D Viewport (WebGL Canvas)         |
|   --- opacity ---  |                                             |
|   [x] Surface_2   |          Pit shell surfaces rendered        |
| > Blast Layers    |          with elevation-gradient vertex      |
|   [x] Show all    |          colouring. Pan, orbit, zoom.       |
|   [ ] Drill holes |                                             |
|   [x] Labels      |                               [Top][Iso][3D]|
| > Equipment       +---------------------------------------------+
|   [x] Show equip  | |<  <  [>]  >  >| Day 1 of 24  2026-02-21  |
|   [x] Labels      | ====[scrubber]========================  1x  |
| > Display         +---------------------------------------------+
|   [ ] Wireframe   |
|   [x] Grid        |
+-------------------+
```

### Sidebar Controls

| Section | Controls |
|---|---|
| **Surfaces** | Per-surface visibility checkbox and opacity slider (0-100%) |
| **Blast Layers** | Toggle visibility of blast boundaries, drill holes, blast labels |
| **Equipment** | Toggle visibility of drill/MPU models and equipment labels |
| **Display** | Wireframe overlay toggle, ground grid toggle |

### Camera Presets

Three buttons in the top-right corner of the viewport:

| Button | View |
|---|---|
| **Top** | Plan view looking straight down (Z-up) |
| **Iso** | Isometric view at 45 degrees |
| **3D** | Perspective view from a lower angle |

### Timeline Controls

The bottom bar provides playback controls:

- **|<** / **>|** -- Jump to first / last day
- **<** / **>** -- Step one day backward / forward
- **Play/Pause** -- Animate through the schedule day by day
- **Scrubber** -- Drag to jump to any day
- **Speed** -- 1x, 2x, 5x, 10x playback speed

## Coordinate System

The 3D scene uses a **Z-up** coordinate system matching mining conventions:

- **X** = Easting (metres)
- **Y** = Northing (metres)
- **Z** = Elevation (metres, not transformed)

### Local Origin

Mining coordinates are typically large UTM values (6-7 digits). To maintain GPU floating-point precision, the scene subtracts a **local origin** (the centroid of all spatial data) from all coordinates before sending them to Three.js. This is the same approach used by the Kirra App's 2D canvas.

## Surface Rendering

Surfaces are rendered as `BufferGeometry` meshes with `MeshPhongMaterial` using vertex colours. Two triangle formats are supported:

| Format | Source | Structure |
|---|---|---|
| **Indexed** | `.kirra` / `.json` imports | `points[]` array + `triangles[{a, b, c}]` referencing indices |
| **Vertex-per-triangle** | `.kap` imports | `triangles[{vertices: [{x,y,z}, {x,y,z}, {x,y,z}]}]` |

The renderer (`PitShellRenderer.js`) auto-detects the format and handles both transparently.

### Elevation Gradient

Vertex colours are assigned based on Z-elevation using a blue-to-green-to-yellow-to-red gradient:

| Elevation | Colour |
|---|---|
| Low (0%) | Blue |
| 33% | Green |
| 66% | Yellow |
| High (100%) | Red |

## Blast Geometry

Each blast with polygon data is rendered as:

- A coloured outline (`LineBasicMaterial`)
- A semi-transparent fill (`MeshBasicMaterial`)
- Colour changes based on the blast's phase for the current day

### Phase Colours

| Phase | Colour | Meaning |
|---|---|---|
| Drilling | Blue | Blast is currently being drilled |
| Loading | Amber/gold | Blast is being loaded with explosive |
| Blast Day | Red | Blast fires today |
| Completed | Grey | Blast has already been fired |
| Scheduled | Light grey | Blast is scheduled but not yet started |

## Equipment Models

Procedural placeholder models are generated for drill rigs and MPUs:

- **Drill** -- Tracked base, cab, mast, and drill string (box + cylinder geometry)
- **MPU** -- Chassis, cab, emulsion tank, and wheels (box + cylinder geometry)

Equipment is placed at the centroid of the blast they are assigned to for the current day. GLTF model import is planned for a future phase.

## Three.js Modules

| Module | Location | Purpose |
|---|---|---|
| `PlaybackScene.js` | `src/three/` | Scene, camera, lights, orbit controls, local origin, render loop |
| `PitShellRenderer.js` | `src/three/` | Triangulated surface meshes with elevation gradient |
| `BlastGeometry.js` | `src/three/` | Blast boundary outlines and fills |
| `EquipmentModels.js` | `src/three/` | Procedural drill and MPU meshes |
| `PlaybackTimeline.js` | `src/three/` | Day-by-day schedule state calculation |
| `playbackView.js` | `src/views/` | Main controller: lazy init, sidebar wiring, scene refresh |

## Lazy Initialisation

The Three.js scene is only created when the user first clicks the **3D PLAYBACK** tab. This avoids WebGL overhead when the tab is not used. A `ResizeObserver` on the canvas container ensures the renderer adapts to viewport size changes.

## Performance Notes

- Large KAP files (80MB+ surfaces.json) take 30-60 seconds to decompress and parse in the browser. This is expected for production mine site data.
- Surface geometry is stored as raw `Float32Array` buffer attributes -- no per-frame object creation.
- The render loop only runs while the Playback tab is visible.
