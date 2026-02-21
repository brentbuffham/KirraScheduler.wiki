# Equipment

The Equipment tab manages drill rigs, Mobile Processing Units (MPUs), and personnel. Equipment assignments drive scheduling constraints and capacity calculations.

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

MPUs are emulsion loading trucks assigned to blasts for the loading phase.

| Property | Description |
|---|---|
| `id` | Unique identifier (e.g., "MPU-01") |
| `type` | "Emulsion" |
| `capacity_kg` | Truck capacity in kg |
| `rateKg_per_day` | Loading rate in kg/day |
| `maintenance` | Array of maintenance windows |

## Personnel

Personnel are tracked with role and certification information:

| Property | Description |
|---|---|
| `id` | Personnel ID |
| `name` | Full name |
| `role` | "Drill Operator", "Shot Firer", "Blast Engineer", "Loading Operator", "Drill Offsider" |
| `certifiedTypes` | Array of drill types they are certified to operate |

## Equipment Tab UI

The Equipment tab displays three sections:

1. **Drill Fleet** -- Table of all drill rigs with status, rates, and maintenance schedules. Includes Add/Edit/Remove actions.
2. **MPU Fleet** -- Table of loading trucks with capacity and rates.
3. **Personnel** -- Table of crew members with roles and certifications.

Each section has an **Add** button to create new entries and row-level **Edit** / **Delete** actions.
