# How to Help

Thank you for your interest in contributing to Kirra Scheduler. This page outlines areas where help is needed and how to get started.

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- npm (included with Node.js)
- A modern browser (Chrome, Firefox, Edge)

### Setup

```bash
git clone https://github.com/brentbuffham/KirraScheduler.git
cd KirraScheduler
npm install
npm run dev
```

The development server starts at `http://localhost:5174/`. On first load, choose **Load Example Data** to populate the app with sample blasts and equipment.

### Build

```bash
npm run build     # production build to docs/ (GitHub Pages)
npm run preview   # preview the production build locally
```

---

## Project Overview

Kirra Scheduler is a vanilla JavaScript application (no framework) built with Vite. See [[Architecture]] for the full project structure and module dependency graph.

Key technologies:

| Technology | Usage |
|---|---|
| **Vite 6** | Build system with hot module replacement |
| **Three.js** | 3D pit shell rendering and schedule playback |
| **JSZip** | KAP file decompression |
| **CSS Custom Properties** | Theming (dark, light, colorblind modes) |
| **ES Modules** | All source code uses standard ESM imports |

---

## Areas Where Help Is Needed

### 1. Pattern Preparation Dependency Integration

The Pattern Preparation phase is currently a visual planning aid with manual date entry. We need:

- **Automated dependency linkage** -- Option to enforce that drilling cannot start until prep is complete (`drillStart >= prepStart + prepDays`)
- **Prep duration estimation** -- Calculate prep days from surface area and assigned ancillary equipment rates
- **Prep-to-drill connectors** -- SVG dependency arrows from prep-end to drill-start, similar to the existing drill-to-load connectors

See [[Pattern-Preparation]] and [[Dependencies]] for context.

### 2. Ancillary Equipment Scheduling Conflicts

Currently, ancillary equipment can be assigned to overlapping blasts without warning. We need:

- **Conflict detection** -- Warn when the same excavator/dozer/grader is assigned to two blasts with overlapping prep dates
- **Utilisation tracking** -- Show ancillary equipment utilisation in the Equipment tab, similar to drill fleet stats
- **Maintenance windows** -- Support maintenance scheduling for ancillary equipment (the data model already has a `maintenance` array)

### 3. Multi-MPU Gantt Visualisation

Multiple MPUs can be assigned to a blast to reduce loading time. The loading bar correctly shortens, but we could improve the visual feedback:

- **MPU chip display** -- Show MPU ID chips on the loading bar itself (currently only in the Info column)
- **Load rate tooltip** -- Show the combined load rate and per-MPU breakdown on hover
- **MPU conflict warnings** -- Warn when the same MPU is assigned to two blasts with overlapping loading periods

### 4. Undo/Redo System

There is currently no undo/redo. Every drag, resize, and edit is immediately applied. A command-pattern undo stack would greatly improve usability.

### 5. Gantt Chart Print / PDF Export

Users need to print the Gantt chart for toolbox meetings and notice boards. This requires:

- Rendering the Gantt to a printable format (SVG or canvas)
- Handling multi-page layouts for long schedules
- Including the legend and header information

### 6. Crew Rostering

The personnel data model exists but is not deeply integrated into scheduling. Opportunities include:

- **Shift roster view** -- Show who is working each day
- **Certification enforcement** -- Prevent assigning a drill to a blast when no certified operator is available
- **Crew fatigue tracking** -- Warn when operators exceed consecutive shift limits

### 7. Testing

The project currently has no automated tests. High-value areas for testing:

- **Dependency engine** -- Unit tests for date calculations, multi-MPU rate summing, block-aware thresholds
- **Import parsers** -- Test DXF, KAP, and Kirra project parsing with sample files
- **Gantt rendering** -- Snapshot tests for bar positioning and section layout

### 8. Accessibility

The application could be improved for keyboard navigation and screen reader support:

- **ARIA roles** on Gantt rows and interactive elements
- **Keyboard shortcuts** for common operations (add blast, navigate timeline, collapse sections)
- **Focus management** in dialogs and context menus

### 9. Documentation

- **API documentation** for the dependency engine and block helpers
- **Tutorials** with screenshots for common workflows
- **Video walkthroughs** for new users

---

## Code Style

- **No template literals** -- Use string concatenation: `"Hello " + name + "!"` not `` `Hello ${name}!` ``
- **No frameworks** -- Vanilla DOM manipulation with `innerHTML` and event listeners
- **Step comments** -- Add `// Step N)` comments to complex functions for readability
- **CSS variables** -- All colours and sizing use CSS custom properties for theming
- **Factory pattern** -- Reuse existing factory methods (e.g., `GeometryFactory` in the Kirra App) rather than creating one-off implementations

---

## File Naming Conventions

| Location | Convention | Example |
|---|---|---|
| `src/views/` | camelCase | `ganttView.js` |
| `src/dialogs/` | camelCase | `blastModal.js` |
| `src/engine/` | camelCase | `dependencyEngine.js` |
| `src/three/` | PascalCase | `PitShellRenderer.js` |
| `src/ui/` | camelCase | `ganttDrag.js` |
| `src/io/` | camelCase | `kirraImport.js` |
| `src/aiCommentary/` | `YYYYMMDD-hhmm-Name.md` | `20260223-2245-PatternPrepAndMultiMPU.md` |
| `src/aiPlans/` | `YYYYMMDD-hhmm-PlanName.md` | `20260220-1400-GanttRefactor.md` |

---

## Branching and Pull Requests

1. Create a feature branch from `main`
2. Make your changes with clear, descriptive commits
3. Test locally with `npm run dev`
4. Open a pull request describing what changed and why
5. Include screenshots of visual changes (Gantt layout, Equipment tab, etc.)

---

## Useful Wiki Pages

- [[Architecture]] -- Project structure, module graph, and design decisions
- [[Data-Model]] -- All data structures with field definitions
- [[Gantt-Chart]] -- Gantt layout, interactions, and bar types
- [[Dependencies]] -- How the dependency engine calculates dates
- [[Equipment]] -- Drill rigs, MPUs, ancillary fleet, and personnel
- [[Pattern-Library]] -- Drill and blast pattern definitions
- [[Pattern-Preparation]] -- The floor prep phase
- [[Blast-Overview]] -- Summary table with depth profiles and pattern assignment
- [[Explosive-Forecast]] -- Weekly explosive demand forecast
- [[Conformance]] -- Planned vs actual tracking
- [[Import-Export]] -- File format support and import workflows
- [[Quick-Start]] -- End-to-end user guide

---

## Contact

Kirra Scheduler is developed by **Brent Buffham**. For questions, feature requests, or to discuss contributions, open an issue on the [GitHub repository](https://github.com/brentbuffham/KirraScheduler).
