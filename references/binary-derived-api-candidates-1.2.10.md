# 1.2.10 客户端二进制里的 API 候选（启发式，**未运行时验证**）

日期：2026-12-23。对象：Miscreated 1.2.10 客户端 `Bin64/CryGameSDK.dll`
方法：提 ASCII 标识符（长度≥4、PascalCase）、去掉 1.11 `mis-scriptbinds.txt` 里已有名字，
再按“该字符串前后 ±40 个字符串中有多少是 1.11 里已知的方法名”打分（方法表里名字/参数相邻）。
**高分 ≠ 一定可调用**：可能只是 C++ 内部方法名、日志字符串、或 1.11 清单漏掉的旧功能。
以下只是“值得 first test”的候选；不要在正式 Mod 里直接依赖，先用 `type(obj.Method)` 探测。

## 有官方 1.2.10 Lua 用法坐实的（可直接用）

| 调用 | 证据 |
|---|---|
| `Game.ReloadRecipes()` | 官方 `Scripts/Spawners/HolidayManager.lua` L34/L56 在节日切换时调用。 |
| `player.player:RequestTeleportToBase(20)` | 官方 `Scripts/Entities/Physics/NPCTeleportToBase.lua` L675（NPC 传送回基地，20 AmCoin 费）。 |
| `HolidayManager.GetActiveHoliday()` | 官方 `HolidayManager.lua`；见 `current-1.2.10-script-facts.md`。 |

## 高分候选（方法表邻域，0 运行时验证）

相邻字符串给出的参数名只是线索，不是官方签名。

| 候选 | 相邻参数提示（来自二进制字符串） | 邻近分数 |
|---|---|---|
| `SetTurnAnimationParams` | turnThresholdAngle, turnThresholdTime | 41 |
| `CheckBodyDamagePartFlags` | partID, materialID, bodyPartFlagsMask | 39 |
| `GetBodyDamageProfileID` | bodyDamageFileName, bodyDamagePartsFileName | 37 |
| `OverrideBodyDamageProfileID` | bodyDamageProfileID | 36 |
| `GetNextSearchSpot` | entityId, closenessToAgentWeight, closenessToTargetWeight, minDistanceFromAgent, [closenessToTargetCurrentPosWeight] | 36 |
| `CacheBodyDamageProfile` | （附近是 CacheActorClassResources / CacheEntityArchetype） | 27 |
| `GetPartWorldPos` | 紧邻 PlotSign 系表（GetPartEntityId / GetPartHierarchyParents / CanPackUp） | 14 |
| `GetActionableEntityId` / `GetActionableEntityPhysPartId` | userId 等；已在 1.12 官方补丁确认 | 27 |
| `GetEmote` / `GetStance` / `SetCaptureType` / `IsCaptured` / `GetModelIndex` / `SetModelIndex` / `IsFemale` | 已由 1.15 官方补丁确认 | 27 |

不要误当 API 的字符串：`EnableSpawners`、`SpawnFromSpawner`、`SetGlobalRtpcValue`、`PlayTriggerForEntity*`、
`RegisterPartId`、`CreatePart` 等虽然也抓到，但上下文是 C++ 日志/错误字符串（“... - Audio trigger not found”
之类），未必是 ScriptBind 方法，**没有列入候选**。

## 代码引用复核（2026-12-23，Capstone 扫 `.text`）

对 `.text` 做 64 位线性反汇编（skipdata），找 RIP-relative 引用到这些名字字符串的位置：

| 候选 | xref RVA（映象基址 0x180000000，所以 VA=0x180000000+） |
|---|---|
| `SetTurnAnimationParams` | 0x61378、0x9cae4、0x9caed |
| `CheckBodyDamagePartFlags` | 0x61a2b |
| `GetBodyDamageProfileID` | 0x61a96 |
| `OverrideBodyDamageProfileID` | 0x61afd |
| `CacheBodyDamageProfile` | 0x1c4f0d |
| `GetNextSearchSpot` | 0x4b625 |
| `GetPartWorldPos` | 0x6f89a6 |
| `ReloadRecipes` | 0x1c5308 |
| `SetCaptureType` | 0x699ec5 |
| `GetEmote` | 0x699f30 |
| `GetClanId` | 0x69a114、0x6f8bed |
| `GetActionableEntityId` | 0x69a22b |

这些 xref 位置的指令形态和已确认的旧方法（如 `GetClanId`、`GetEmote`、`SetCaptureType`）相同：
`lea rax, [rip+name字符串]` → 写栈上 descriptor 的 name 字段 → `call qword ptr [rax+0xa8]`（注册虚调用）等。
因此这 7 个新候选**很可能是真实脚本绑定**（不是日志字符串）；但“注册”不等于“已对 Lua 公开/客户端有”，
且参数提示仍只是从相邻字符串猜的，**必须在游戏里 type()/pcall 实测**。`RequestTeleportToBase` 没有 RIP xref，
但有官方 Lua 调用点，已单独确认；`Game.ReloadRecipes()` 既有 xref 又有官方 Lua 调用。

## 全量自动注册扫描（Capstone，2026-12-23）

在 `.text` 里找 `call qword ptr [rax+0xa8]`（1232 次）；对每次取前面的
`lea rdx,[rbp+…]` 后的第一条 `lea rax,[rip+…]` 作为注册的名字字符串。得到 **326 个唯一名**，
其中 **294 个与 1.11 索引重名**（说明扫描方法对）；32 个是新于旧索引的：

- 已在 1.12–1.17 官方补丁确认的：`GetActionableEntityId`, `GetActionableEntityPhysPartId`, `GetPartEntityId`,
  `GetEmote`, `GetModelIndex`, `IsFemale`, `IsCaptured`, `SetCaptureType`, `LocalizeString`,
  `GetItemClassInfo`, `GetItemDescription`, `GetItemMass`, `GetItemStackSize`, `GetItemDisplayName`, `GetItemVendorCost`。
- 本轮高分候选（见上）：`SetTurnAnimationParams`, `CheckBodyDamagePartFlags`, `GetBodyDamageProfileID`,
  `OverrideBodyDamageProfileID`, `GetNextSearchSpot`, `CacheBodyDamageProfile`, `GetPartWorldPos`。
- 另外：**`ServerHit`、`ServerExplosion`** 由官方 `Scripts/GameRules/SinglePlayer.lua` L257/L231/L460 的
  `g_gameRules.game:ServerExplosion(...)` / `self.game:ServerHit(...)` 调用点确认存在（旧 1.11 名单没有，参数串见 current 文档）；
  `HasArrived` 在官方 `Elevator.lua` 的 `self.scp:HasArrived()` 里出现（具体对象类型未验，待定）；
  `Create`, `Emit`, `Focus`, `Load`, `index` 大概率是解析误命中（通用名，不作为 API）。
- 扫描不完整：已知 `SetModelIndex`、`CheckEntityOpenable` 等没被这条模式抓到（还有其他注册写法的函数），
  所以“32 个新名”不是完整新 API 列表，只说明这份名单 + 已确认项有较强依据。

## 所属类（由相邻旧方法推断，未实测）

注册代码里的名字是连续的，按前后已知方法的命名空间可推断归属：

| 候选 | 邻近旧索引方法 → 推断类 |
|---|---|
| `SetTurnAnimationParams` / `CheckBodyDamagePartFlags` / `GetBodyDamageProfileID` / `OverrideBodyDamageProfileID` | `Actor::SetSpectatorMode`, `Actor::PlayAction`, `Actor::IsGod`, `Actor::StandUp` → **Actor** |
| `GetNextSearchSpot` | `GameAI::StartSearchModuleFor`, `GameAI::AddRange`, `GameAI::GetRangeState` → **GameAI** |
| `CacheBodyDamageProfile` | `Game::CacheActorClassResources`, `Game::CacheEntityArchetype`, `Game::LoadCheckpoint` → **Game** |
| `GetPartWorldPos` | `PlotSign::GetPartEntityId`（1.12 补丁确认属 PlotSign）, `PlotSign::GetPartHierarchyParents`, `PlotSign::CanPackUp` → **PlotSign** |
| `ServerHit` / `ServerExplosion` | 官方 `SinglePlayer.lua` 调 `g_gameRules.game:ServerHit/...ServerExplosion` → **GameRules/Game** |

其它模块同法扫描：`CryEntitySystem.dll`/`CryAISystem.dll` 的调用点命名模式未被本扫描器匹配（0 名字，不代表没有 API）；
`CryAction.dll` 新增名只有 `ApplyHolidayTransition`、`GetCurrentHoliday`（已由 HolidayManager 讨论确认）+ 假阳性 `value`；
`CryScriptSystem.dll` 得 2 名（`RegisterExplosionShape`、`tableSkyHighlightParams`）后者像参数串，均未列入。
**所以跨模块新 API 覆盖并不完整，别把扫描缺席当不存在。**

## 1.2.10 已有、旧索引明确没列的（部分在 1.12–1.17 补丁确认）

`CheckEntityOpenable`、`SetCaptureType`、`IsCaptured`、`SetModelIndex`、`GetModelIndex`、`IsFemale`、`GetEmote`、
`GetStance`、`GetItemClassInfo`、`GetItemDescription`、`GetItemMass`、`GetItemStackSize`、`GetItemDisplayName`、
`GetItemVendorCost`、`LocalizeString`、`SaveValue`、`RestoreValue`（见 `post-111-api-additions.md`）。
它们在 1.2.10 客户端二进制里能找到方法名字符串，但这同样只是“存在”，不代表对 Lua 可见；实际要 `type()`/实机验证。

## 怎么确认一个候选

1. 在当前 `Scripts.pak` 找官方调用点（先 `grep` 全 Lua / XML 有没有名字）。有官方调用 = 强证据；
2. 在客户端/服务端分别用:
   ```lua
   if entity and type(entity.MyCandidate) == "function" then ... end
   ```
   只打日志测试，不要改生产状态；
3. 用 `pcall` 调一两次合法参数，抓参数错误/返回值；不同版本分别复测；
4. 通过后才写进 `current-...` 或技能正文，别把候选当事实。

> 二进制核对脚本/参数提示可信度有限；上表是 2026-12-23 的探索记录，没有在游戏内运行过。
