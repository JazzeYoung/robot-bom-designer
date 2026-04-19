# CAD MCP Options for Robot Structural Design

When the user needs to create or modify 3D printable structural parts, choose the right tool based on what's available.

---

## Decision Tree

```
Need a 3D printed part?
│
├─ Simple geometry (bracket, spacer, mount, plate)?
│   └─ Generate OpenSCAD code inline — no MCP needed
│       Output: .scad file the user opens locally
│
├─ Medium complexity (multi-body, assembly, gear)?
│   ├─ FreeCAD MCP connected? → Use freecad-mcp
│   ├─ OpenSCAD MCP connected? → Use openscad-mcp-server
│   └─ Neither → Generate CadQuery Python script
│
├─ Complex (surfacing, organic shapes, topology opt)?
│   ├─ Blender MCP connected? → Use blender-mcp (mesh modeling)
│   └─ Neither → Describe geometry, recommend Fusion 360 / OnShape manually
│
└─ PCB enclosure / electronics housing?
    └─ Generate OpenSCAD or CadQuery with known PCB dimensions
```

---

## Available MCP Servers (as of 2026)

### 1. FreeCAD MCP
- **GitHub**: https://github.com/neka-nat/freecad-mcp (617 stars)
- **Also**: https://github.com/contextform/freecad-mcp
- **What it does**: Controls FreeCAD via natural language — create sketches, extrusions, boolean ops, export STL/STEP
- **Best for**: Parametric solid modeling, assemblies, engineering drawings
- **Requires**: FreeCAD installed locally + MCP server running
- **Setup**:
  ```bash
  pip install freecad-mcp
  # or clone and run the server
  ```
- **Capability level**: High — full parametric CAD

### 2. OpenSCAD MCP Server
- **GitHub**: https://github.com/jhacksman/OpenSCAD-MCP-Server (135 stars)
- **PulseMCP**: https://www.pulsemcp.com/servers/jhacksman-openscad
- **What it does**: Takes user prompt → generates OpenSCAD code → renders preview image + exports 3D file
- **Best for**: Quick parametric parts, 3D printing prep
- **Requires**: OpenSCAD installed locally
- **Capability level**: Medium — text-to-3D via code generation

### 3. Blender MCP
- **Stars**: ~17,800 (most popular CAD-adjacent MCP)
- **What it does**: Controls Blender via natural language
- **Best for**: Organic shapes, animation rigs, visual rendering of robot designs
- **Not ideal for**: Precision engineering (tolerances, holes, threads)
- **Capability level**: High for mesh modeling, low for engineering CAD

### 4. KiCad MCP
- **Stars**: ~405
- **What it does**: PCB design automation
- **Best for**: Custom motor driver boards, sensor breakouts
- **Not a 3D structural tool** — but relevant for robot electronics BOM

---

## No MCP Available — Code-First Alternatives

### OpenSCAD (inline code, no MCP)
Output raw `.scad` text that the user copies into OpenSCAD app:

```openscad
// Servo mount bracket for STS3215
servo_w = 40;
servo_h = 20;
wall = 3;
hole_d = 3.2; // M3 clearance

difference() {
  union() {
    cube([servo_w + wall*2, servo_h + wall*2, wall]);
    // mounting tabs
    translate([-10, 5, 0]) cube([10, 10, wall]);
    translate([servo_w + wall*2, 5, 0]) cube([10, 10, wall]);
  }
  // servo cavity
  translate([wall, wall, -0.1])
    cube([servo_w, servo_h, wall + 0.2]);
  // mounting holes
  for(x = [-5, servo_w + wall*2 + 5])
    translate([x, 10, -0.1]) cylinder(h=wall+0.2, d=hole_d, $fn=32);
}
```

### CadQuery (Python, no MCP)
Runnable with `pip install cadquery`:

```python
import cadquery as cq

# Parametric link arm
length = 80   # mm
width  = 20
thick  = 4
hole_d = 3.2  # M3

result = (
    cq.Workplane("XY")
    .box(length, width, thick)
    .faces(">Z").workplane()
    .pushPoints([(-length/2 + 8, 0), (length/2 - 8, 0)])
    .hole(hole_d)
)

result.val().exportStl("link_arm.stl")
result.val().exportStep("link_arm.step")
```

### Build123d (modern CadQuery alternative)
```python
from build123d import *

with BuildPart() as bracket:
    Box(80, 20, 4)
    with Locations((-32, 0, 2), (32, 0, 2)):
        Hole(1.6)  # M3 = 3.2mm diameter → radius 1.6

export_stl(bracket.part, "bracket.stl")
```

---

## 3D Print Spec Quick Reference

| Material | Use Case | Temp Resistance | Notes |
|----------|----------|----------------|-------|
| PLA | Cosmetic, light load | ~60°C | Easiest to print |
| PLA+ | General structural | ~65°C | Better layer adhesion |
| PETG | Structural, outdoor | ~80°C | Slight flex, food-safe |
| ASA | UV/outdoor exposure | ~95°C | Replace ABS in most cases |
| TPU 95A | Grippers, dampers | ~80°C | Flexible, abrasion-resistant |
| PA-CF | High-load joints | ~150°C | Stiff, strong, expensive |

### Standard Print Settings for Robot Structural Parts
```
Layer height:  0.2mm (0.15mm for fine features)
Wall count:    4–6 perimeters
Infill:        40% gyroid or honeycomb
Supports:      Only if overhang > 45°
Heat inserts:  M3 × 4mm (press in with soldering iron at ~200°C)
```

---

## Recommending CAD Tools to the User

When no MCP is connected and geometry is too complex for inline code, recommend:

| Tool | Free? | Best For | URL |
|------|-------|---------|-----|
| Onshape | Free (edu/hobbyist) | Full parametric CAD, browser-based | onshape.com |
| FreeCAD | Free | Offline parametric CAD | freecad.org |
| Fusion 360 | Free (hobbyist) | Professional-grade | autodesk.com |
| OpenSCAD | Free | Code-driven parametric | openscad.org |
| Tinkercad | Free | Beginners | tinkercad.com |
