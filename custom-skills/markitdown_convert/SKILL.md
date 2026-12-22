# MarkItDown 文件转 Markdown

## 来源与安装状态

- 来源仓库 `microsoft/markitdown`，MIT License，Copyright (c) Microsoft Corporation。
- 已安装 markitdown 0.1.10，带 pdf、docx、pptx extras，位于隔离虚拟环境 `~/workspace/tools/markitdown-venv/`。
- 已验证 HTML 和 CSV 本地样本转换输出正确。未安装 markitdown-mcp，未启用插件和云功能。

## 使用方式

- 转换本地文件时运行 `~/workspace/tools/markitdown-venv/bin/markitdown <输入文件> -o <输出.md>`。
- 只处理本地可信文件。转换远程 URI 会联网抓取，默认不使用。
- 不启用 `--use-plugins`、`--use-cu`、`--use-docintel` 和 LLM 图片描述，这些需要 API Key 或 Azure 付费服务。
- 输出后抽查标题层级、表格和列表是否完整，复杂排版文件与原文件对照关键内容。

## 边界

- Excel、音频、YouTube 等格式不在当前 extras 内，需要时先确认再补装对应 extras。
- 与 Muse 内置 documents 技能重叠时，优先用内置技能做理解和编辑，MarkItDown 适合批量转纯 Markdown。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
