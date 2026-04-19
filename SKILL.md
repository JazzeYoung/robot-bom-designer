---
name: robot-bom-designer
description: Use this skill when the user wants to design a robot BOM (Bill of Materials), reference open-source robot teardowns, create or adapt 3D printable structural parts, search for robot components, or design a custom robot based on existing open hardware platforms. Triggers include "robot BOM", "机器人BOM", "bill of materials robot", "3D print robot parts", "robot design", "open source robot", "robot components", "机器人设计", "机器人拆解", or any discussion of robot hardware design and sourcing.
version: 1.0.0
license: MIT
---

# Robot BOM Designer

This skill helps design robot Bills of Materials (BOM) by referencing open-source robot hardware, teardown data, and community platforms. It outputs structured BOMs suitable for procurement, 3D printing planning, and integration with simulation environments.

## When This Skill Applies

- User wants to build a robot and needs a parts list
- User is adapting an existing open-source robot design
- User needs 3D printed part designs or structural CAD guidance
- User wants to reference existing robot teardowns for component selection
- User is estimating cost or sourcing alternatives for robot hardware

---

## Phase 1 — Understand the Robot Requirements

Before generating a BOM, clarify:

1. **Robot type**: arm / mobile base / humanoid / quadruped / custom
2. **DOF (Degrees of Freedom)**: e.g. 5-DOF arm, 12-DOF quadruped
3. **Payload & scale**: desktop (tabletop), human-scale, industrial
4. **Budget range**: hobby (<$200), prosumer ($200–2000), professional (>$2000)
5. **Fabrication capability**: 3D printer available? Machine shop? Off-the-shelf only?
6. **Use case**: teleoperation, autonomous, learning/research, product demo

Use these to match the user against the reference platforms in `references/open-source-robots.md`.

---

## Phase 2 — Reference Open-Source Robots

Search and cross-reference known open-source robot BOMs. See `references/open-source-robots.md` for a curated list.

**Key actions:**
- Use WebSearch to fetch the latest BOM from the reference project's GitHub
- Extract the component list: actuators, frame parts, electronics, fasteners, cables
- Note the 3D printed vs. purchased ratio
- Identify which parts are safety-critical (structural load-bearing, power path)

**Search pattern for live BOM:**
```
site:github.com [robot-name] BOM OR "bill of materials" filetype:csv OR filetype:md OR filetype:xlsx
```

---

## Phase 3 — Design the BOM

Structure the BOM using the template in `references/bom-template.md`. Follow these rules:

### Component Categories (in order)

| # | Category | Examples |
|---|----------|---------|
| 1 | Actuators | Servo, BLDC motor, linear actuator |
| 2 | Frame / Structure | 3D printed parts, extrusion, sheet metal |
| 3 | Electronics | MCU, motor driver, power board, sensors |
| 4 | Power | Battery, BMS, DC-DC converter, wiring |
| 5 | Fasteners | Screws, nuts, bearings, heat inserts |
| 6 | Cables & Connectors | JST, XT60, ribbon, ethernet |
| 7 | Software / Firmware | Optional: board-specific firmware |

### Per-Item Fields

```
| Part Name | Spec | Qty | Unit Price (USD) | Supplier | Part# | 3D Print? | Notes |
```

### Pricing Rules
- Always give a **low / mid / high** range (AliExpress / domestic / premium brand)
- Flag items with long lead time (>2 weeks) with ⚠️
- Flag safety-critical items with 🔴

---

## Phase 4 — 3D Printed Structural Parts

For each 3D printed part in the BOM:

1. **Describe the geometry** in plain language (e.g. "bracket with 4x M3 through-holes, 30mm span, single shear load")
2. **Specify print requirements**: material (PLA / PETG / ASA / TPU), wall thickness, infill %, supports needed
3. **Reference an existing STL** if available from the open-source project
4. **Generate parametric code** if a new part is needed — use OpenSCAD or CadQuery (Python)

For CAD generation, choose the right tool from `references/cad-mcp-options.md`:
- **Simple geometry** → generate OpenSCAD code directly (no MCP needed, just output `.scad` text)
- **Complex multi-body** → use FreeCAD MCP or OpenSCAD MCP if connected
- **Code-first parametric** → use CadQuery Python script (runnable without MCP)

### OpenSCAD Quick Pattern (inline, no MCP)

```openscad
// Motor bracket — parametric
hole_d = 3.2;       // M3 clearance
span   = 30;
thick  = 4;

difference() {
  cube([span, 20, thick]);
  translate([5, 10, 0])  cylinder(h=thick, d=hole_d, $fn=32);
  translate([span-5, 10, 0]) cylinder(h=thick, d=hole_d, $fn=32);
}
```

### CadQuery Quick Pattern (Python, no MCP)

```python
import cadquery as cq

bracket = (
    cq.Workplane("XY")
    .box(30, 20, 4)
    .faces(">Z").workplane()
    .pushPoints([(-10, 0), (10, 0)])
    .hole(3.2)
)
bracket.val().exportStl("bracket.stl")
```

---

## Phase 5 — Output Format

Deliver the BOM as a Markdown table (copy-paste into GitHub/Notion) AND a CSV block:

### Markdown Table Example

| Part | Spec | Qty | Low $ | Mid $ | Supplier | 3D Print? | Notes |
|------|------|-----|-------|-------|----------|-----------|-------|
| STS3215 Servo | 19kg·cm, TTL | 6 | $11 | $14 | Waveshare | No | SO-101 standard |
| Base Link | PLA, 40% infill | 1 | $0.80 | $0.80 | Self-print | Yes | STL in repo |

### CSV Block

```csv
Part,Spec,Qty,Low_USD,Mid_USD,Supplier,PartNo,3D_Print,Notes
STS3215 Servo,"19kg·cm TTL",6,11,14,Waveshare,STS3215,No,SO-101 standard
Base Link,"PLA 40% infill",1,0.80,0.80,Self-print,,Yes,STL in repo
```

---

## Phase 6 — Validation Checklist

Before finalizing, verify:

- [ ] All actuators have matched motor drivers / controllers
- [ ] Power budget: sum of peak motor currents < battery discharge rating
- [ ] All 3D printed structural parts have correct material spec (no PLA for high-heat zones)
- [ ] Fastener sizes are consistent (avoid mixing M2/M3/M4 unnecessarily)
- [ ] At least one open-source reference BOM was consulted
- [ ] CSV output is clean (no commas inside unquoted fields)

---

## Tips & Common Mistakes

- **Servo selection**: For desktop arms, STS3215 (Feetech/Waveshare) or Dynamixel XL330 are the most community-supported. Avoid generic "MG996R" for precision tasks.
- **Frame material**: PETG for structural parts, PLA+ for cosmetic/light-duty. ASA for outdoor UV exposure.
- **Heat inserts**: Always specify M3 heat inserts for any printed part that will be screwed repeatedly.
- **Cable routing**: Design 3D parts with cable channels from the start — retrofitting is painful.
- **BOM versioning**: Name your BOM file `BOM_v1.0_YYYY-MM-DD.csv` for traceability.
