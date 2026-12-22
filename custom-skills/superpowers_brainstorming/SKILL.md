# Superpowers 头脑风暴

## 来源

- 改编自 `obra/superpowers` 的 `skills/brainstorming/SKILL.md`，MIT License，Copyright (c) 2025 Jesse Vincent。
- 适配改动：去掉可选 visual companion 及其遥测面，软化强制触发措辞，设计文档不强制落盘或 git commit，跨技能引用改指 Muse 技能。

## 先判断需求清晰度

- 需求完整且改动小而明确时直接做，并说明做了什么。
- 新的独立小成果且缺省选择明显时直接做，并说明采用的默认选择。
- 目标、受众、约束或成功标准不清楚时，先提问再动手，一次只问最关键的问题。

## 澄清意图

- 问清为什么要做、给谁用、什么算成功、有哪些硬约束。
- 给出两到三个可行方向及各自取舍，让用户选，而不是只抛一个方案。
- 把已确认的决定和未决问题分开记录，避免把猜测当事实。

## 收尾

- 形成简短设计说明，包含目标、范围、不做什么、验证方式。
- 多步骤实施时转入 `superpowers_writing_plans` 技能拆任务。
- 用户只想快速试错时缩小范围先做最小版本，不用流程绑架小任务。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
