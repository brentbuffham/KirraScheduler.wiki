# Equipment

The Equipment tab manages drill rigs, Mobile Processing Units (MPUs), ancillary fleet (dozers, graders, loaders, excavators, rollers), and personnel. Equipment assignments drive scheduling constraints and capacity calculations.

## Drill Rigs

Each drill rig has:

| Property | Description |
|---|---|
| `id` | Unique identifier (e.g., "PV271-01") |
| `name` | Display name (e.g., "PV271 #1") |
| `type` | Rig type (e.g., "D65", "PV271") |
| `minDiam` / `maxDiam` | Hole diameter capability range in mm |
| `rateM_per_day` | Penetration rate in **m/hr** (despite the field name) |
| `status` | "available", "maintenance", etc. |
| `maintenance` | Array of maintenance windows: `{ start, end, reason }` |

### Default Fleet

| ID | Type | Diameter Range | Pen Rate |
|---|---|---|---|
| D65-01 | D65 | 127-229 mm | 19 m/hr |
| D65-02 | D65 | 127-229 mm | 19 m/hr |
| PV271-01 | PV271 | 200-311 mm | 20 m/hr |
| PV271-02 | PV271 | 200-311 mm | 20 m/hr |
| PV271-03 | PV271 | 200-311 mm | 20 m/hr |
| PV271-04 | PV271 | 200-311 mm | 20 m/hr |

### Maintenance Windows

Maintenance periods block a drill from being scheduled. When a blast's drilling period overlaps with a drill's maintenance window:

- A warning icon appears on the Gantt row
- The affected date cells are shaded with a red tint
- The tooltip shows the maintenance details

Maintenance is defined as date ranges with a reason string (e.g., "5000hr Service", "Track replacement").

## Mobile Processing Units (MPUs)

MPUs are emulsion loading trucks assigned to blasts for the loading phase. **Multiple MPUs can be assigned to a single blast** — the scheduler sums their daily rates to calculate loading duration. For example, 2 MPUs at 100,000 kg/day each = 200,000 kg/day combined, halving the loading time. Some mines run 5 or more MPUs on a single bench.

| Property | Description |
|---|---|
| `id` | Unique identifier (e.g., "MPU-01") |
| `name` | Display name (e.g., "MPU #1") |
| `type` | "Emulsion" |
| `capacity_kg` | Truck capacity in kg |
| `rateKg_per_day` | Loading rate in kg/day |
| `maintenance` | Array of maintenance windows |

MPUs are assigned via the blast modal's multi-select dropdown or by dragging from the sidebar palette onto a LOADING row in the Gantt chart.

## Ancillary Equipment

Ancillary equipment is used during the **Pattern Preparation** phase before drilling begins. These machines prepare the bench floor so drill rigs can safely access the pattern.

| Property | Description |
|---|---|
| `id` | Unique identifier (e.g., "DZ-01", "EX-01") |
| `name` | Display name (e.g., "D9 Dozer #1") |
| `type` | Equipment type: "Dozer", "Grader", "Loader", "Excavator", or "Roller" |
| `rateM2_per_day` | Area prep rate in square metres per day |
| `status` | "available" or "demobilised" |
| `maintenance` | Array of maintenance windows |

### Default Ancillary Fleet

| ID | Type | Rate (m2/day) |
|---|---|---|
| DZ-01 | Dozer | 8,000 |
| DZ-02 | Dozer | 8,000 |
| GR-01 | Grader | 12,000 |
| EX-01 | Excavator | 5,000 |
| LD-01 | Loader | 6,000 |
| RL-01 | Roller | 15,000 |

### Typical Prep Sequence

The floor preparation workflow on a mining bench typically follows this order:

1. **Excavator** pulls the walls and removes overhanging material
2. **Loader** loads out the batter trims and debris
3. **Dozer** rough-preps the floor for drilling access
4. **Grader** grades the floor to a smooth surface
5. **Roller** compacts the floor for final preparation

Any or none of these can be assigned to a blast's prep phase depending on site conditions. See [[Pattern-Preparation]] for full details.

Ancillary equipment is assigned via the blast modal or by dragging from the sidebar palette onto a PATTERN PREP row in the Gantt chart.

## Personnel

Personnel are tracked with role and certification information:

| Property | Description |
|---|---|
| `id` | Personnel ID |
| `name` | Full name |
| `role` | "Drill Operator", "Shot Firer", "Blast Engineer", "Loading Operator", "Drill Offsider" |
| `certifiedTypes` | Array of drill types they are certified to operate |

## Equipment Tab UI

The Equipment tab displays four sections with stat cards at the top:

### Stat Cards

| Card | Description |
|---|---|
| Drill Fleet | Available/total drill rigs |
| MPU Fleet | Available/total MPUs |
| Ancillary Fleet | Available/total ancillary equipment |
| Personnel | Total crew members |

### Tables

1. **Drill Fleet** -- Table of all drill rigs with status, rates, diameter range, and maintenance schedules. Includes Add/Edit/Remove actions. Shows which blasts each rig is assigned to.
2. **MPU Fleet** -- Table of loading trucks with capacity, rates, and assigned blasts. A blast can have multiple MPUs assigned.
3. **Ancillary Equipment** -- Table of dozers, graders, loaders, excavators, and rollers with type, rate (m2/day), status, and assigned blasts.
4. **Personnel** -- Table of crew members with roles and certifications.

Each section has an **Add** button to create new entries and row-level **Edit** / **Delete** actions.
