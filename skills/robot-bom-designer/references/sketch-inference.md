# Sketch-to-Structure Inference Guide

## How to Analyze a Robot Concept Sketch

When given an image or rough sketch of a robot, follow this visual reasoning pipeline before generating a BOM.

---

## Phase 1: Gestalt Classification

First classify the robot archetype — this sets prior assumptions for all subsystems:

| Archetype | DOF Range | Typical Actuators | Reference |
|-----------|-----------|-------------------|-----------|
| Humanoid (full) | 20–40 | Dynamixel MX / AK series | Poppy, Berkeley Lite |
| Humanoid (upper) | 10–16 | Dynamixel XL/MX | common lab bots |
| 6-DOF arm | 6–7 | Stepper (NEMA17/23) or servo | BCN3D Moveo, AR2/AR3 |
| Dexterous hand | 10–24 | Micro servo or tendon | DexHand, Shadow Hand |
| Wheeled mobile | 2–4 drive | DC motor + encoder | TurtleBot, Limo |
| Quadruped | 12 | Quasi-direct-drive | Mini Cheetah clones |

---

## Phase 2: Joint Counting Heuristic

Count visible articulation points (circles, hinges, gaps in limb segments):

```
Visible joints (N) → actuator count ≈ N (1:1 for serial chain)
Add 20% for hidden joints (internal rotation, passive DoF)
```

**Torque class by position** (humanoid reference):
```
Finger DIP/PIP   →  0.1–0.5 Nm   → micro servo / tendon
Finger MCP       →  0.3–1.0 Nm   → XL-320 / XL430
Wrist            →  1–3 Nm       → XL430 / MX-28
Elbow            →  3–8 Nm       → MX-64
Shoulder (pitch) →  8–20 Nm      → MX-106 / AK60-6
Shoulder (roll)  →  5–12 Nm      → MX-64 / AK60-6
Waist            →  15–40 Nm     → AK80-9
Hip (3 DoF)      →  20–60 Nm     → AK80-9 / custom
Knee             →  40–100 Nm    → AK80-9 + harmonic gear
Ankle            →  10–30 Nm     → AK80-9 or SEA
```

---

## Phase 3: Sensor Location Inference

| Sketch Feature | Most Likely Sensor |
|----------------|--------------------|
| Two forward-facing circles at eye level | Stereo RGB camera (RealSense / ZED) |
| Single circle | Monocular camera or TOF |
| Dome on top of head | 360° LiDAR (RPLidar A1/A2) |
| Flat panel (face) | OLED/LCD display |
| Circles on palm | Force/tactile sensor array |
| Circles on foot sole | Force sensing resistors (FSR) |
| Box on back | Battery pack |
| Narrow box on chest | SBC/compute board |

---

## Phase 4: Structural Material Inference

Based on visible proportions and feature complexity:

| Feature | Recommendation |
|---------|----------------|
| Complex curved surfaces | 3D printed (FDM/SLA) |
| Thin tubes / long links | Carbon fiber tube or aluminum extrusion |
| Flat mounting plates | Laser-cut acrylic or aluminum sheet |
| High-stress joints | Metal insert + 3D printed housing |
| Gripper pads | TPU 95A |
| Standard box enclosures | Off-the-shelf Hammond/Serpac |

---

## Phase 5: Confidence Tagging

When outputting inferred components, tag each with confidence:
- ✅ **High** — directly visible in sketch
- 🔶 **Medium** — inferred from visible adjacent features  
- ❓ **Low** — assumed from archetype defaults; ask user to confirm

---

## Prompting Claude with a Sketch

When a user uploads an image, use this internal reasoning prompt pattern:

```
1. What is the overall robot form factor?
2. How many joints/limbs are visible or implied?
3. What sensors can I identify from external features?
4. What compute & power would this likely require?
5. Which parts would realistically be 3D printed?
6. Does this resemble any known open-source robot?
→ Generate BOM with confidence tags.
```
