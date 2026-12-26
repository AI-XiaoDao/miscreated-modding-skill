# Miscreated 官方资料边界与资料源（2026-12-23 复核）

结论：**官方没有成体系的 Mod 开发手册/skill 书。** 官方一手资料 = 游戏内 `Scripts.pak` 示例 + Steam/官网 dev-blog 的 Modding 更新条目 + 官网最新补丁说明 + 官方 Discord 置顶帖（内容未取到）。

## 官方原话（已核对原文）

- 2019-01-14 [Modding Support Community Message](https://miscreatedgame.com/dev-blog/modding-support-community-message)：对 modder 的支持 **"VERY limited"**；法律上不能向玩家提供 CryEngine Editor，部分 Mod 难或不可能做。
- 2019-03-01 [Update 1.0.2](https://miscreatedgame.com/dev-blog/update-102)：首版 Modding，仅 self-hosted；`hosting.cfg` 写 `steam_ugc=id1,id2`；自动从 Workshop 装；扩展 spawner/weather Lua；首版不支持整张地图/合集/依赖 Mod。
- 2019-03-28 [Update 1.0.3](https://miscreatedgame.com/dev-blog/update-103)：支持用 Mod 新增关卡；`*.cdf, *.mtl, *.chrparams, *.animevents` 不再被编码，便于 read/modify。
- 2019-06-13 [Update 1.2.0](https://miscreatedgame.com/dev-blog/update-120)：官方让看 `Scripts/GameRules/ChatCommands/examples.lua`（在 Scripts.pak 内）；Lua binds 覆盖 base building / faction / player stats。
- 2020-04-24 [Update 1.10.0](https://miscreatedgame.com/dev-blog/update-1100)：Lua 可列 inventory/storage；custom UI；Lua 自定义值持久化（self-hosted）。
- 2020-06-23 [Update 1.11.0](https://miscreatedgame.com/dev-blog/update-1110) 的 Modding 小节原文：
  - **"Modding (For details view the sticky discord documents and modding communities)"**
  - **"Updated complete scriptbind listing in github"** — 整篇公告**没有链接**。
- 2026-07-21 [官网当前补丁页 Update 1.2.9](https://miscreatedgame.com/patchnotes/)：
  - "Player-installed mods remain exempt, since mod paks are not signed."（mod pak 不受签名检查影响；别延伸成改原版 pak 合法）
  - **UI Modding (Planned)**：长期目标才是让玩家用 HTML/CSS/JS 做 UI Mod，细节尚未发布。
  - 提到 `GetActiveHoliday()` Lua scriptbind，说明 API 还在增加。

## 官方 scriptbind GitHub 列表的疑点

- 官方公告只有一句话没有 URL。Entrada 的公开 GitHub 账号 `entradainteractive` 共 9 个仓库（8 fork + `miscreated-localization`），**没有 scriptbind/文档仓库**。
- 最贴合 1.11.0 说法的是社区 [hendrikp/MisScriptBinds](https://github.com/hendrikp/MisScriptBinds)：按 **1.11 Update 2020-06-06 导出**，只有函数名和参数，无 help/返回值/示例；仓库主人不是 Entrada 官方账号。
- 结论：**不能确认官方那句话指哪个仓库；不要把 MisScriptBinds 叫“官方文档”**。
- 官方 Discord `discord.gg/miscreated` 经公开 invite 元数据核验：guild "Miscreated"（id `178509171577192450`，vanity `miscreated`，VERIFIED），invite 落到 `announcements` 频道；2026-12-23 约 7357 成员。sticky docs 的**内容仍无法匿名读取/未核**（widget 关闭，preview 要授权）。
- [Miscreated CVAR Help](https://servers.miscreatedgame.com/help) 是官方服务器 CVAR 页，全文无 `modding`/`steam_ugc`，不是 Mod 文档。
- 官方 [miscreated-localization](https://github.com/entradainteractive/miscreated-localization) 是本地化仓库，做语言包用。
- 官方 YouTube 的 **Miscreated Modding 播放列表共 21 集**（2019-03-01..2019-04-08，频道 Entrada Interactive）：
  <https://www.youtube.com/playlist?list=PLMCbP34P4_GO8fLHePTyWkcuODH4eglEC>。
  已批量取到所有集的元数据+英文字幕。总表见 [official-video-curriculum.md](official-video-curriculum.md)；
  其中 “First Mod - Lunchbox”（2019-03-04，讲者 Terry Evans，oEmbed author=Entrada Interactive）单独蒸馏成
  [official-first-mod-lunchbox.md](official-first-mod-lunchbox.md)，官方附件 `https://miscreatedgame.com/shots/files/lunchbox.zip` 8.5MB 可下。
  **这是目前最接近官方技能书的东西**，但仍是 2019 年做法（整文件覆盖 spawner 已过时）。说明自带勘误：spawner 用 `{ class = "LSLunchbox", ... }` 不是 `category`。
  其它关键集：Using A Mod On A Dedicated Server（hosting.cfg `steam_ugc`）、Editor Download and Installation（CryEngine SDK 3.8.6 build 49）、Using a New Map (As a Mod)（`GameSDK/Levels/...`、+map）。
  视频里引用的官方下载 `MiscreatedEditorFiles.zip` 244.5MB、`DesertBlankLevels.zip` 182.0MB 当前 HEAD 200（未下载大包）。

## 社区资料（实际拿来当技能书的，均非官方）

| 资料 | 状态 / 用途 |
|---|---|
| [MisModding/MisModding-101](https://github.com/MisModding/MisModding-101) | 12,874 B，最后提交 2022-02-01，CC-BY-SA-4.0。新手主指南：setup、VSM/AWM/ISM re-scripting、XML、pak/上传。.pak 内路径必须从 `GameSDK/` 开始。 |
| [MisModding/MisServer-101](https://github.com/MisModding/MisServer-101) | 最后 push 2023-01-07，服务器配置、`hosting.cfg`、`steam_ugc`、RCON。 |
| 社区 Discord `discord.gg/ttdzgzp` | 指南自称 **UnOfficial MisModding Discord**，不是官方 Discord。 |
| [GitLab MiscreatedLuaDocs](https://gitlab.com/mismodding/miscreatedluadocs) | 最后活动 2020-05-04，`public/modules` 25 个 HTML 模块页；自称 “Basic Lua Documentation”。 |
| [hendrikp/MisScriptBinds](https://github.com/hendrikp/MisScriptBinds) | 基于 1.11，纯文本函数+参数，不含返回/示例；BSD-2-Clause。 |
| [MisModding/MisLuaCompletions](https://github.com/MisModding/MisLuaCompletions) | 最后 push 2023-04-22，VSCode Lua 补全，`documentation/` 有 README/Installation/GeneralUse。 |
| [MisModding/CodeLibrary](https://github.com/MisModding/CodeLibrary) | 代码片段，最后 push 2022-02-16。 |
| [MisModding/MisModWorkspace](https://github.com/MisModding/MisModWorkspace) | 预配置 VSCode 工作区。 |
| [MisModding/miscreated-tstl](https://github.com/MisModding/miscreated-tstl) | TypeScriptToLua 绑定。 |
| [4iY/MisModPacker](https://github.com/4iY/MisModPacker) / [MisModding/MisModPublisher](https://github.com/MisModding/MisModPublisher) | 打包器 / 上传器（指南推荐）。 |
| [Svaltek/MisModKitchen](https://gitlab.com/svaltek/public/mismodkitchen) | 名字像文档，实为发布工具，不是 API 手册。 |
| [MisModding/mFramework2](https://github.com/MisModding/mFramework2) | 社区框架，最后 push 2021-08-28；homepage 的 Pages 站已 404。 |
| [MisModding/MiscreatedServerPluginLoader](https://github.com/MisModding/MiscreatedServerPluginLoader) | 加载未打包/本地脚本的高级插件加载器（2022）。 |
| [SvalTek/MisExtender](https://github.com/SvalTek/MisExtender) | Lua 调外部命令（Deno），用于外部 API/自动化；2026-03 有更新。已读文档并蒸馏成 [community-misextender.md](community-misextender.md)（社区，无 LICENSE/release，未实测）。 |
| [Spafbi/mis-information](https://github.com/Spafbi/mis-information) | 跟踪各版本 Lua/XML 变化（MIT）；最后 push 2026-06（v1.2.5 快照）。2026-12-23 与 1.2.10 对比：Lua 仅新增 UIBridge.lua + cef_uibridge_loader.lua，零内容变更；详见 [current-1.2.10-script-facts.md](current-1.2.10-script-facts.md)。 |
| [Modding requests / 已加功能表](https://docs.google.com/spreadsheets/d/1xDgNs_XqrY1U0swqOLfBuNdW5uXbbjKYg2xTWBFCPGg/edit) | 2026-12-23 读取 CSV：34 条请求（31 Accepted），第 4 列 “Feedback from Entrada Devs” 记有 2020-04..11 的开发者反馈。已蒸馏成 [post-111-api-additions.md](post-111-api-additions.md)。原表仍在改，别把 TRUE 当已上线。 |

## 使用警告

1. 官方最新版 1.2.9/1.2.10 仍在改 Lua API；社区 API 文档是 2020 年（1.11）的，**不可当当前 API 真值**。先以当前版 `Scripts.pak` 的示例与实测为准。
2. 官方最新补丁明确 **UI Modding 只是 Planned**；别据旧讨论宣称新版可用 HTML/CSS/JS UI Mod。
3. 社区 `Therosin/MisLuaApi` 仓库已 404，用 MisLuaCompletions。
4. 还没做：进官方 Discord 读 sticky documents；确认官方说的 GitHub 列表；从当前客户端/服务端 Scripts.pak 重新生成 1.2.x 的官方案例与 API 对照。
