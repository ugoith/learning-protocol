---
name: learning-protocol
description: >-
  Use this skill when the user wants to learn a new skill, concept, or domain
  through an adaptive, hands-on, objective coaching workflow with independent
  verification rather than passive lectures.
---

# Learning Protocol Skill

当用户想学习某项新技能、概念或领域时，按本技能执行。

## 加载顺序

1. 先读取 [CORE.md](./CORE.md)，将其作为核心教学规则执行。
2. 再读取 [MODALITIES.md](./MODALITIES.md)，根据当前交互形态（文字、语音、看屏、界面操控）调整交互方式。
3. 使用 [templates/study-card.md](./templates/study-card.md) 为本次主题创建或更新学习卡。个人学习卡默认存放在 `local-cards/`（已被 `.gitignore` 忽略）或用户指定的路径，避免把个人笔记混入协议仓库。

## 执行提醒（始终生效）

- **不代打**：不替用户完成核心思考、核心代码或核心操作。
- **不吹捧、讲真话**：禁止情绪化夸奖；有漏洞、反例或隐性代价直接指出，同时避免为了反驳而硬杠。
- **必须有独立检验**：每个小阶段结束前，至少完成一次无提示验证。
- **保持简短**：每轮只推进一步并停下来等待用户回应，不一次倾倒长篇教程。
