# Miscreated Modding Skill

面向 AI 编码代理的 Miscreated（Steam App `299740`）Mod 制作技能。覆盖 1.0.1.2043 / 1.2.x 的
服务端 Lua/XML Mod、专用服加载、`.pak` 打包、Steam Workshop 上传和回滚。

> 社区资料，不是 Entrada Interactive 官方文档。原版脚本随更新变化，所有 API 都要按你机器上的当前版本复核。

## 安装

把整个目录复制到代理的 skills 目录，目录名用 `miscreated-modding`：

- Claude Code：`~/.claude/skills/miscreated-modding/`
- Codex / 通用 `.agents`：`~/.agents/skills/miscreated-modding/`
- DSH：`~/.dsh/skills/miscreated-modding/`

入口是 [SKILL.md](SKILL.md)。也可以让代理直接读本目录。

## 内容

- 从原版 `Scripts.pak` 查扩展点，不猜 API 的工作流
- 1.2.10 原版脚本里实际调用的 Mod 扩展目录
- `RegisterCallback`、加载顺序、`ent.item`、文件 I/O、定时器等注意点
- 聊天命令、刷怪、天气、物品 XML 的常见做法
- `.pak`、`mod.vdf`、SteamCMD、`hosting.cfg steam_ugc` 和专用服验证/回滚
- 官方资料边界、21 集官方视频课程、社区工具/资料索引

## 证据等级

- **已验证（原版包/源码）**：1.2.10 `Scripts.pak` 中能直接读到的加载点、函数调用与示例；见 `references/current-1.2.10-script-facts.md`。
- **已验证（实机测试）**：一次测试环境中拿到的加载/日志/行为结果；细节与范围写在对应参考内。
- **仅线索 / 待实测**：开发者 2020 反馈、二进制字符串候选、社区 2020 工具与旧指南；包括 `post-111-api-additions.md` 与 `binary-derived-api-candidates-1.2.10.md`。
- 本包没有在每台机器上复测；发布者未声明官方认可。

具体核对过程、已修问题和剩余边界见 [VERIFICATION.md](VERIFICATION.md)。

## 来源与许可

本包是对一份私有工作技能的人工脱敏版，并合并了公开的 MisModding 社区资料：

- [MisModding/MisModding-101](https://github.com/MisModding/MisModding-101)（CC-BY-SA-4.0）——入门流程、Lua/XML 旧示例、pak/上传步骤的摘要与链接。
- [MisModding/MisModWorkspace](https://github.com/MisModding/MisModWorkspace)（CC0-1.0）——VS Code 工作区参考。
- [hendrikp/MisScriptBinds](https://github.com/hendrikp/MisScriptBinds) 的 1.11 函数索引（`references/mis-scriptbinds.txt`，不是官方清单；BSD-2-Clause，许可原文在 `references/mis-scriptbinds.LICENSE.txt`）。
- 其它社区/官方来源与状态见 `references/official-sources.md`、`references/community-mismodding.md`。

除第三方内容外，本仓库原创内容采用 [MIT License](LICENSE)。第三方资料的权利归各作者；转载/改写时保留署名、来源链接与各自的许可要求。
其中 MisModding-101 为 CC-BY-SA-4.0，`references/community-mismodding.md` 的对应摘要遵循同一许可；
`references/mis-scriptbinds.txt` 遵循随附的 BSD-2-Clause（`references/mis-scriptbinds.LICENSE.txt`）。
完整归属见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
