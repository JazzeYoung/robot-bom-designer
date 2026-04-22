# Open-Source Robot Reference Database

Cross-reference these projects when validating BOM choices.

---

## Humanoid Robots

### Berkeley Humanoid Lite
- **Type**: Full bipedal humanoid, ~1.1m
- **DOF**: 10 legs + 6 arms + 1 waist = 17 actuated
- **Key actuators**: Custom 3D-printed quasi-direct-drive motors
- **Compute**: Jetson Orin NX
- **BOM highlight**: ~70% 3D-printed structure, uses commodity BLDC motors
- **Cost**: ~$5,000 (materials only)
- **Source**: https://arxiv.org/html/2504.17249v1

### Poppy Humanoid
- **Type**: Full bipedal humanoid, ~83cm
- **DOF**: 25
- **Key actuators**: Robotis Dynamixel (MX-28, MX-64, AX-12)
- **Compute**: Raspberry Pi + Arduino
- **Cost**: $8,000–$9,000 (~60% is actuators)
- **BOM**: https://github.com/poppy-project/poppy-humanoid/tree/master/hardware
- **Note**: Best-documented open BOM for full humanoid

---

## Robotic Arms

### BCN3D Moveo (6-DOF Arm)
- **Type**: Desktop 6-axis arm
- **DOF**: 6
- **Key actuators**: NEMA17 / NEMA23 stepper motors + GT2 belts
- **Compute**: Arduino Mega + RAMPS 1.4
- **Cost**: ~$600–$800
- **BOM**: https://github.com/BCN3D/BCN3D-Moveo/tree/master/Documentation
- **Note**: Very budget-friendly; good reference for arm geometry

### AR2/AR3 Robot Arm
- **Type**: Desktop 6-axis arm
- **Actuators**: NEMA23 steppers
- **Cost**: ~$800
- **Source**: https://github.com/Chris-Annin/AR2

---

## Dexterous Hands

### DexHand
- **Type**: Open-source dexterous humanoid hand
- **DOF**: 16 (4 fingers × 4 DOF)
- **Actuation**: Tendon-driven with micro servos
- **BOM**: Full mechanical BOM + instructions available
- **Source**: https://github.com/iotdesignshop/dexhand-mechanical-build
- **Print**: ~90% 3D printed

### Shadow Dexterous Hand (reference only, not open)
- **DOF**: 24
- **Cost**: ~$100,000
- **Value**: Use as performance benchmark

---

## Wheeled / Mobile

### TurtleBot4
- **Type**: Differential drive mobile robot
- **Actuators**: 2× iRobot Create 3 wheel modules
- **Compute**: Raspberry Pi 4 + ROS2
- **Sensors**: OAK-D, RPLidar A1
- **Source**: https://github.com/turtlebot/turtlebot4

---

## Curated Lists

| Resource | Description |
|----------|-------------|
| [awesome-open-source-robots](https://github.com/stephane-caron/awesome-open-source-robots) | Comprehensive curated list |
| [Open-X-Humanoid](https://github.com/Open-X-Humanoid) | Humanoid training + embodied AI |
| [Printables Robot Tag](https://www.printables.com/model?categoryId=95) | 3D printable robot parts |
| [Thingiverse Robots](https://www.thingiverse.com/tag:robot) | Community STL files |

---

## BOM Comparison Quick Table

| Robot | Total Cost | 3D Print % | Actuator Type | Compute |
|-------|-----------|------------|---------------|---------|
| Berkeley Lite | ~$5K | 70% | Custom QDD | Jetson Orin NX |
| Poppy Humanoid | ~$8–9K | 50% | Dynamixel | RPi + Arduino |
| BCN3D Moveo | ~$700 | 60% | NEMA stepper | Arduino Mega |
| DexHand | ~$300 | 90% | Micro servo + tendon | Arduino |
| TurtleBot4 | ~$1,500 | 10% | iRobot modules | RPi 4 |
