# MisModding 社区资料（MisModding-101 / MisModWorkspace / 工具链）

检索日期：2026-12-26（读 GitHub 仓库页、README 与仓库元数据）。
本文件只做**索引与摘要**：没有下载安装社区工具，没有在 1.2.10 上重新实机验证这些旧资料。
MisModding 生态主要活跃于 2020–2022；遇到路径、接口或上传流程冲突时，以本 skill 的
[current-1.2.10-script-facts.md](current-1.2.10-script-facts.md)、
[workshop-and-upload.md](workshop-and-upload.md) 的当前实测为准，社区资料只作交叉参考。

## 1. MisModding-101（入门指南，2★）

- 仓库：<https://github.com/MisModding/MisModding-101>
- 许可：CC-BY-SA-4.0；2026-12-26 抓取时 HEAD `902d18bc9eff`（2022-02-01）。作者为 Miscreated Modding 社区、4iY 整理。
- 主题：初始环境 → Lua/XML 示例 → `.pak` 打包 → Steam Workshop 上传。适合新手建立整体流程概念。

### 可复用的要点

- 不直接改游戏目录里的原文件；先复制到游戏外的工作目录再改。
- `.pak` 内部必须保留从 `GameSDK/` 开始的完整相对路径（例：`MyMod.pak\GameSDK\Scripts\Spawners\VehicleSpawnerManager.lua`）。
  只把修改后的单个文件平铺进 pak 不会生效。
- 指南推荐的旧版流程是 MisModPacker 打包；上传优先用 MisModPublisher，其次才手工 SteamCMD。
- 喷点/生成器旧示例：
  - `VehicleSpawnerManager.lua`：`initialMinVehicles`、`abandonedTimer`、`AbandonedRespawnTimer`、
    `destroyedTimer`、`destroyedRespawnTimer` 可调；指南提醒计时器带随机范围，不能按精确秒数预期。
  - `ActionableWorldManager.lua`：`uses`、`percentage` 影响采集次数/每次产出。
  - `ItemSpawnManager.lua`：同一 category 内全部 class 的 `percent` 合计必须为 100，否则整个 category 不工作；
    优先用 `ism_mods` / `vsm_mods` 的追加示例，少做整文件覆盖。
- 物品 XML：`<params>` 里 `mass`、`stack_size`；指南提醒 UI 堆叠数量超过 255 的显示问题、带 health 的物品不宜堆叠；
  `<storage>` 最多 2 个存放位。具体字段仍以当前 `game/原版` 和 [workshop-and-upload.md](workshop-and-upload.md) 为准。
- 上传：`mod.vdf` 中记下 `publishedfileid`；Workshop 物品必须为 Public 或 Unlisted，否则服务器不加载。
  指南提到用独立、未在运行的 Steam 账号上传；**不要把账号/密码/验证码写进脚本、文档、日志或 skill**，
  使用本机已配置的 SteamCMD 登录态或隐藏输入。
- 该指南早于当前 1.2.10，部分示例是整文件覆盖；不要照抄成生产方案。补充以官方示例包和本 skill 的 1.2.10 实测为准。

## 2. MisModWorkspace（VS Code 工作区，0★）

- 仓库：<https://github.com/MisModding/MisModWorkspace>
- 许可：CC0-1.0；2026-12-26 HEAD `a23f34cc2ab8`（2020-10-23）。
- 用法：以自己的 mod 目录为根放一份工作区；`Workspace/` 目录对应最终 pak 内的 `GameSDK/`，
  常见源码位置 `{mod}/Workspace/Scripts/mods`。含 Lua 模板和注释。
- 依赖 VS Code 扩展 `sumneko.lua`、`vscode-lua-format`、`tomblind.local-lua-debugger-vscode`、
  Todo Tree、Error Lens 等；自带 `.lua.compleations.d` 补全不完整，仅供参考。
- 这是 2020 年的编辑器辅助材料，不包含可替代本 skill 的 1.2.10 API 事实。

## 3. 相关公开仓库（星标为 2026-12-26 快照）

| 仓库 | ★ | 用途与状态 |
|---|---:|---|
| [csprance/MisRCON](https://github.com/csprance/MisRCON) | 19 | RCON、任务调度、服务器托管工具；运维用，不是制作 Skill |
| [Spafbi/mis-information](https://github.com/Spafbi/mis-information) | 7 | 跟踪 Miscreated 更新间 LUA/XML 变化（MIT）；适合当更新差异对照 |
| [MisModding/MisModding-101](https://github.com/MisModding/MisModding-101) | 2 | 上述入门指南 |
| [4iY/MisModPacker](https://github.com/4iY/MisModPacker) | 2 | `.pak` 打包工具；README 未声明 SPDX 许可（`NOASSERTION`），再分发前先看仓库 LICENSE |
| [nuxy/MiscreatedMods-DOA](https://github.com/nuxy/MiscreatedMods-DOA) | 2 | 现成服务端 mods 示例（Alien Invasion / PVP-PVE） |
| [MisModding/MisServer-101](https://github.com/MisModding/MisServer-101) | 2 | 服务端配置指南 |
| [MisModding/MisModPublisher](https://github.com/MisModding/MisModPublisher) | 1 | 指南推荐的发布工具；GPL-3.0 |
| [csprance/miscreated-mod-tools](https://github.com/csprance/miscreated-mod-tools) | 1 | 制作 mod 用的资产/工具 |
| [csprance/mis-publisher](https://github.com/csprance/mis-publisher) | 0 | Steam Workshop 发布工具 |
| [MisModding/MisModWorkspace](https://github.com/MisModding/MisModWorkspace) | 0 | 上述 VS Code 工作区 |
| [MisModding/CodeLibrary](https://github.com/MisModding/CodeLibrary) | 0 | 代码片段/示例 |
| [MisModding/MisLuaCompletions](https://github.com/MisModding/MisLuaCompletions) | 0 | Lua 补全 |
| [MisModding/miscreated-tstl](https://github.com/MisModding/miscreated-tstl) | 0 | TypeScript→Lua 绑定 |
| [MisModding/mFramework2](https://github.com/MisModding/mFramework2) | 0 | 社区 Modding Framework |
| [MisModding/MiscreatedServerPluginLoader](https://github.com/MisModding/MiscreatedServerPluginLoader) | 0 | 服务端插件加载器 |

## 4. 与本 skill 的组合方式

1. 写新 Mod 先按 [SKILL.md](../SKILL.md) 的流程查官方扩展点、`mis-scriptbinds.txt` 与当前版本文档。
2. 需要**入门视角/旧版打包或发布步骤**时，回看本文件第 1–2 节；工具二进制先在测试环境审查再运行。
3. 游戏更新后，用 [Spafbi/mis-information](https://github.com/Spafbi/mis-information) 的差异思路对照 LUA/XML，
   只作为线索，结论仍以原版包和实机验证为准。
4. 社区仓库只提供流程与工具入口；不要把它们 2020 年的接口、路径或行为描述当成 1.2.10 的“已验证”事实。
