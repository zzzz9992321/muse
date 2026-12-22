# Muse 视频提示词

## 来源

- 范式与分类法提炼自 `apimodels/muse-video-prompts`，作者材料为 CC BY 4.0，须署名 apimodels.app 并链接原仓库。
- 仓库收录的每条提示词属于其原作者，本技能不批量复制原文。引用具体范例时保留作者与原帖链接。
- 不使用仓库附带的第三方付费 API 脚本，不索取其 API Key。视频生成走 Muse 原生能力。

## 先选分类

- 13 类包括多镜头参考、男友 POV、自拍 vlog、舞蹈、时尚人像、转场、古装历史、奇幻动画、纪录片风景、ASMR、电影叙事、长视频和一句话指令。
- 先确认时长、画幅、是否需要参考图、是否有台词和音频要求，再套模板。

## 模板骨架

- 参考图三视图式：人物、道具、场景、光线、机位、分镜、风格、音频、参数、负面提示词，卡点精确到 0.3 秒级。
- POV 分段式：9:16、10 秒，按 0 到 2、2 到 5、5 到 8、8 到 10 秒分段，每段一个动作，加一句台词。
- 锁定式：先写 Format lock 和 Master 角色锁定，再逐 Clip 描述，最后写 Avoid 列表保持系列连续性。
- 真实感式：手抖、呼吸感、720p 质感，明确禁止 HDR 精修感。
- 一句话式：适合简单场景，用聊天式指令说清主体、动作、场景和氛围。

## 填写清单

- 主体外貌与服装锚点在每个镜头保持一致。
- 每段只写一个主要动作，写清镜头运动和结束状态。
- 负面提示词覆盖多手指、换脸、背景跳变、文字乱码等常见问题。
- 长视频分段生成时用上一段尾帧作下一段首帧参考，逐段验收再拼接。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
