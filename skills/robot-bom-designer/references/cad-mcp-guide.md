# CAD MCP Guide for Robot Design

## Available CAD MCP Servers (2025–2026)

When generating 3D printable parts for robots, these MCP servers provide AI-native CAD control:

---

## 1. FreeCAD MCP ⭐ Recommended for Robot Assembly

**GitHub**: https://github.com/proximile/FreeCAD-MCP  
**Stars**: 617 | **Language**: Python | **License**: MIT

### Capabilities
- Natural language → parametric 3D solid modeling
- Built-in parts library (bearings, fasteners, motors)
- Assembly support (joint constraints)
- Vision AI analysis of existing CAD files
- Docker-containerized headless execution

### Setup
```bash
# Install FreeCAD
brew install --cask freecad  # macOS

# Install MCP server
pip install freecad-mcp

# Add to Claude Desktop config
{
  "mcpServers": {
    "freecad": {
      "command": "freecad-mcp",
      "args": ["--headless"]
    }
  }
}
```

### Example Commands (via Claude)
- "Create a servo bracket for MX-64, mounting hole pattern 50×50mm"
- "Generate an arm link 150mm long with 8mm bore each end"
- "Add a M3 heat insert pattern to this plate"

---

## 2. OpenSCAD MCP ⭐ Best for Parametric Scripts

**GitHub**: https://github.com/jhacksman/openscad-mcp-server  
**Stars**: 135 | **Language**: Python | **License**: MIT

### Capabilities
- Text → `.scad` parametric script generation
- STL export ready for slicing
- Multi-view reconstruction
- Gemini vision integration for sketch-to-code

### Setup
```bash
pip install openscad-mcp-server
# Requires OpenSCAD installed: https://openscad.org/downloads
```

### Example Output
```scad
// servo_bracket.scad — generated
servo_w = 40.2; servo_h = 36.0;
wall = 3;
module servo_bracket(length=60) {
  difference() {
    cube([length, servo_w + wall*2, servo_h + wall*2]);
    translate([wall, wall, wall])
      cube([length, servo_w, servo_h]);
    // Mounting holes
    for(x = [10, length-10])
      translate([x, (servo_w+wall*2)/2, 0])
        cylinder(h=wall+1, r=1.5);
  }
}
servo_bracket();
```

---

## 3. CadQuery ⭐ Best for Headless / CI Integration

**GitHub**: https://github.com/CadQuery/cadquery  
**Stars**: 3k+ | **Language**: Python | **License**: Apache 2.0

### Why for Robots
- Pure Python, no GUI dependency → runs in CI/CD pipelines
- STEP / STL / DXF export
- Text-to-CadQuery model: https://arxiv.org/html/2505.06507v1

### Example
```python
import cadquery as cq

result = (
    cq.Workplane("XY")
    .box(150, 30, 20)  # arm link
    .faces(">Z").workplane()
    .pushPoints([(-60, 0), (60, 0)])
    .hole(8)  # shaft bores
    .edges("|Z").fillet(2)
)
result.save("arm_link.stl")
```

---

## 4. KiCad MCP — Electronics / PCB Design

**GitHub**: https://github.com/antropos/kicad-mcp  
**Stars**: 405 | **License**: MIT

### Use for Robots
- Motor controller PCB layout
- Sensor breakout board design
- Power distribution board

---

## 5. Blender MCP — Visualization

**GitHub**: https://github.com/ahujasid/blender-mcp  
**Stars**: 17,800

### Use for Robots
- Assembly visualization / renders for documentation
- Export to URDF via Phobos addon (ROS simulation)

---

## Decision Matrix

```
Need parametric, printable parts?
  ├─ Want GUI + assembly → FreeCAD MCP
  ├─ Want script/code → OpenSCAD MCP
  └─ Want Python/CI → CadQuery

Need PCB design? → KiCad MCP

Need visualization/URDF? → Blender MCP
```

---

## No CAD MCP Available?

If no CAD MCP is connected, the skill will:
1. Generate **OpenSCAD scripts** as plain text (user pastes into OpenSCAD)
2. Generate **CadQuery Python scripts** (user runs locally)
3. Link to existing **Thingiverse / Printables** models for standard parts
4. Recommend **Onshape** (free, browser-based) with assembly templates
