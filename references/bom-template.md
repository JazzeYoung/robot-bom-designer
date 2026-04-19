# Robot BOM Template

Copy this template and fill in the sections for each robot build. The CSV block at the bottom is machine-readable for import into Google Sheets / Excel / Notion.

---

## Header Block

```
Project:      [Robot Name / Codename]
Version:      BOM_v1.0
Date:         YYYY-MM-DD
Author:       [Your Name]
Reference:    [Open-source platform referenced, e.g. SO-ARM100 SO-101]
Total Est.$:  $XXX (AliExpress) / $XXX (domestic)
```

---

## Section 1 — Actuators

| Part Name | Spec | Qty | Low $ | Mid $ | Supplier | Part# | Notes |
|-----------|------|-----|-------|-------|----------|-------|-------|
| Servo / Motor | torque, protocol, voltage | N | $ | $ | - | - | - |

**Common choices by budget:**

| Budget | Actuator | Qty (5-DOF arm) | Unit $ |
|--------|----------|----------------|--------|
| Hobby | Feetech STS3215 | 6 | $11–14 |
| Mid | Dynamixel XL330-M288 | 6 | $25–35 |
| Pro | Dynamixel XM430-W350 | 6 | $200–250 |
| Research | Quasi-direct drive (T-Motor, etc.) | varies | $300+ |

---

## Section 2 — Frame / Structure

| Part Name | Material | Qty | Print Time | Filament (g) | Print $ | Notes |
|-----------|----------|-----|-----------|--------------|---------|-------|
| Base Link | PETG, 40% infill | 1 | 3h | 85g | $0.85 | M3 heat inserts ×4 |
| Upper Arm | PETG, 40% infill | 1 | 2h | 60g | $0.60 | - |
| Wrist Link | PLA+, 30% infill | 1 | 1h | 30g | $0.30 | - |

**Filament cost estimate**: ~$20/kg for PLA/PETG → $0.02/g

---

## Section 3 — Electronics

| Part Name | Spec | Qty | Low $ | Mid $ | Supplier | Part# | Notes |
|-----------|------|-----|-------|-------|----------|-------|-------|
| Microcontroller | e.g. Raspberry Pi 5, 4GB | 1 | $60 | $80 | rpi.com | - | Main compute |
| Motor Driver | e.g. SC09 USB-TTL | 1 | $8 | $12 | Waveshare | - | For Feetech servos |
| Camera | e.g. CSI 12MP | 1 | $15 | $25 | - | - | Optional for vision |
| IMU | MPU-6050 or BNO085 | 1 | $3 | $8 | LCSC | - | Optional |

---

## Section 4 — Power

| Part Name | Spec | Qty | Low $ | Mid $ | Supplier | Notes |
|-----------|------|-----|-------|-------|----------|-------|
| Power Supply | 12V 5A, desktop | 1 | $12 | $20 | AliExpress | Wall-powered |
| Battery | 3S LiPo 2200mAh | 1 | $18 | $30 | Hobbyking | Mobile only |
| BMS | 3S 20A | 1 | $5 | $10 | LCSC | Battery protect |
| DC-DC | 12V→5V 3A | 1 | $3 | $6 | AliExpress | Pi power |
| XT60 connector | Male+Female pair | 2 | $0.50 | $1 | AliExpress | - |

---

## Section 5 — Fasteners

| Part Name | Spec | Qty | Notes |
|-----------|------|-----|-------|
| M3×8 SHCS | Stainless | 40 | General assembly |
| M3×12 SHCS | Stainless | 20 | Deeper joints |
| M3×16 SHCS | Stainless | 10 | Through-bolts |
| M3 hex nut | Stainless | 30 | Captive nuts |
| M3 heat insert | 4mm OD, 4mm L | 20 | Press into PETG |
| M3 washer | Stainless | 20 | Load distribution |
| 3×15mm dowel pin | Steel | 8 | Alignment |

**Supplier**: AliExpress socket head screw kits (~$8 for 500pc assortment)

---

## Section 6 — Cables & Connectors

| Part Name | Spec | Qty | $ | Notes |
|-----------|------|-----|---|-------|
| JST-PH 2.0 | 3-pin, 200mm | 10 | $3 | Servo daisy-chain |
| USB-C cable | 1m, 3A | 2 | $4 | Power + data |
| Ethernet patch | Cat6 0.5m | 1 | $3 | Pi to switch |
| Heat shrink kit | 3mm/5mm/8mm | 1 | $3 | Cable management |
| Velcro strip | 20mm wide, 0.5m | 1 | $2 | Cable routing |

---

## Complete CSV Template

```csv
Category,Part,Spec,Qty,Low_USD,Mid_USD,Supplier,PartNo,3D_Print,Safety_Critical,Notes
Actuator,Feetech STS3215,"12V TTL 19kg·cm",6,11,14,Waveshare,STS3215,No,No,SO-101 standard servo
Frame,Base Link,"PETG 40% infill",1,0.85,0.85,Self-print,,Yes,Yes,Load-bearing — use PETG min
Frame,Upper Arm,"PETG 40% infill",1,0.60,0.60,Self-print,,Yes,No,
Frame,Wrist Link,"PLA+ 30% infill",1,0.30,0.30,Self-print,,Yes,No,
Electronics,Raspberry Pi 5,"4GB RAM",1,60,80,rpi.com,SC0912,No,No,Main compute
Electronics,SC09 USB-TTL,USB to servo bus,1,8,12,Waveshare,SC09,No,No,Feetech servo controller
Power,12V 5A PSU,"Desktop switching PSU",1,12,20,AliExpress,,No,Yes,Check polarity before connecting
Fastener,M3x8 SHCS,Stainless steel,40,0.05,0.10,AliExpress,,No,No,General assembly
Fastener,M3 Heat Insert,"OD4mm L4mm",20,0.10,0.20,AliExpress,,No,No,Press into PETG at 200°C
Cable,JST-PH 3pin 200mm,2.0mm pitch,10,0.30,0.50,AliExpress,,No,No,Servo daisy-chain wiring
```

---

## Power Budget Worksheet

Fill this in before finalizing the battery/PSU selection:

```
Servo stall current:     [X] A × [N] servos = [Y] A peak
Pi + compute:            ~3–5 A at 5V → ~1.5–2.5 A at 12V
Sensors/misc:            ~0.5 A
──────────────────────────────────────────────────
Total peak:              [Z] A at 12V
Add 20% margin:          [Z × 1.2] A

PSU rating must be ≥ [Z × 1.2] A
Battery capacity for 1h: [Z × 1.2] Ah → pick next size up
```

---

## BOM Version History

| Version | Date | Changes |
|---------|------|---------|
| v1.0 | YYYY-MM-DD | Initial draft |
| v1.1 | YYYY-MM-DD | Updated servo spec, added power budget |
