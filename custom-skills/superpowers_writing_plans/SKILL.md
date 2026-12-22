# 编写实施计划

## 来源

- 改编自 `obra/superpowers` 的 `skills/writing-plans/SKILL.md`，MIT License，Copyright (c) 2025 Jesse Vincent。
- 适配改动：去掉 worktree 和固定落盘路径假设，计划保存在用户任务对应的工作区位置。

## 写计划前

- 先确认规格覆盖的范围，多个独立子系统拆成各自的计划。
- 写明目标、约束、不做什么和整体验证方式。

## 任务拆分

- 每个任务写清要改的文件或产出、准确的接口或内容要求、验证命令或检查方法。
- 任务粒度以一次可独立完成和验证为准，避免把多个决定留给执行者猜。
- 标明任务之间的依赖顺序，可并行的任务分开写。

## 执行与收尾

- 按计划逐项执行，每项完成后立即验证并记录结果。
- 计划与现实冲突时先更新计划再继续，不悄悄偏离。
- 全部完成后用 `superpowers_verification` 技能做完成前验证。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
