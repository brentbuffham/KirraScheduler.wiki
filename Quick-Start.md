# Quick Start

## 1. Install Dependencies

```bash
cd KirraScheduler
npm install
```

The only runtime dependency is **Vite** (build tooling). The application itself is vanilla JavaScript with no framework.

## 2. Start the Dev Server

```bash
npm run dev
```

Vite starts a hot-reloading server, typically at `http://localhost:5173/`. Open it in Chrome or any modern browser.

## 3. First Look

When the app loads you will see:

1. **Header** -- App logo, colorblind toggle (CB), light/dark toggle, and an Export button.
2. **Tab bar** -- GANTT SCHEDULE, BLAST OVERVIEW, PATTERN LIBRARY, EXPLOSIVE FORECAST, CONFORMANCE, EQUIPMENT, and IMPORT / DXF.
3. **Gantt tab** (default) -- Summary stat cards at the top, settings controls, and the Gantt chart below.

The app ships with **8 seed blasts** so you can explore immediately.

## 4. Key Interactions

| Action | How |
|---|---|
| Edit a blast | Click the pencil icon on any Gantt row, or right-click > Edit Blast |
| Drag a bar | Click and drag any drilling, loading, or blasting bar left/right to shift dates |
| Split a blast | Right-click a blast in the DRILLING section > Split Drill |
| Collapse a section | Click the DRILLING / LOADING / BLASTING section header |
| Horizontal scroll | Hold **Shift** or **Alt** and scroll the mouse wheel |
| Add a blast | Click **+ Add Blast** in the Gantt settings bar |
| Switch theme | Click the sun/moon icon in the header |
| Colorblind mode | Click the **CB** button in the header |

## 5. Configuration

The **settings bar** above the Gantt chart controls:

| Setting | Description |
|---|---|
| Plan Start | First date of the Gantt timeline |
| Gantt Weeks | Number of weeks displayed |
| Rig Hours | Scheduled hours per day (default 24) |
| Availability | Equipment availability factor (default 0.85) |
| Utilisation | Equipment utilisation factor (default 0.75) |
| Drill % for Load | Percentage of drilling complete before loading can start |
| Drill % for Blast | Percentage of drilling complete before blasting |
| Min Lead Days | Minimum days between load completion and blast |
| Enforce Sequence | Prevent dependency breaches |

**Effective Rig Hours** = Rig Hours x Availability x Utilisation. This value is used to convert penetration rates (m/hr) into production rates (m/day) for drill block scheduling.

## 6. Build for Deployment

```bash
npm run build
```

The `dist/` folder contains a fully static site ready for any web server or CDN.
