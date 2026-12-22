# Awesome Claude Skills 索引

## 来源与定位

- 本技能是索引，不是批量安装。来源仓库是 `ComposioHQ/awesome-claude-skills`，默认分支 `master`。
- 该仓库约有 885 个 `SKILL.md`，含约 30 个精选技能目录和 833 个以 Composio 自动化为主的条目，还有大量外链到第三方仓库的技能。
- README 声明 Apache License 2.0，但根目录没有 LICENSE 文件，单个技能的许可证可能不同，引用前逐个核对技能文件夹内的许可。

## 挑选流程

- 先按任务类型在原仓库定位候选技能，优先纯 Markdown、无脚本、无需账号的技能，例如内容研究、文件整理一类。
- 读取候选技能的 `SKILL.md` 全文和同目录文件，查脚本、联网、API Key、登录、cookies 和付费要求。
- 把通过审查的单个技能适配到 `~/workspace/custom-skills/<name>/`，保留来源与许可证说明，并把 Claude Code 专属路径和工具名改成 Muse 的做法。
- 含脚本的技能先审脚本再决定是否带入，不运行仓库的安装脚本，不自动执行 pip 或 npm 安装指令。

## Composio 相关条目

- `composio-skills/` 和 `connect/` 一类条目依赖 Composio API Key、MCP 网关和第三方应用的 OAuth 授权，仓库未说明服务额度与付费细节。
- 需要连接应用时优先用 Muse 已有连接器，用 `muse.connector_search` 查找。确需 Composio 时按自定义连接器流程单独评估，凭证走安全流程，不写进技能文件。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
