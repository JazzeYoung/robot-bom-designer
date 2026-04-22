---
name: robot-bom-designer
description: Use this skill when the user wants to "design a robot BOM", "generate parts list for a robot", "infer robot internal structure from a sketch or image", "compare robot components with open-source robots", "identify 3D printable parts", "create bill of materials for humanoid/arm/wheeled robot", or asks "what components does this robot need". Also activates for Chinese phrases like "机器人BOM设计", "零件清单", "从草图推断结构", "3D打印件".
version: 1.0.0
license: MIT
---

# Robot BOM Designer

AI-driven skill for generating structured Robot Bills of Materials from concept sketches, descriptions, or reference images — with 3D print guidance and open-source cross-validation.

---

## Core Workflow

### Step 1 — Input Capture

Accept one or more of:
- **Image/sketch** (uploaded photo, hand-drawn scan, CAD screenshot)
- **Text description** ("bipedal humanoid, 1.2m tall, 6-DOF arms, stereo vision")
- **Reference robot** ("similar to Poppy Humanoid but smaller")
- **Partial BOM** (user already has some parts, needs completion)

### Step 2 — External Shape Analysis

From the sketch/description, extract:
```
□ Robot category: humanoid / arm / wheeled / quadruped / hand / custom
□ Overall dimensions (height, reach, payload estimate)
□ Number of limbs / degrees of freedom (DOF)
□ Visible external features: cameras, grippers, wheels, displays
□ Power source hint: wired / battery pack visible?
```

### Step 3 — Internal Structure Inference

Map external observations to internal subsystems using this reasoning chain:

#### 3A. Drive / Actuation System
- Count joints visible → estimate actuator count
- Size/torque class:
  - Finger joints → micro servos (< 5kg·cm) or tendon-driven
  - Wrist/elbow → mid-range servo (5–20kg·cm, e.g. Dynamixel XL430)
  - Shoulder/hip → high-torque servo/quasi-direct-drive (20–100kg·cm, e.g. Dynamixel MX-106, AK80-9)
  - Knee → high-torque + harmonic gear (> 100kg·cm)
- Suggest: Dynamixel series / HEBI / T-Motor AK / cheap RC servo by tier

#### 3B. Sensing System
- Eyes / stereo camera → Intel RealSense D435i / ZED Mini / OAK-D
- Single webcam → Logitech C920 / Arducam
- Head-mounted → IMU (MPU-6050 or ICM-42688) always recommended
- Foot / pressure → FSR sensors
- Proximity → TOF (VL53L1X) or ultrasonic (HC-SR04)

#### 3C. Control & Compute System
- Joint count ≤ 6 → Arduino Mega / ESP32 sufficient
- Joint count 7–20 → Raspberry Pi 5 + CAN bus controller
- Joint count > 20 or vision needed → Jetson Orin NX / Intel NUC + co-processor
- Always suggest: separate motor controller board (ODrive / VESC / custom)

#### 3D. Power System
- Estimate total watt-draw: (actuator count × avg_watt) + compute + sensors
- Battery: LiPo 4S–6S for portability; suggest mAh for 1-hour runtime
- Power distribution: 5V reg (for logic) + 12/24V bus (for motors)
- Always include: fuse, E-stop, battery monitor

#### 3E. Structural Frame
- 3D-printable candidates: brackets, link segments, finger phalanges, camera mounts, cable guides
- Off-the-shelf candidates: aluminum extrusion (2020/3030), carbon tube, bearings, fasteners
- Material recommendation: PLA+ for prototyping, PETG/ABS for stress parts, TPU for gripper pads

### Step 4 — BOM Output Format

Output a layered BOM in Markdown table, then offer CSV export:

```markdown
## BOM — [Robot Name] — Generated [date]

### System: Drive / Actuation
| # | Part Name | Spec | Qty | Unit Cost (USD) | Subtotal | Source | 3D Print? | Notes |
|---|-----------|------|-----|-----------------|----------|--------|-----------|-------|
| 1 | Dynamixel XL430-W250 | 2.5W, 12V, 1.1Nm | 6 | $49 | $294 | Robotis | ❌ | Wrist/elbow |
| 2 | AK80-9 Quasi-Direct Drive | 9:1, 24V, 18Nm | 2 | $185 | $370 | T-Motor | ❌ | Shoulder |
...

### System: Sensing
...

### System: Control & Compute
...

### System: Power
...

### System: Structure (3D Printed)
| # | Part Name | Material | Print Time (est.) | Qty | Notes |
|---|-----------|----------|-------------------|-----|-------|
| 1 | Upper arm link | PETG | 4h | 2 | Left/right mirror |
...

### System: Structure (Off-the-shelf)
...

---
**Total BOM Cost Estimate: $XXX – $XXX**
**3D Print Mass Estimate: ~XXX g**
```

### Step 5 — 3D Print & CAD Guidance

For each 3D-printed part, provide:
1. **Recommended tool**: OpenSCAD (parametric, scriptable) or FreeCAD (GUI, assembly support)
2. **Key design constraints**: wall thickness ≥ 2mm, infill 30–50%, supports needed Y/N
3. **STL source if open-source exists**: link to Thingiverse / Printables / GitHub

#### CAD MCP Integration (if available)
If user has a CAD MCP connected, offer to generate code directly:

**OpenSCAD MCP** → generate `.scad` parametric scripts:
```scad
// Example: arm_link.scad
length = 150;  // mm
width = 30;
wall = 3;
module arm_link() {
  difference() {
    cube([length, width, width]);
    // servo mount hole pattern
    translate([10, width/2, 0]) cylinder(h=wall+1, r=3);
  }
}
arm_link();
```

**FreeCAD MCP** → send assembly commands via RPC
**CadQuery** → Python script for headless CI/CD integration

### Step 6 — Open-Source Cross-Validation

Compare generated BOM against reference robots. Flag:
- ⚠️ Under-specced: "Poppy uses MX-64 here; your choice may lack torque"
- ✅ Aligned: "DexHand uses similar tendon routing — reuse their STLs"
- 💡 Cost saving: "BCN3D Moveo uses NEMA17 steppers here — 60% cheaper"

Reference repos to check:
- [Poppy Humanoid](https://github.com/poppy-project/poppy-humanoid)
- [Berkeley Humanoid Lite](https://arxiv.org/html/2504.17249v1)
- [DexHand](https://github.com/iotdesignshop/dexhand-mechanical-build)
- [BCN3D Moveo](https://github.com/BCN3D/BCN3D-Moveo)
- [awesome-open-source-robots](https://github.com/stephane-caron/awesome-open-source-robots)

---

## Sketch → Structure Inference Rules (Quick Reference)

| External Clue | Inferred Component |
|---------------|--------------------|
| Round joint at shoulder | High-torque servo + bearing |
| Thin finger segments | Tendon/cable drive or micro servo |
| Flat panel on chest | Embedded display or battery door |
| Dome on head | 360° LiDAR or camera array |
| Wheel base | DC motor + encoder + motor driver |
| Cable routing channels | CAN bus / RS-485 daisy chain |
| Ventilation slots | Active cooling for compute |
| Spring/elastomer at ankle | Series Elastic Actuator (SEA) |

---

## Output Options

After generating BOM, offer:
- `[E] Export CSV` — save to `robot_bom.csv`
- `[C] Generate CAD script` — OpenSCAD or CadQuery for 3D-printed parts
- `[R] Reference compare` — diff against chosen open-source robot
- `[S] Sourcing links` — add Alibaba / LCSC / Mouser / Robotis links
- `[P] Print checklist` — filament estimate, print time, settings per part
