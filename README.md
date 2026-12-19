# learning-protocol

一套纯文本、跨智能体、可自适应的学习协作协议。目标是把“定范围 → 动手练 → 追问卡点 → 独立检验 → 极简存档”的教学纪律固化下来，不绑定具体平台，也不依赖某一种交互方式。

## 文件结构

- [CORE.md](./CORE.md)：核心教学规则（三条底线、自适应参数、五步流程、输出纪律）。
- [MODALITIES.md](./MODALITIES.md)：不同交互形态的适配规则（文字、语音、看屏、操控电脑界面）。
- [SKILL.md](./SKILL.md)：通用 Agent Skill 入口文件。
- [templates/study-card.md](./templates/study-card.md)：单个主题的个人学习卡模板，用于跨平台接力。
- [templates/user-profile.md](./templates/user-profile.md)：跨主题的个人长期学习画像模板，随真实会话渐进生成。
- `.gitignore`：默认忽略 `local-cards/`，避免把个人学习记录提交到协议仓库。

## 使用方式

1. **支持 Agent Skill 的工具（如 Antigravity、Claude Code、Cursor、Codex）**
   将本仓库克隆到对应工具的 `skills/learning-protocol` 目录。需要学习新内容时，直接说明目标即可触发。

2. **网页端文字 AI**
   复制 [CORE.md](./CORE.md) 的内容（或直接提供仓库中的 Raw 链接）作为开场指令。

3. **语音 / 看屏 / 操控电脑界面的智能体**
   同时提供 [CORE.md](./CORE.md) 和 [MODALITIES.md](./MODALITIES.md)。

4. **跨平台接力**
   为每个主题维护一张学习卡（复制自 [templates/study-card.md](./templates/study-card.md)），并在学习过程中渐进沉淀一份个人长期画像（参考 [templates/user-profile.md](./templates/user-profile.md)）。更换智能体或下次继续学习时，把 `CORE.md` 连同画像和当前学习卡一起发给新智能体即可无缝衔接。

## 迭代建议

先用这套协议完整学完 1–2 个真实主题，记录实际卡壳或不顺手的地方，再回头修改规则。避免在没有实际使用反馈前反复扩展框架。
