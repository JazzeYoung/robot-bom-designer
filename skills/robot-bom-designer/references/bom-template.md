# BOM Template & Output Formats

## Standard BOM Table (Markdown)

Copy this template when generating a robot BOM:

```markdown
# Robot BOM — [PROJECT NAME]
**Generated**: [DATE]  
**Robot Type**: [humanoid / arm / wheeled / hand / custom]  
**Target DOF**: [N]  
**Estimated Total Cost**: $[MIN]–$[MAX]  
**3D Print Mass**: ~[N] g | Print Time: ~[N] hours  

---

## 1. Drive & Actuation

| # | Part | Spec | Qty | Unit $ | Total $ | Source | 3D Print | Confidence | Notes |
|---|------|------|-----|--------|---------|--------|----------|------------|-------|
| 1 | [Actuator name] | [voltage, torque, protocol] | [N] | $[X] | $[X×N] | [vendor] | ❌ | ✅ High | [joint location] |

**Subsystem Subtotal**: $[X]

---

## 2. Sensing

| # | Part | Spec | Qty | Unit $ | Total $ | Source | 3D Print | Confidence | Notes |
|---|------|------|-----|--------|---------|--------|----------|------------|-------|
| 1 | [Sensor name] | [resolution, interface] | [N] | $[X] | $[X×N] | [vendor] | ❌ | ✅/🔶/❓ | [location] |

**Subsystem Subtotal**: $[X]

---

## 3. Control & Compute

| # | Part | Spec | Qty | Unit $ | Total $ | Source | 3D Print | Confidence | Notes |
|---|------|------|-----|--------|---------|--------|----------|------------|-------|
| 1 | [SBC/MCU] | [CPU, RAM, OS] | 1 | $[X] | $[X] | [vendor] | ❌ | ✅ | [role] |

**Subsystem Subtotal**: $[X]

---

## 4. Power System

| # | Part | Spec | Qty | Unit $ | Total $ | Source | 3D Print | Confidence | Notes |
|---|------|------|-----|--------|---------|--------|----------|------------|-------|
| 1 | LiPo Battery | [S cell, mAh, C rating] | [N] | $[X] | $[X] | HobbyKing/Amazon | ❌ | 🔶 | [runtime estimate] |
| 2 | BMS/Power dist board | [max A, cell count] | 1 | $[X] | $[X] | LCSC/Amazon | ❌ | 🔶 | |
| 3 | 5V Buck converter | [A rating] | [N] | $[X] | $[X] | LCSC | ❌ | ✅ | Logic power |
| 4 | E-stop button | Normally closed, 10A | 1 | $[X] | $[X] | Amazon | ❌ | ✅ | Safety |

**Subsystem Subtotal**: $[X]

---

## 5. Structure — 3D Printed Parts

| # | Part Name | Material | Infill | Supports | Print Time | Qty | STL Source | Notes |
|---|-----------|----------|--------|----------|------------|-----|------------|-------|
| 1 | [Part name] | PETG | 40% | Yes/No | [Nh] | [N] | [link or "custom"] | [function] |

**Total Print Mass**: ~[N] g  
**Total Print Time**: ~[N] hours

---

## 6. Structure — Off-the-Shelf

| # | Part | Spec | Qty | Unit $ | Total $ | Source | Notes |
|---|------|------|-----|--------|---------|--------|-------|
| 1 | Aluminum extrusion | 2020, [length]mm | [N] | $[X] | $[X] | Misumi/Amazon | Frame |
| 2 | Ball bearing | [OD×ID×W] mm | [N] | $[X] | $[X] | Amazon | Joint |
| 3 | M3×8 screw | DIN912, stainless | [N] | $[X] | $[X] | FastenerPlace | |

**Subsystem Subtotal**: $[X]

---

## 7. Cables & Connectors

| # | Part | Spec | Qty | Unit $ | Total $ | Source |
|---|------|------|-----|--------|---------|--------|
| 1 | JST-XH connectors | 2/3/4-pin kit | 1 set | $[X] | $[X] | Amazon |
| 2 | XT60 connectors | male+female pair | [N] | $[X] | $[X] | Amazon |
| 3 | Servo cable | 300mm, 3-pin | [N] | $[X] | $[X] | Robotis |

---

## Cost Summary

| Subsystem | Cost |
|-----------|------|
| Drive & Actuation | $[X] |
| Sensing | $[X] |
| Control & Compute | $[X] |
| Power System | $[X] |
| Structure (3D Print materials) | $[X] |
| Structure (Off-the-shelf) | $[X] |
| Cables & Connectors | $[X] |
| **TOTAL** | **$[X]** |

---

## Recommended Sourcing

| Region | Platform | Best For |
|--------|----------|----------|
| 🌏 China | [Taobao](https://taobao.com) / [1688](https://1688.com) | Cheapest bulk parts |
| 🌏 China | [LCSC](https://lcsc.com) | Electronic components |
| 🌍 Global | [Robotis](https://robotis.us) | Dynamixel servos |
| 🌍 Global | [T-Motor](https://tmotor.com) | AK series QDD motors |
| 🌍 Global | [Mouser](https://mouser.com) / [DigiKey](https://digikey.com) | Sensors, ICs |
| 🌎 US/EU | [Amazon](https://amazon.com) | Fast shipping, misc hardware |
| 🌎 US/EU | [McMaster-Carr](https://mcmaster.com) | Precision hardware |
```

---

## CSV Export Format

When user requests CSV export, generate:

```csv
subsystem,part_name,spec,qty,unit_cost_usd,total_cost_usd,source,3d_print,confidence,notes
Drive,Dynamixel XL430-W250,"12V, 2.5W, 1.1Nm",6,49,294,Robotis,No,High,Wrist/elbow joints
Sensing,Intel RealSense D435i,"Stereo RGB+D, USB3",1,179,179,Amazon,No,High,Head-mounted
...
```
