# Architecture

Kirra Scheduler is a vanilla JavaScript application built with **Vite** (v6). No frameworks — just ES modules, CSS custom properties, and the DOM API.

## Developer Setup

Requires [Node.js](https://nodejs.org/) v18+ and npm.

```bash
git clone https://github.com/brentbuffham/KirraScheduler.git
cd KirraScheduler
npm install
npm run dev       # development server with hot reload
npm run build     # production build to dist/
npm run preview   # preview the production build locally
```

## Project Structure

```
KirraScheduler/
  index.html              Entry point — all HTML markup
  package.json            Vite dev dependency only
  vite.config.js          (default config)
  public/
    icons/                Static assets (app icons)
  dist/                   Production build output
  src/
    main.js               Application entry — wires up all modules
    styles/
      main.css            All CSS including theming variables
    state/
      appState.js          Global APP object, seed blast data
      equipmentState.js    Drill fleet, MPUs, personnel, helpers
    engine/
      dependencyEngine.js  Date calculation and dependency logic
      blockHelpers.js      Drill block split/merge/calc utilities
    views/
      ganttView.js         Gantt chart rendering (largest module)
      blastOverview.js     Blast summary table
      equipmentView.js     Equipment management tables
      forecastView.js      Explosive forecast dashboard
      conformanceView.js   Conformance tracking
      patternLibrary.js    Blast pattern reference
    dialogs/
      blastModal.js        Add/edit blast form
      blockEditModal.js    Per-block drill assignment and rates
      equipmentModal.js    Add/edit equipment forms
    ui/
      tabs.js              Tab navigation controller
      contextMenu.js       Right-click menu with block operations
      ganttDrag.js          Drag-to-reschedule on Gantt bars
      ganttConnectors.js    SVG dependency arrows overlay
      tooltip.js           Hover tooltips for Gantt bars
      themeToggle.js        Light/dark + colorblind mode toggles
      modal.js              Generic modal show/hide utility
    io/
      kirraImport.js        Kirra project file parser
      dxfImport.js          DXF blast hole importer
      importPreview.js      Import confirmation dialog
      exportSchedule.js     JSON schedule export
      dropZone.js           Drag-and-drop file handler
    utils/
      dateUtils.js          Date arithmetic and formatting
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

  ganttView --> appState[appState.js]
  depEngine --> appState
  blockHelpers --> appState
  ganttView --> equipState[equipmentState.js]
  depEngine --> equipState
  blockHelpers --> equipState

  ganttView --> dateUtils[dateUtils.js]
  depEngine --> dateUtils
  blockHelpers --> dateUtils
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
