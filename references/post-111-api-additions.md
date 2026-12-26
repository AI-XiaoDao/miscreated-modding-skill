# Modding Requests 表：Entrada 开发者反馈里的 API（2020，补 1.11 静态索引）

来源：Google Sheet「Miscreated Modding Requests」
<https://docs.google.com/spreadsheets/d/1xDgNs_XqrY1U0swqOLfBuNdW5uXbbjKYg2xTWBFCPGg/edit>
（2026-12-23 直接读取该公开表的 CSV；原始表格仍在更新。）

**证据等级**：这是社区维护的公开表格，第 4 列叫 “Feedback from Entrada Devs”；
不是官方手册。表头写 “34 条 / 31 Accepted”；`Accepted=TRUE` 只是同意转给开发者，
**不等于新加了功能**——大量反馈是 “Already possible”、“Duplicate” 或 “Will not be implemented”。
反馈标注日期集中在 2020-04 至 2020-11。**晚于本 skill 的 1.11 静态索引**
（`mis-scriptbinds.txt` 是 1.11，2020-06-06 导出）的条目，用前必须 `type(obj.Method)=="function"` 探测，
并在当前版本实测。

## 1.11 索引里没有、但反馈明确说已加/可用的

| API / 行为 | 反馈日期 | 用法 / 坑 |
|---|---|---|
| `Player:CheckEntityOpenable(target, partid)` | 2020-06-18 | 返回 true/false，可自己覆写“能否打开这个 inventory”（自定义锁）。 |
| `Player:GetEmote()` / `Player:GetStance()` | 2020-11 | 返回 Number / String（例：`"Prone"`）。 |
| `Player:IsCaptured()`、`Player:SetCaptureType(type, owner)` | 2020-10 | `type` 是 capture item 的数字类型（看 ducttape 等的 `capturetype`），`owner` 是实施 capture 的玩家。 |
| `player:SetModelIndex(index)` / `GetModelIndex()` / `IsFemale()` | 2020-11 | Set 仅在 Server；要 respawn 才应用（经 revive 传）；下线会持久化。新模型加进 `GameSDK/Scripts/GameRules/EquipmentLoadoutPackages.xml`，可用 id **1–14**（对应 DB 的 gender 字段）；文件名要含 `human_female` 才有正确女声；Editor 只有 `ed_forcePlayerModelIndex=1` 的 `fileModelFemale` 测试路径，不能代表实机。 |
| `vehicle:ReadOrRestoreJSON(restore, json, resetOnRead)` | 2020-09 | 1.11 索引签名为两参 `ReadOrRestoreJSON(restore,json)`；第三参 `resetOnRead` 是后来加的。读时保持 false，避免读一次就 reset。 |
| `Item:SaveValue()` / `Item:RestoreValue(value)` | 2020-04 | item.lua 可覆写的 JSON 持久字段（不是 ScriptBind）。**写入内容必须自己 sanitize**——反馈原话：输入里若有不慎的引号等，可能把数据库弄坏。 |
| `ISM.GiveItem` 对新 storage 的返回值 | 2020-10 | 新 storage 里成功时返回 **classname**（字符串），旧式返回 entity id。同一 API 版本间返回类型会变：调用方要兼容两种，不能硬 assert 是 userdata/数字。 |
| `GameRules.GetStorageContent` 列新 storage | 2020-10 | 新 storage 会返回/列出 classname；旧库存返回实体。可带可选 `entityClassFilter`。 |
| 新 storage 的 `ISM.GiveItem` 使用注意 | 2020-06 | （反馈给玩家持久化/同步）`ISM.GiveItem` 之后，衣服/武器要在远端玩家身上显示，需要双方 re-relevance（约 900m 外一段时间）；不要以为函数返回就全网立即可见。 |
| `GetActiveHoliday()` | 2026-07 官网补丁页 | 官方最新 1.2.9 补丁页才提到，不在 2020 表/1.11 索引里。属于 1.2.x 时代接口，旧版不可假设存在。 |

已在本 skill 的 1.11 索引里可查、但表格给了关键语义的：

- `GetGUID()`：拿数据库 global id，**Server only**；不要拿 ISM.GiveItem 的临时 id 当跨重启唯一 id。
- `GameRules.GetStorageContent(entityId, [entityClassFilter])`：返回 entity 表或 nil（非 storage）；filter 可选，可空。反馈说 2020-04-21 新增。
- `Entity.SetWorldScaleV(vScale)`：XYZ 非等比例缩放（2020-06-02，cgf only）。
- `MyPlayer.GetClanId()`、`GetClanData()`（clanid, clanname, rights 的表）、`PlotSign.GetClanId()`（2020-06-03）。
- `MyPlayer.ResetActionable()`（2020-06-03）：交互客户端专用。
- `System.AddKeyBind`、`System.AddCCommand`、`System.RemoveCCommand`：1.11 索引里已有。
- `UIAction.GetScreenPosFromWorld`：1.11 索引有签名（参数类型是 `Vec3` in/out 等）。

## 有具体写法的（2020 反馈原文摘录）

### 按键 / RCON 白名单命令 / Disconnect

```lua
function helloworld(text)
    Log("test test:" .. text)
end
System.AddCCommand("testtest", "helloworld(%1)", "")
System.AddKeyBind("k", "testtest Hello")          -- 也支持 "alt_k" 之类修饰名

-- 覆盖本来被 whitelist 挡住的命令，让它走 RCON：
System.RemoveCCommand("map")
System.AddCCommand("map", "helloworld(%1)", "")
```

- 离线清理不要轮询：`Miscreated.Server.OnClientDisconnect(channelId)`。
- “进入 modded 服时客户端也重载全部脚本，避免 server/client RMI 协议不一致” — 反馈说 Implemented。
- AI：2020-06-02 说加了 "Integration(Profile, Actions) + Core() blackboards / AI Factions reload"；表格没给函数名，别猜。

### 自定义 item/context action（2020-04 & 06）

- 世界物品：覆写/调用 `GetActions` + `PerformActions`（及 RMI）。
- 背包右键菜单（2020-04 才可用，之前反馈说 ContextAction not possible yet）：
  见 `item.lua` 的 `GetContextActions` + `PerformContextAction`。
- 异步 `GetActions` 要等服务端 RMI 后再刷新菜单：
  1. `GetActions` 里先向服务端 RMI，并返回空 actions；
  2. 服务端回 RMI 到发起交互的客户端；
  3. 该客户端调用 `player:ResetActionable()`，系统会重调 `GetActions`。
  **只在交互的客户端调用**，否则会关掉所有客户端菜单。
- 不要指望给 ammo box 加自定义 XML load/unload：反馈 “Will not be implemented”，让走 Lua action。

### vehicle / entity / UI 3D

```lua
-- 车辆
local dmg = vehicle:GetComponentDamageRatio("hull") -- 0..1，越大越坏（inverse health）
-- 血量约等于 1.0 - dmg
vehicle:SetHealth(health)                          -- 0..1 设置所有 part
vehicle:ReadOrRestoreJSON(false, json)             -- false=读，true=恢复；含 fluids/items/skins
-- 1.11 后：ReadOrRestoreJSON(restore, json, resetOnRead)，读时 resetOnRead 传 false

-- 3D 世界坐标 → Flash 屏幕坐标
local pos, offset = UIAction.GetScreenPosFromWorld(elementName, instanceID, vPos, vOffset, bScaleMode)
-- offset.z = scale；offset.x / offset.y 是屏幕边缘溢出标记
```

- `GetScreenPosFromWorld` 要每帧刷新（timer/timeout/interval 0 或极小），每帧把数据打包成一次 Lua→Flash 调用，否则性能很差。
- 旧 Flash UI 重载：`gfx_reload_all`（soft）、`gfx_reload_all_mod`（只重载 `GameSDK\Libs\UI\UIElements\mod_*.xml`）、`common.lua` 的 `ReloadModUIOnlyOnce()`；
  示例：`mod_TestUI.xml` → `UIAction.ShowElement("TestUI", 1)`（第二参是自选 instance id）。反馈警告少 reload、可能崩。
  **这是 2020 的 Scaleform 时代；1.2.9 官网说正在迁 CEF，UI Modding 仍 Planned，别直接套到新版。**
- `Entity.MaterialFlashInvoke` 用来调 Flash 材质实例方法；官方开发者让参考引擎 `CScriptBind_Entity::MaterialFlashInvoke` 与 `Cb_radio`（Surviotron）材质写法。

### CVAR / 玩家初始化

- 2020-06-09 加服务器 cvar **`g_gameRules_restorePlayer=0`**（默认 1）：禁止 DB 恢复玩家位置与装备，由 Lua 自己处理。
  `InitPlayer` 里用 `SetWorldPos`（服务器权威），之后才用 `TeleportTo`（服务端请求玩家传）。
- `Player:CheckEntityOpenable` 可以自定义 inventory 锁。

### UI 重载样例（评论给的外部 zip 链接，未核）

反馈里给过一个 Google Drive 链接（旧 Scaleform/UI Action 示例 zip）；2026-12-26 复查返回 404，原内容未取得。不要把它当作可用样例，也不要运行来源不明的代码。

## 表里 FALSE / 未给反馈（别写成可用）

- 自定义 respawn timer（30s 缩短）— FALSE，无反馈。
- 客户端 RMI `ServerProperties` 不工作 — FALSE，无官方修复反馈。
- 按 faction 的 HealthRegen/FoodDecay/WaterDecay/WeightLimit/maxHealthMultiplier 各自 cvar — FALSE，无反馈。
- 自定义 SQLite 数据库 — 反馈只是 “Already possible-partly: read/write files, serialize/unserialize Lua table + item SaveValue/RestoreValue”；**没有新 SQLite 接口**。
- 自定义 flowgraph 节点 — 反馈让用 `System.AddCCommand` + 命令；官方说地图文件不打算放出，自己用自制/社区地图。flowgraph 可试 runtime prefab（不保证）。
- 新 storage 相关返回类型见上（注意并非旧签名兼容）。

## 与旧索引的交叉核对

`greps` 1.11 `mis-scriptbinds.txt`：`SetWorldScaleV`、`GetStorageContent`、`GetGUID`、`GetClanId`、`GetClanData`、
`ResetActionable`、`ReadOrRestoreJSON`（两参版本）、`AddKeyBind`、`AddCCommand`、`RemoveCCommand`、
`GetScreenPosFromWorld`、`MaterialFlashInvoke`、`AI.GetStance` 在。
**不在**：`CheckEntityOpenable`、`SetCaptureType`、`IsCaptured`、`SetModelIndex`、`GetModelIndex`、`IsFemale`、
`Player.GetEmote`（索引里的 `AI::GetStance` 不是 `Player.GetStance`）、`SaveValue`、`RestoreValue`、`GetActiveHoliday`，
以及 `ReadOrRestoreJSON` 的 `resetOnRead` 第三参。用这些前先做 `type(x.Method) == "function"` 探测并实测。

> 注意：表格是 2020 年资料，**不等于** 1.2.x 当前版本已经/仍然如此；1.2.9 的新加 `GetActiveHoliday()` 也说明静态列表已落后。
> 本表只用于“知道该去游戏脚本/API 里查什么方法名”，不能替代 `Scripts.pak` + 实机验证。

---

## 官方补丁帖补的 API（1.12–1.17，2026-12-23 核对）

来源：Steam 官方 Patch Notes 论坛 1–4 页（2019-05..2021-03）28 个官方更新帖；以下为正文原话里“Modding/For modding”小节。

- **1.12.0（2020-08-21）** — 全实体 Lua 网络相关性绑定：
  `SetIsAlwaysNetRelevant(bool)` / `GetIsAlwaysNetRelevant()` / `SetIsNeverNetRelevant(bool)` / `GetIsNeverNetRelevant()` /
  `SetNetTickAmount(float)` / `GetNetTickAmount()` / `SetNetPendingUpdate(bool)` / `SetNetAlwaysUpdated(bool)` / `GetIsNetAlwaysUpdated()`；
  PlotSign: `GetPartEntityId()`；Player: `GetActionableEntityId()`、`GetActionableEntityPhysPartId()`（用于判断玩家正瞄准谁/哪个 part）。
- **1.14.0a（2020-10-23）** — `ISM.GiveItem` 新 storage 成功返回 **classname**；`GetStorageContent` 列 classname（filter 可用）；
  模组 AirDropCrates 可按 XML 用旧或新 storage。
- **1.15.0（2020-11-24）** — `player.GetEmote` / `player.GetStance`（GetStance 现在返回 stance 名）；
  `player.SetModelIndex(index)`（Server 端，需 respawn 应用，经 revive 传输）、`player.GetModelIndex()`、`player.IsFemale()`。
  （模型/可用 id 等细节见上方的 Modding Requests 证据）
- **1.17.0（2021-03-08）** — `ISM.GetItemClassInfo`（一次拿全部基础 item class 信息的表）；
  `HUD.LocalizeString(txt)`（翻译文本，UI/Lua Mod 可把 `@label` 翻好）；`ISM.GetItemDescription(className)`、`ISM.GetItemMass(className)`、
  `ISM.GetItemStackSize(className)`、`ISM.GetItemDisplayName(className)`（无则空串）、`ISM.GetItemVendorCost(className)`（AmCoin 价）；
  新增可覆盖的白名单占位命令 **`mod_command`**；vehicle placeholders 加到 **13–24**。
- 官方 1.13.0 / 1.16.0 更新帖正文没有 Modding/Lua 新增项（1.14.0 主帖只有 1.14.0a 的补充）。
- 目前（2026-12-23 的 1.2.10 测试环境）二进制里仍能看到 1.15 的 `GetEmote/GetStance/GetModelIndex/SetModelIndex/IsFemale` 和 1.17 的
  `GetItemClassInfo/GetItemDescription/GetItemMass/GetItemStackSize/GetItemDisplayName/GetItemVendorCost/LocalizeString`（CryGameSDK.dll 字符串）。
- **1.12 网络绑定已在 1.2.10 二进制核对（2026-12-23）**：服务端 `CryEntitySystem.dll` 找到全部 9 个方法名
  （`SetIsAlwaysNetRelevant`/`GetIsAlwaysNetRelevant`/`SetIsNeverNetRelevant`/`GetIsNeverNetRelevant`/`SetNetTickAmount`/`GetNetTickAmount`/`SetNetPendingUpdate`/`SetNetAlwaysUpdated`/`GetIsNetAlwaysUpdated`，旁边有 bIsAlwaysRelevant/flTickAmount 等参数名）；
  **客户端 `CryEntitySystem.dll` 只有后 5 个（NetTickAmount/NetPendingUpdate/NetAlwaysUpdated/GetIsNetAlwaysUpdated），没有
  `SetIsAlwaysNetRelevant` 等 4 个 IsAlways/IsNever 方法**。→ 这些“始终/永不网络相关”绑定在 1.2.10 至少是 server-only；客户端别直接调用，
  如需双端写要 `type(entity.SetIsAlwaysNetRelevant)` 探测并分端。`GetPartEntityId`/`GetActionableEntityId`/`GetActionableEntityPhysPartId` 在双端 `CryGameSDK.dll`。
  字符串存在证明该名字编进模块，不等于运行时一定可调；最终仍以 `type()` + 实测为准。
- 1.2.10 `Scripts.pak` 实况、HolidayManager 的真入口 `HolidayManager.GetActiveHoliday()`（不是裸全局）见
  [current-1.2.10-script-facts.md](current-1.2.10-script-facts.md)。
