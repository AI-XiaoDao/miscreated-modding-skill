---
name: miscreated-modding
description: 开发、学习、打包、上传、部署或调试 Miscreated（Steam App 299740；1.0.1.2043 / 1.2.x）服务端 Mod 与 Steam Workshop Mod 时使用。覆盖官方 scripts/mods 加载器、ChatCommands、天气/刷怪扩展目录、物品 XML、.pak 打包、SteamCMD 上传、hosting.cfg steam_ugc、专用服验证与回滚。
---

# Miscreated Modding

社区维护的 agent skill，**不是 Entrada Interactive 官方文档**。版本快照：2026-12-26。
核心事实来自 Miscreated 1.2.10 的自有安装副本与公开社区资料；换版本、换机器或依赖引擎回调时都要重新实测。

## 何时使用

- 新建或修改 Miscreated 的服务端 Lua/XML Mod。
- 制作、打包、上传或更新 Steam Workshop `.pak`。
- 排查 Mod 不加载、刷怪不生效、聊天命令无效、物品缺图标、UGC 不下载。
- 管理专用服 `hosting.cfg` 的 `steam_ugc` 与回滚。

不适用于其它游戏，也不能证明第三方 Mod 或任意二进制修改在官服/反作弊环境可用。

## 先取证，不猜 API

状态只使用：`已验证` / `代码完成未实机` / `已失败` / `仅设计`。

1. 从自己的游戏安装读取**原版** `Scripts.pak`；不要拿已改过的包当 baseline。
2. 先查 [references/mis-scriptbinds.txt](references/mis-scriptbinds.txt) 的精确定义/大小写/参数，
   再查 [references/current-1.2.10-script-facts.md](references/current-1.2.10-script-facts.md) 与
   [references/post-111-api-additions.md](references/post-111-api-additions.md)。
3. 方法名存在不等于对 Lua 可见；用 `type(obj.Method) == "function"` 探测并做行为验证。
   二进制候选见 [references/binary-derived-api-candidates-1.2.10.md](references/binary-derived-api-candidates-1.2.10.md)，它们都未运行时验证。
4. 官方没有完整 Mod 手册；资料边界见 [references/official-sources.md](references/official-sources.md)，
   官方视频课程见 [references/official-video-curriculum.md](references/official-video-curriculum.md)。

## 官方扩展点（1.2.10 原版 `LoadScriptFolder` 扫描）

路径都在 `Scripts/` 之下；进 `.pak` 后前面还要加 `GameSDK/`。

| 扩展目录 | 调用位置 |
|---|---|
| `mods` | `main.lua`、`common.lua` |
| `GameRules/ChatCommands` | `Miscreated.lua`（BattleRoyale 也调用） |
| `spawners/aism_mods` | AISpawnerManager.lua |
| `spawners/animal_mods` | AnimalSpawnerManager.lua |
| `spawners/asm_mods` | ActionableWorldManager.lua |
| `spawners/event_mods` | CrashSpawnerManager.lua |
| `spawners/ism_mods` | ItemSpawnerManager.lua |
| `spawners/part_mods` | PartSpawnerManager.lua |
| `spawners/rrai_mods` | AIRoundRobinManager.lua |
| `spawners/skin_mods` | SkinSpawner.lua |
| `spawners/ssm_mods` | StructureSpawnerManager.lua |
| `spawners/vsm_mods` | VehicleSpawnerManager.lua |
| `weather/mods` | weather.lua、weather_canyonlands.lua |

优先走原版已调用的扩展目录（`scripts/mods/<name>.lua`、`*_mods`、`weather/mods`、
`ChatCommands/<name>.lua`），少做整文件覆盖。原版大脚本随更新会漂移，覆盖范围越大越易冲突。

## 最小目录与打包结构

```text
MyMod/
├─ GameSDK/
│  ├─ Scripts/mods/example_hello.lua
│  ├─ Scripts/GameRules/ChatCommands/example_chat.lua
│  └─ Scripts/Entities/Items/XML/.../example.xml
├─ preview.jpg
└─ mod.vdf                 # 上传元数据，不属于 pak 内容
```

Workshop `.pak` 是一个 ZIP，根目录从 `GameSDK/` 开始，例如
`GameSDK/Scripts/mods/example_hello.lua`。原版 `Scripts.pak` 的条目没有 `GameSDK/` 前导，两者不要混。
官方/社区打包器可参考 [references/community-mismodding.md](references/community-mismodding.md)。

## 最小 Lua 模式

`scripts/mods` 下的文件被 `LoadScriptFolder` 逐文件执行；文件顶层代码就是入口，不需要导出。

```lua
-- GameSDK/Scripts/mods/example_hello.lua
local function hello()
    System.Log("[example] OnInitAllLoaded")
end

RegisterCallback(_G, "OnInitAllLoaded", function()
    hello()
end)
```

要点：

- 回调注册函数名是首字母大写的 **`RegisterCallback`**，不是小写。包装返回值时用
  `RegisterCallbackReturnAware`，post 回调必须 `return ret`。写错名字可能被 `type(...) == "function"` 静默跳过。
- 一次 1.2.x 测试中，`scripts/mods` 的脚本按文件名字典序执行；不要依赖同目录另一个模块已在顶层执行完，把跨文件依赖放到运行时函数里。
- `System.GetEntity(id)`、`System.GetEntitiesByClass("Player")` 可用于基础查询；先 `pcall`
  并验证副作用。`System.Log` 是否出现在 `server.log` 不可靠，不能当唯一成功证据。
- 一次 1.2.x 测试中，物品实体的这些脚本方法挂在 `ent.item` 子表：`IsStackable()`、`GetMaxStackSize()`、`GetStackCount()`、
  `SetStackCount(n)`（1.11 索引也有同名 `Item` 绑定）。应逐次重新取得 `ent.item` 并 `pcall`，不要把方法直接调在 `ent` 上。
- 文件读写要 `pcall`、关闭句柄；配置写入用 `.tmp` → flush/close → 原子 rename；读不到或损坏时 fail-closed。
- 一次 1.2.x 测试观察到 `Script.SetTimer` / `SetTimerForFunction` 约 128 秒才触发，远慢于名义时长；
  周期任务不要假设精确间隔，优先事件驱动并实机测量。

## 聊天命令、刷怪、天气与物品

- 聊天命令放在 `GameSDK/Scripts/GameRules/ChatCommands/<name>.lua`：

  ```lua
  ChatCommands['!hello'] = function(playerId, command)
      System.Log("[hello] " .. tostring(playerId) .. " args=" .. tostring(command))
  end
  ```

  命令名和感叹号就是 key；参数以字符串传入。权限判断必须在服务端按可信玩家身份做，不能信任客户端输入。

- 刷怪扩展在 `scripts/spawners/*_mods`。原版 `Sample_NewItem.lua` 演示了向
  `ItemSpawnerManager.itemCategories` 的 category 追加 class，并从已有项扣减 `percent` 以保持合计 100%。
  MisModding-101 指南称合计不为 100 时该 category 不工作（未在现代版本独立重测）。先看原版样本和目标 manager，再改表。
- 天气扩展在 `scripts/weather/mods`。官方 `Sample_DisableWeather.lua` 演示调整已有 `Weather.patterns` 的 `probability`；
  `Sample_NewWeather.lua` 演示用 `table.insert` 新增 pattern，并从 ClearSky 扣减概率使合计仍为 100%。
  改完用实际天气验证（官方样本注释提到 `wm_startPattern` 可列出概率），不能只看加载日志。
- 物品 XML 可覆盖原路径，也可新增 `item`；`stack_size`、`mass`、`<storage>` 等字段先对原版核对。
  新物品通常还要图标 `libs/ui/inventory/item_images/<lowercase>_48.png`（缺图标通常只报警告，不代表物品加载失败）；
  新外观还要合法的 CryEngine geometry/材质/贴图资源。Lua 不能生成模型。
- CE 式实体/UI/CEF 细节不是当前稳定公开 API；1.2.10 的 `UIBridge` 只有演示 endpoint，
  读 [references/cef-ui-bridge-1.2.10.md](references/cef-ui-bridge-1.2.10.md)，不要宣称 UI Modding 已公开。

## 打包、上传、部署

1. 把 `GameSDK/...` 全目录结构压成 ZIP 并命名 `.pak`；保留目录大小写/完整相对路径。
2. 用 VDF 描述 Workshop item，App ID 是 **299740**：

   ```vdf
   "workshopitem" {
     "appid" "299740"
     "contentfolder" "C:\\path\\to\\staging"
     "previewfile" "C:\\path\\to\\preview.jpg"
     "visibility" "0"
     "title" "..."
     "description" "..."
     "changenote" "..."
     "publishedfileid" ""
   }
   ```

   首次上传 `publishedfileid` 留空；成功日志/结果中的 PublishedFileID 要保存，下次更新填同一个 ID。
   `visibility` 数字映射以 Steam Workshop 当前文档为准；物品至少要对目标服务器/玩家可见（指南提 Public/Unlisted）。

3. 用本机 SteamCMD 上传：`steamcmd.exe +login <account> +workshop_build_item <vdf> +quit`。
   **不要把密码、Steam Guard 验证码或 token 写进 `.bat`、仓库、日志、skill。** 使用交互输入/隐藏输入/已配置登录态。
   日志出现 `Steam Guard` 字样不等于失败；以最终 `Success` 与 PublishedFileID 为准。失败不要暴力重试。
4. 专用服 `hosting.cfg` 写 `steam_ugc=<id1>,<id2>`（逗号分隔）。服务器通常**首次启动才下载 UGC**，
   日志会有 `Processing UGC contentId` → `Installed UGC contentId path: ...`；检查下载大小/版本与上传包一致。
5. 首次下载后**再重启一次**，让 `scripts/mods` 等脚本目录可靠枚举；不要只根据“已安装 UGC”宣称 Mod 已执行。
6. 上传成功不等于功能生效。用外部可见副作用验证：例如启动早期临时设置专用服名称，或直接检查持久化的数据/游戏行为；
   验证后撤销诊断改动。具体平台差异与服务端配置以 [references/workshop-and-upload.md](references/workshop-and-upload.md) 为准。

## 专用服验证与回滚

1. 备份原版 `Scripts.pak`、`hosting.cfg`、旧 UGC 列表和平台配置；确认回滚可恢复。
2. 优先只改 `steam_ugc` 和 Mod 包，**不要直接把原版 `Scripts.pak` 当最终方案**；只读原始包用于研究。
3. 需要确认脚本加载时，设置一个外部可读的副作用并重启；读日志确认 UGC Installed、Script System Initialization，
   再验证实际行为。A2S/服务器列表的 SERVER NAME 可能只在启动早期上报；晚到回调不要只靠改名判断。
4. 逐项验：未授权玩家不能触发管理命令；刷怪数量/概率与目的匹配；物品可被识别、图标不缺失；
   新版本包已被服务器下载；玩家重新进服后仍正常。
5. 失败先恢复上一个可工作配置与包；保留日志/时间/包 hash 作为证据。不要在生产上长时间停在未验证状态。

## 常见故障速查

| 现象 | 先检查 |
|---|---|
| 日志有 `Installed UGC`，功能没变化 | 首次下载后是否又重启；pak 是否从 `GameSDK/` 开始；Lua 语法/加载点 |
| 聊天命令 `nil` / 无效果 | `RegisterCallback` 大小写；命令 key 的大小写与 `!`；脚本是否被加载 |
| 挂载脚本顶层就退出 | 同目录加载顺序（字典序）；跨模块依赖是否放到了运行时 |
| 玩家背包堆叠异常 | 是不是对 `ent.item` 调 API；`pcall` 是否吞错 |
| 刷物 category 完全不出 | 该 category 的 `percent` 合计是否为 100 |
| 物品加载但无图标 | `libs/ui/inventory/item_images/<lowercase>_48.png` 是否存在 |
| 上传后服务器还是旧版本 | 是否填了同一 `publishedfileid`；server 是否真实下载了新大小并重启 |

## 参考索引

- [official-sources.md](references/official-sources.md)：官方资料边界、补丁/视频/社区来源。
- [official-video-curriculum.md](references/official-video-curriculum.md)：21 集官方 Modding 视频总表。
- [official-first-mod-lunchbox.md](references/official-first-mod-lunchbox.md)：官方 First Mod（Lunchbox）案例拆解。
- [current-1.2.10-script-facts.md](references/current-1.2.10-script-facts.md)：1.2.10 官方包实测的加载点与事实。
- [post-111-api-additions.md](references/post-111-api-additions.md)：1.11 之后开发者反馈/补丁里的 API 线索（需探测）。
- [binary-derived-api-candidates-1.2.10.md](references/binary-derived-api-candidates-1.2.10.md)：未验证候选，不可直接依赖。
- [cef-ui-bridge-1.2.10.md](references/cef-ui-bridge-1.2.10.md)：CEF↔Lua 只读观察，非稳定 UI API。
- [mis-scriptbinds.txt](references/mis-scriptbinds.txt)：1.11 社区导出的函数索引（BSD-2-Clause，许可见 [references/mis-scriptbinds.LICENSE.txt](references/mis-scriptbinds.LICENSE.txt)）。
- [workshop-and-upload.md](references/workshop-and-upload.md)：打包/上传/部署工作流与证据边界。
- [community-mismodding.md](references/community-mismodding.md)：MisModding 指南/工作区/工具索引。
- [community-misextender.md](references/community-misextender.md)：MisExtender 外部命令桥（未实测、非官方）。

社区资料有版本滞后与未验证声明。引用时保留原链接与证据状态，不要升级成“官方已确认”。
