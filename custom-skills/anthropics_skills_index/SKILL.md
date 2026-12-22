# Anthropic Skills 索引

## 来源与定位

- 来源仓库 `anthropics/skills`，Anthropic 官方 Agent Skills 示例集，含 19 个技能目录。
- 18 个技能目录内有 Apache License 2.0 的 LICENSE.txt。`doc-coauthoring` 没有许可证文件，只借鉴流程思路自写，不复制原文。
- 仓库自述为演示和教育用途，内容含 Claude 专属表述和脚本，不能整仓原样安装。

## 技能清单

- 文档类：docx、pdf、pptx、xlsx。与 Muse 内置 documents 技能重叠，默认不装。
- 设计类：frontend-design、algorithmic-art、canvas-design、theme-factory。其中 frontend-design 已适配为独立技能。
- 工作类：internal-comms、doc-coauthoring、brand-guidelines。brand-guidelines 是 Anthropic 品牌规范，默认不装。
- 开发类：mcp-builder、skill-creator、webapp-testing、web-artifacts-builder、slack-gif-creator。含脚本，确有需求时先审脚本再适配，不自动执行 pip 或 npm 安装指令。
- 不装类：claude-api 需 Anthropic API Key 和付费，academy-guide 是 Claude 课程导流，discernment-nudge 是全局行为干预。

## 挑选流程

- 读取目标技能 `skills/<name>/SKILL.md` 全文和同目录文件，核对许可证、脚本、联网和凭证要求。
- 适配时改写触发描述，去掉 Claude 专属表述，保留 Apache 2.0 声明，装到 `~/workspace/custom-skills/<name>/`。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
