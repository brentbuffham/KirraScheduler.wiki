# Kirra Scheduler

**Drill & Blast Open Cut Planning**

Kirra Scheduler is a web-based planning tool for scheduling open-cut mining drill and blast operations. It provides an interactive Gantt chart, equipment management, dependency tracking, and import/export capabilities for coordinating drilling rigs, loading crews, and blast timing across multiple blasts.

---

## Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- npm (bundled with Node.js)

### Install and Run

```bash
git clone https://github.com/brentbuffham/KirraScheduler.git
cd KirraScheduler
npm install
npm run dev
```

The development server opens at `http://localhost:5173/` (or the next available port).

### Build for Production

```bash
npm run build
npm run preview   # preview the production build locally
```

Output goes to the `dist/` folder, ready for static hosting.

---

## Pages

- [[Quick-Start]] -- Installation, first run, and configuration
- [[Gantt-Chart]] -- The main scheduling view
- [[Drill-Blocks]] -- Splitting blasts into independently-scheduled blocks
- [[Equipment]] -- Managing drill rigs, MPUs, and personnel
- [[Dependencies]] -- How the dependency engine calculates dates
- [[Import-Export]] -- DXF, Kirra project, and CSV workflows
- [[Theming]] -- Light mode, dark mode, and colorblind mode
- [[Architecture]] -- Project structure and module overview
- [[Data-Model]] -- Blast, block, equipment, and dependency data structures
