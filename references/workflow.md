# Robot BOM Design Workflow

A step-by-step reference for going from "I want to build a robot" to a complete, actionable BOM.

---

## Step 0 — Gather Requirements (5 min)

Ask the user these questions (or infer from context):

```
1. Robot type?         arm / mobile / quadruped / humanoid / custom
2. Primary task?       pick-and-place / locomotion / teleoperation / research
3. DOF needed?         e.g. 5-DOF arm, 12-DOF quadruped
4. Budget?             <$200 / $200–2000 / $2000–10000 / research-grade
5. Fabrication?        3D printer (FDM) / laser cut / off-the-shelf only
6. Compute target?     Raspberry Pi / Jetson / x86 mini-PC / cloud-connected
7. Power source?       wall adapter / battery (how long runtime?)
8. Existing parts?     any servos / boards / sensors already on hand?
```

---

## Step 1 — Match to Reference Platform

Use `open-source-robots.md` to find the closest match:

| If the user wants... | Start from |
|----------------------|-----------|
| Low-cost desktop arm | SO-ARM100 SO-101 |
| Research-quality arm | Koch v1.1 or ALOHA |
| Budget arm / student | Alexander Koch low-cost |
| Mobile manipulation | LeKiwi + SO-ARM100 |
| Quadruped hobby | Mini Pupper 2 |
| Quadruped research | Stanford Pupper |
| Full humanoid | Poppy Humanoid |
| ROS2 mobile base | Linorobot2 |

**Fetch live BOM:**
```
WebSearch: site:github.com/[repo] BOM filetype:csv
```

---

## Step 2 — Diff the Reference BOM Against User Needs

After fetching the reference BOM, identify deltas:

| Delta Type | Action |
|-----------|--------|
| Need more DOF | Add joints — pick matching actuator from same family |
| Need less DOF | Remove joints, simplify frame parts |
| Different actuator budget | Substitute servo, update driver compatibility |
| Need mobile base | Add LeKiwi or Linorobot2 base BOM |
| Need different sensor | Swap camera / IMU / depth sensor line item |
| Custom end effector | Design new 3D printed gripper, see CAD section |

---

## Step 3 — Fill the BOM Template

Use `bom-template.md` sections in order:

1. **Actuators** → most critical, drives everything else
2. **Frame** → list 3D printed parts with material/infill
3. **Electronics** → compute + motor controller + sensors
4. **Power** → run power budget worksheet first
5. **Fasteners** → M3 kit covers 90% of cases
6. **Cables** → match servo protocol (TTL / RS485 / PWM)

**Rule**: Never add a fastener size that doesn't already appear in the actuator's datasheet. Mixing M2/M3/M4 causes assembly pain.

---

## Step 4 — Design or Reference 3D Printed Parts

For each frame part in the BOM:

### A. Part exists in reference repo
- Link to the STL path in the repo
- Note if modification is needed (e.g. mounting hole spacing changed)
- Specify print settings (material, infill, supports)

### B. Part needs modification
- Describe the change in plain language
- Generate parametric OpenSCAD or CadQuery code for the modification
- Note: "Derived from [reference] Base_Link.stl, extended by 15mm"

### C. New part needed
- Use decision tree in `cad-mcp-options.md`
- For simple parts: generate inline OpenSCAD
- For complex parts: generate CadQuery Python script OR invoke FreeCAD MCP

**3D part checklist:**
- [ ] Material specified (PETG for structural minimum)
- [ ] Heat inserts called out for repeated-screw holes
- [ ] Clearance for cables/wiring channels
- [ ] Orientation for printing noted (avoid weak layer lines on load axis)
- [ ] Supports needed? (flag in BOM notes)

---

## Step 5 — Validate the BOM

### Power Budget Check
```
Peak current = (servo stall A × qty) + compute A + sensor A
Add 20% margin
PSU/battery must exceed this
```

### Protocol Consistency Check
All servos must use the same bus protocol OR the BOM must include a protocol bridge:
- TTL (Feetech STS, Dynamixel X-series low-cost) → SC09 or U2D2
- RS485 (Dynamixel X-series mid) → U2D2 or custom RS485 adapter
- PWM → standard servo controller / RC ESC

### Mechanical Checklist
- [ ] All joints have appropriate bearing or bushing if load > 2kg
- [ ] No PLA on parts near motors (heat creep from stall current)
- [ ] Cable routing paths exist in frame design
- [ ] All printed parts fit on user's print bed (check max XY)

---

## Step 6 — Output & Delivery

Deliver in this order:

1. **Summary header** (type, DOF, budget, reference platform)
2. **Markdown BOM table** (all categories)
3. **CSV block** (copy-paste ready)
4. **3D part list** with print specs and STL links or code
5. **Power budget** one-liner
6. **Next steps** (what to order first, what to print first)

### Next Steps Template
```
Order first (long lead):  [items from China with 2–4 week shipping]
Print while waiting:      [base frame, static brackets — no servo dependency]
Order locally:            [fastener kit, cable, USB hub]
Assemble order:           [frame → motors → electronics → cables → firmware]
```

---

## Common Robot Build Mistakes (Warn the User)

| Mistake | Consequence | Fix |
|---------|------------|-----|
| Buying generic "MG996R" servos | No feedback, no current sense, high failure rate | Use Feetech STS or Dynamixel |
| PLA structural parts near motors | Creep/warp in 30min of use | Switch to PETG or ASA |
| No heat inserts in printed parts | Screws strip out after 10 reassemblies | Press M3 inserts before assembly |
| Under-rated PSU | Voltage sag → servo errors → crashes | Always add 20% headroom |
| Not routing cables in frame design | Tangled wires jam joints | Design cable channels upfront |
| Buying all parts at once | Wrong spec found after testing first joint | Buy 1 servo first, validate, then bulk |
| No version on STL files | Can't track which print matched which BOM | Name files `PartName_v1.0.stl` |

---

## Quick Reference: Servo Protocol Cheat Sheet

| Protocol | Servos | Controller Needed | Speed |
|----------|--------|------------------|-------|
| PWM | Any hobby servo | Arduino PWM pin | Slow, no feedback |
| TTL Half-Duplex | Feetech STS, Dynamixel X-lite | SC09 / U2D2 | Fast, position+current |
| RS485 | Dynamixel X-series | U2D2 | Industrial-grade |
| CAN | ODrive, custom BLDC | CAN controller | High performance |
| I2C | Small servos (PCA9685) | PCA9685 breakout | Easy, slow |

---

## Useful Commands for BOM Research

```bash
# Search GitHub for robot BOM CSVs
gh search repos "robot BOM" --language "" --sort stars

# Download specific file from GitHub repo
curl -L "https://raw.githubusercontent.com/OWNER/REPO/main/PATH/file.csv"

# Convert BOM CSV to Markdown table (Python one-liner)
python3 -c "
import csv, sys
rows = list(csv.reader(open('bom.csv')))
print('| ' + ' | '.join(rows[0]) + ' |')
print('|' + '---|'*len(rows[0]))
for r in rows[1:]: print('| ' + ' | '.join(r) + ' |')
"
```
