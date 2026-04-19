# Open-Source Robot Reference BOMs

Use these projects as primary references. Always fetch the latest BOM from the GitHub repo before citing specs — versions change frequently.

---

## Robot Arms

### SO-ARM100 / SO-101 (Standard Open Arm)
- **Repo**: https://github.com/TheRobotStudio/SO-ARM100
- **Type**: 5-DOF desktop robot arm (leader + follower pair)
- **Key actuator**: Feetech STS3215 servo (19 kg·cm, TTL serial)
- **Frame**: Fully 3D printable (PLA/PETG), STLs in repo under `/STL/SO101/`
- **BOM location**: `BOM/` folder, CSV format
- **Approx cost**: ~$110 USD per arm (AliExpress sourcing)
- **LeRobot integration**: Yes — official HuggingFace support
- **Why reference**: Most complete open BOM + STL + assembly guide combo as of 2025-2026

### Koch v1.1
- **Repo**: https://github.com/jess-moss/koch-v1-1
- **Type**: 6-DOF desktop arm (teleoperation)
- **Key actuator**: Dynamixel XL330-M288 / XL430
- **Frame**: 3D printed + Dynamixel brackets
- **Cost**: ~$300–500 depending on servo grade
- **Why reference**: Dynamixel ecosystem, widely used in research labs

### Low Cost Robot Arm (Alexander Koch)
- **Repo**: https://github.com/alexander-koch/low_cost_robot
- **Type**: 6-DOF ultra-low-cost arm
- **Key actuator**: SG90 / MG996R servo
- **Cost**: ~$30 USD
- **Why reference**: Minimal BOM for proof-of-concept or student projects

### ALOHA / Mobile ALOHA
- **Repo**: https://github.com/tonyzhaozh/aloha
- **Type**: Bimanual teleoperation (2x 6-DOF)
- **Key actuator**: Dynamixel XM430, XM540
- **Cost**: ~$20,000 full setup
- **Why reference**: Research-grade; good for understanding pro-level BOM structure

---

## Mobile Bases

### LeKiwi (HuggingFace / TheRobotStudio)
- **Repo**: https://github.com/huggingface/lerobot (hardware section)
- **Type**: Omnidirectional mobile base (3-wheel holonomic)
- **Frame**: 3D printable
- **Why reference**: Pairs with SO-ARM100 for mobile manipulation

### Linorobot2
- **Repo**: https://github.com/linorobot/linorobot2
- **Type**: Differential drive / mecanum ROS2 mobile robot
- **Electronics**: Teensy 4.1 + L298N or ODrive
- **Why reference**: Modular BOM, multiple drive config options

---

## Quadrupeds

### Unitree Go1 / B1 / Go2
- **Repo**: https://github.com/unitreerobotics
- **Type**: Commercial quadruped (closed hardware, open SDK)
- **Why reference**: Teardown community data for motor specs, power budget patterns
- **Note**: Not open-source hardware, but teardown videos reveal actuator specs useful for custom designs

### Mini Pupper 2
- **Repo**: https://github.com/mangdangroboticsclub/MiniPupper2
- **Type**: Open-source quadruped (Stanford Pupper derivative)
- **Key actuator**: Waveshare STS3215 or custom PCB servo
- **Cost**: ~$500–800 kit
- **BOM**: In repo README and wiki
- **Why reference**: Full open BOM for 12-DOF quadruped at hobby scale

### Stanford Pupper
- **Repo**: https://github.com/stanfordroboticsclub/StanfordQuadruped
- **Key actuator**: Hobby servo (5010 brushless + ODrive variant exists)
- **Why reference**: Academic open-source pedigree, well-documented

---

## Humanoid / Biped

### HopeJR
- **Supported in**: HuggingFace LeRobot hardware list
- **Type**: Partial humanoid upper body
- **Why reference**: Emerging open platform for torso + arm integration

### Poppy Humanoid
- **Repo**: https://github.com/poppy-project/poppy-humanoid
- **Type**: Full 25-DOF humanoid (3D printed)
- **Key actuator**: Dynamixel MX series
- **Cost**: ~$8,000–10,000 full build
- **Why reference**: Most complete open-source humanoid BOM available

---

## Gripper / End Effectors

### Actuated Gripper (Feetech-based)
- Common in SO-ARM100 ecosystem
- Single STS3215 servo, 3D printed jaw
- Force sensing via current feedback

### Robotiq 2F-85 (commercial reference)
- Industry standard, useful for BOM benchmarking
- ~$4,500 — shows what premium precision costs

---

## How to Fetch a Live BOM

```bash
# Example: get SO-101 BOM CSV from GitHub
curl -L "https://raw.githubusercontent.com/TheRobotStudio/SO-ARM100/main/BOM/BOM_SO101.csv"
```

Or use WebSearch:
```
site:github.com/TheRobotStudio/SO-ARM100 BOM
```

---

## Supplier Quick Reference

| Supplier | Region | Best For |
|----------|--------|----------|
| AliExpress | Global | Cheap servos, hardware, cables |
| Waveshare | CN/Global | Feetech servos, dev boards |
| RobotShop | NA/EU | Dynamixel, quick shipping |
| Mouser / DigiKey | NA/EU | Electronics, connectors |
| LCSC | CN/Global | PCB components, cheap shipping |
| Printables / Thingiverse | - | Community STL files |
| Thangs | - | Engineering-focused STL search |
