# 完成前验证

## 来源

- 改编自 `obra/superpowers` 的 `skills/verification-before-completion/SKILL.md`，MIT License，Copyright (c) 2025 Jesse Vincent。
- 核心原则：先有证据，再下结论。

## 验证门

- 先明确什么命令或检查能证明这个结论。
- 完整运行该验证，读全输出并看退出码和失败计数。
- 输出与结论一致时才下结论，并附上证据要点。
- 输出不支持结论时如实报告实际状态，不用应该、大概、看起来代替证据。

## 常见对照

- 声称测试通过，需要测试命令输出且零失败，不能用之前的运行结果。
- 声称 bug 已修复，需要复现原始症状的检查通过，不能只看代码改了。
- 声称构建成功，需要构建命令退出码为零。
- 声称需求完成，需要逐条对照需求清单，不能只看测试通过。
- 子代理报告成功后，独立核查其产物或差异，不直接转述。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
