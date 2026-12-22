# Scrapling 抓取索引与护栏

## 来源与定位

- 来源仓库 `D4Vinci/Scrapling`，BSD 3-Clause License，Python 网页抓取框架，附 CLI 和 MCP 入口，仓库另有官方 agent 技能打包。
- 本机未安装。核心定位包含 undetectable 和 stealth 反检测，fetchers 等 extras 依赖 Playwright、Patchright、浏览器指纹和 TLS 特征伪装等重型组件。
- 核查时 GitHub 接口限流，其 agent 技能包内部文件未读完，未核查前不解压安装。

## 合规护栏

- 日常网页读取优先用 Muse 自带浏览器、搜索和连接器。
- 只抓取用户自有或已获授权的站点与公开数据，遵守目标站服务条款、robots 规则和合理限速。
- 不用它绕过验证码、登录墙、付费墙或反爬检测，不抓取需要他人登录态的内容。
- 用户明确需要且用途合规时，先单独审查版本、依赖和目标站点规则，再决定是否在隔离环境安装核心部分。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
