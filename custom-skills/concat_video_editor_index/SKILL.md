# Concat 视频剪辑索引

## 来源与定位

- 来源仓库 `jub0t/Concat`，主许可证 AGPL-3.0-or-later，闭源商用且年收入达到 10 万美元时需商业许可证。
- 它是跨平台桌面和移动视频编辑器，不是 Muse 技能。功能含自动字幕、语音隔离、TTS 与声音克隆、背景移除、多轨剪辑和 4K 导出。
- 本机未安装。原因是 Rust 加 Slint 的重型 GUI 应用，构建需 FFmpeg 开发库和 C++ 工具链，Muse 的无头环境用不上 GUI。

## 使用路线

- 用户想用时，引导其在自己的电脑从官方渠道 concatapp.com 或 GitHub Releases 下载安装。Windows 构建未代码签名，SmartScreen 可能警告。
- 应用本地运行，无账号、无订阅、无水印。联网仅在用户主动检查更新或下载 AI 模型时发生。
- 用户装好后可用其内置 MCP server 以 `concat --mcp` 接入 agent，默认只允许写 home 目录，远程模式需 token。接入前按自定义连接器流程单独评估。
- 声音克隆只用于已取得授权的声音。

## 日常替代

- 简单转码、裁剪、拼接、抽帧优先用本机已有的 ffmpeg。
- 生成视频用 Muse 原生视频能力，提示词参考 `muse_video_prompts` 技能。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
