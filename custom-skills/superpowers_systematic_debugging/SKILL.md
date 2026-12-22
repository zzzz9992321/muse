# 系统化排障

## 来源

- 改编自 `obra/superpowers` 的 `skills/systematic-debugging/SKILL.md`，MIT License，Copyright (c) 2025 Jesse Vincent。
- 核心原则：没有根因调查，就不提修复方案。症状修复等于失败。

## 第一阶段，根因调查

- 稳定复现问题，记录准确的报错、输入和环境。
- 查最近改动、配置差异和相关日志，定位问题首次出现的位置。
- 在组件边界加观测，确认数据在哪一层开始不对。

## 第二阶段，模式分析

- 找同类正常工作的例子，与出问题的情况逐项对比。
- 列出差异，区分相关性和因果性。

## 第三阶段，假设验证

- 提出单一明确假设，用最小改动验证，一次只改一个变量。
- 假设被推翻时回到第一阶段补充证据，不叠加猜测性修复。

## 第四阶段，修复与验证

- 先写能复现问题的检查，再实施针对根因的修复。
- 运行复现检查和相关回归检查，确认无新失败。
- 多次修复仍失败时停下来重新审视架构假设，并向用户报告证据和选项。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
