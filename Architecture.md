# Architecture

Kirra Scheduler is a vanilla JavaScript application built with **Vite** (v6). No frameworks — just ES modules, CSS custom properties, and the DOM API.

## Developer Setup

Requires [Node.js](https://nodejs.org/) v18+ and npm.

```bash
git clone https://github.com/brentbuffham/KirraScheduler.git
cd KirraScheduler
npm install
npm run dev       # development server with hot reload (port 5174)
npm run build     # production build to docs/
npm run preview   # preview the production build locally
```

## Project Structure

```
KirraScheduler/
  index.html              Entry point — all HTML markup
  package.json            Dependencies: three, jszip (+ vite dev)
  vite.config.js          Base path, output dir config
  public/
    icons/                Static assets (app icons)
  docs/                   Production build output (GitHub Pages, custom domain: kirra-scheduler.com)
  src/
    main.js               Application entry — wires up all modules
    styles/
      main.css            All CSS including theming variables
      playback.css        3D Playback tab styles (sidebar, timeline, viewport)
    state/
      appState.js          Global APP object, seed blast data
      equipmentState.js    Drill fleet, MPUs, ancillary fleet, personnel, helpers
      delayTypes.js        Delay type definitions (UD, SD, SM, UM, UP, SP, UW, SW, LP)
      crewRoles.js         Crew role definitions (OP, FT, SF) and allocation helpers
    engine/
      dependencyEngine.js  Date calculation and dependency logic
      blockHelpers.js      Drill block split/merge/calc utilities
      autoCalc.js          Recalculate drill/load/prep days from equipment rates
      fleetConflicts.js    Daily drill usage map and over-allocation detection
      depthBinning.js      Vertical ray-casting through solids for depth histograms
    views/
      ganttView.js         Gantt chart rendering (largest module)
      blastOverview.js     Blast summary table with depth profiles and pattern drop
      blastCalendar.js     Calendar month-grid sub-tab for blast overview
      equipmentView.js     Equipment management tables
      forecastView.js      Explosive forecast dashboard (weekly buckets)
      conformanceView.js   Conformance tracking (CSV import, API providers)
      patternLibrary.js    Pattern cards, CSV import/export, add/edit/copy dialog
      playbackView.js      3D Playback — lazy init, sidebar, scene refresh
    three/
      PlaybackScene.js     Three.js scene, camera, lights, orbit controls
      PitShellRenderer.js  Triangulated surface meshes with elevation gradient
      BlastGeometry.js     Blast boundary outlines and fills
      EquipmentModels.js   Procedural drill and MPU meshes
      PlaybackTimeline.js  Day-by-day schedule state calculation
    dialogs/
      blastModal.js        Add/edit blast form (incl. prep phase and multi-MPU)
      blockEditModal.js    Per-block drill assignment and rates
      equipmentModal.js    Add/edit equipment forms
      startupDialog.js     First-run welcome dialog (examples vs fresh start)
      resetDialog.js       Reset scheduler state dialog
    ui/
      tabs.js              Tab navigation controller
      contextMenu.js       Right-click menu with block operations
      ganttDrag.js          Drag-to-reschedule on Gantt bars (incl. prep phase)
      ganttResize.js        Resize-to-reschedule on Gantt bars (incl. prep phase)
      ganttSelect.js        Multi-select for Gantt rows
      ganttReorder.js       Drag-to-reorder blast rows in Gantt
      ganttConnectors.js    SVG dependency arrows overlay
      delayPalette.js       Sidebar palette: drills, MPUs, ancillary, crew, delays, patterns
      tooltip.js           Hover tooltips for Gantt bars
      themeToggle.js        Light/dark + colorblind mode toggles
      modal.js              Generic modal show/hide utility
    io/
      kirraImport.js        Kirra project file parser (.kirra / .json)
      kapImport.js          KAP file parser (.kap ZIP archive, uses JSZip)
      dxfImport.js          DXF blast hole importer
      importPreview.js      Import confirmation dialog
      exportSchedule.js     KGP + CSV export, pattern/equipment template exports
      calendarExport.js     iCal (.ics) and calendar CSV export
      equipmentLibrary.js   Equipment fleet CSV template/library import/export
      dropZone.js           Drag-and-drop file handler
    utils/
      dateUtils.js          Date arithmetic and formatting
    aiCommentary/           AI agent session notes (dated markdown)
    aiPlans/                AI agent implementation plans (dated markdown)
```

## Module Dependency Graph

```mermaid
graph TD
  main[main.js] --> ganttView[ganttView.js]
  main --> blastOverview[blastOverview.js]
  main --> equipmentView[equipmentView.js]
  main --> forecastView[forecastView.js]
  main --> conformanceView[conformanceView.js]
  main --> patternLibrary[patternLibrary.js]
  main --> playbackView[playbackView.js]
  main --> tabs[tabs.js]
  main --> contextMenu[contextMenu.js]
  main --> blastModal[blastModal.js]
  main --> blockEditModal[blockEditModal.js]
  main --> equipmentModal[equipmentModal.js]
  main --> themeToggle[themeToggle.js]
  main --> importPreview[importPreview.js]
  main --> exportSchedule[exportSchedule.js]
  main --> dropZone[dropZone.js]
  main --> depEngine[dependencyEngine.js]
  main --> kapImport[kapImport.js]

  ganttView --> depEngine
  ganttView --> blockHelpers[blockHelpers.js]
  ganttView --> ganttDrag[ganttDrag.js]
  ganttView --> ganttConnectors[ganttConnectors.js]
  ganttView --> tooltip[tooltip.js]
  ganttView --> contextMenu
  ganttView --> blastModal

  contextMenu --> blockHelpers
  contextMenu --> depEngine
  blockEditModal --> blockHelpers
  ganttDrag --> blockHelpers
  depEngine --> blockHelpers

  playbackView --> playbackScene[PlaybackScene.js]
  playbackView --> pitShell[PitShellRenderer.js]
  playbackView --> blastGeom[BlastGeometry.js]
  playbackView --> equipModels[EquipmentModels.js]
  playbackView --> timeline[PlaybackTimeline.js]

  kapImport --> jszip[JSZip]

  ganttView --> appState[appState.js]
  depEngine --> appState
  blockHelpers --> appState
  playbackView --> appState
  kapImport --> appState
  ganttView --> equipState[equipmentState.js]
  depEngine --> equipState
  blockHelpers --> equipState

  ganttView --> dateUtils[dateUtils.js]
  depEngine --> dateUtils
  blockHelpers --> dateUtils

  playbackScene --> three[Three.js]
  pitShell --> three
  blastGeom --> three
  equipModels --> three
```

## Key Design Decisions

### No Framework

The application is intentionally framework-free. Views render by building HTML strings and setting `innerHTML`. This keeps the bundle tiny (~83KB gzipped) and avoids framework churn.

### CSS-Driven Theming

All colours, spacing, and radii are CSS custom properties. Theme switching is a single attribute change on `<html>`, and every component adapts instantly — including dynamically-drawn SVG connectors.

### Effective Hours Pattern

Penetration rates are stored in m/hr on equipment and blocks. The conversion to m/day happens at calculation time using the user's configured rig hours, availability, and utilisation. This allows the same rate data to produce different schedules when operational parameters change.

### Block Architecture

Drill blocks are an optional overlay on the blast data model. A blast without `drillBlocks` uses the simple `drillStart` + `drillDays` fields. When blocks exist, those fields are derived from the blocks. The dependency engine, Gantt renderer, drag handler, and connectors all check `hasBlocks()` to branch into block-aware logic.

### Stateless Rendering

Every call to `renderGantt()` rebuilds the entire Gantt DOM from scratch. This is simple and avoids stale-state bugs. Event listeners are re-attached after each render. Performance is acceptable because the blast count is typically in the tens, not thousands.

### Lazy 3D Initialisation

The Three.js scene, WebGL renderer, and orbit controls are only created when the user first clicks the 3D PLAYBACK tab. This avoids WebGL context overhead when the tab is never used. A `ResizeObserver` handles viewport size changes. The render loop only runs while the Playback tab is visible.

### Local Origin Transform

Mining coordinates are large UTM values (6-7 digits). To maintain GPU floating-point precision, the 3D scene subtracts a centroid from all coordinates before sending them to Three.js. This matches the 2D canvas approach used by the Kirra App. Z elevations are never transformed.

### KAP Import via JSZip

The `.kap` file format (Kirra Application Project) is a ZIP archive containing JSON files. JSZip handles decompression in the browser. Surface data can be 80MB+ uncompressed, so parsing is asynchronous but the `JSON.parse` call is necessarily synchronous and may block the main thread for large files.
