# Robot BOM Designer Skill / 机器人 BOM 设计技能

> AI-powered Bill of Materials generation for robots — from concept sketch to structured parts list with 3D print guidance.
>
> 基于 AI 的机器人物料清单生成技能 —— 从概念草图推断内部结构，输出结构化 BOM 并指导 3D 打印设计。

---

## English

### What This Skill Does

This skill helps you design a **Robot Bill of Materials (BOM)** by:

1. **Sketch → Structure inference** — Upload or describe a concept sketch; the skill infers likely internal components (actuators, controllers, sensors, power systems, frame) using visual reasoning + knowledge of common robot architectures.
2. **BOM generation** — Produces a structured, editable BOM (CSV / Markdown table) with part names, quantities, specs, estimated cost, and sourcing suggestions (Alibaba, LCSC, Dynamixel, etc.).
3. **3D print guidance** — Identifies which parts are best 3D-printed vs. off-the-shelf, and suggests OpenSCAD / CadQuery / FreeCAD workflows for parametric design.
4. **Open-source reference lookup** — Cross-references well-known open-source robots (Poppy Humanoid, Berkeley Humanoid Lite, DexHand, BCN3D Moveo, etc.) to validate component choices.

### Trigger Phrases

- "Design a BOM for my robot"
- "Generate parts list from this sketch"
- "What components does this robot need?"
- "Infer internal structure from concept image"
- "Help me build a robot BOM"
- "Compare my BOM with open-source robots"

### CAD MCP Support

For 3D structure generation, the following MCP servers are recommended:

| MCP | Stars | Best For |
|-----|-------|----------|
| [FreeCAD-MCP](https://github.com/proximile/FreeCAD-MCP) | 617 ⭐ | Parametric solid modeling, parts library |
| [OpenSCAD MCP](https://github.com/jhacksman/openscad-mcp-server) | 135 ⭐ | Text-to-3D, STL export |
| [CadQuery](https://github.com/CadQuery/cadquery) | Python API | Headless server integration, no GUI needed |
| [KiCad MCP](https://github.com/antropos/kicad-mcp) | 405 ⭐ | PCB / electronics schematic |
| [Blender MCP](https://github.com/ahujasid/blender-mcp) | 17,800 ⭐ | Visualization, rendering |

### Open-Source Robot References

| Robot | Type | BOM Available | Link |
|-------|------|---------------|------|
| Berkeley Humanoid Lite | Full humanoid | ✅ | [arxiv](https://arxiv.org/html/2504.17249v1) |
| Poppy Humanoid | Full humanoid | ✅ | [GitHub](https://github.com/poppy-project/poppy-humanoid) |
| DexHand | Dexterous hand | ✅ | [GitHub](https://github.com/iotdesignshop/dexhand-mechanical-build) |
| BCN3D Moveo | 6-DOF arm | ✅ | [GitHub](https://github.com/BCN3D/BCN3D-Moveo) |
| awesome-open-source-robots | Curated list | ✅ | [GitHub](https://github.com/stephane-caron/awesome-open-source-robots) |

---

## 中文说明

### 技能功能

本技能帮助你完成**机器人物料清单（BOM）设计**，包括：

1. **草图 → 内部结构推断** — 上传或描述概念草图，技能基于视觉推理 + 常见机器人架构知识，推断可能的内部组件（执行器、控制器、传感器、电源系统、骨架）。
2. **BOM 生成** — 输出结构化、可编辑的 BOM 表（CSV / Markdown 表格），包含零件名称、数量、规格、估算成本及采购建议（阿里巴巴、立创商城、Dynamixel 等）。
3. **3D 打印指导** — 识别哪些零件适合 3D 打印 vs. 购买成品，并推荐 OpenSCAD / CadQuery / FreeCAD 参数化设计工作流。
4. **开源参考对比** — 交叉对比知名开源机器人（Poppy、Berkeley Humanoid Lite、DexHand、BCN3D Moveo 等）验证选型合理性。

### 触发场景

- "帮我设计机器人 BOM"
- "根据这张草图推断内部结构"
- "这个机器人需要哪些零件？"
- "从概念图生成物料清单"
- "对比开源机器人 BOM"
- "哪些结构件可以 3D 打印？"

### 草图推断工作流

```
概念草图（图片/描述）
        ↓
外形分析（关节数量、自由度、体型）
        ↓
子系统识别（驱动 / 感知 / 控制 / 电源 / 结构）
        ↓
参考开源 BOM 交叉验证
        ↓
输出分层 BOM（整机 → 子系统 → 单零件）
        ↓
3D 打印件标注 + CAD 工具推荐
```

---

## Installation / 安装

```bash
# Clone into your Claude skills directory
git clone https://github.com/MoonHeavenGate/robot-bom-designer.git \
  ~/.claude/plugins/robot-bom-designer
```

Or install via Claude Code plugin manager:
```
/plugin install MoonHeavenGate/robot-bom-designer
```

---

## License / 许可证

MIT License — free to use, modify, and redistribute.
