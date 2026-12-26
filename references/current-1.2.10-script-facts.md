# Miscreated 1.2.10 的 Scripts.pak 实测事实（2026-12-23 提取）

一份 Miscreated 1.2.10 安装的 `patchnotes.txt` 顶部是 **Update 1.2.10 07/28/26**。
客户端与服务端 `GameSDK\Scripts.pak` 相同：**3,316,927 B，SHA-256 `6604854EE23CE7E2549E85999F8D5A5FB899EB9C606BAB8735CF7F3AED17986C`，3304 个 zip 条目**；
里面有 `HolidayManager.lua` 等 1.2.x 新内容。**不要因为哈希/大小在本 skill 旧段落被标成 1.0.1.2043 就以为还是 2019 脚本**——以当前正文和版本号为准。

以下事实来自对原版 `Scripts.pak` 的逐文件扫描；官方脚本原文不随本包再分发。

## 1.2.10 `LoadScriptFolder` 的全部 Mod 入口（逐文件扫描所得）

| 扩展目录（scripts/ 下） | 调用文件 |
|---|---|
| `mods` | `main.lua`, `common.lua` |
| `GameRules/ChatCommands` | `Miscreated.lua`（BattleRoyale.lua 也调用） |
| `spawners/aism_mods` | AISpawnerManager.lua |
| `spawners/animal_mods` | AnimalSpawnerManager.lua |
| `spawners/asm_mods` | ActionableWorldManager.lua |
| `spawners/event_mods` | CrashSpawnerManager.lua |
| `spawners/ism_mods` | ItemSpawnerManager.lua |
| `spawners/part_mods` | PartSpawnerManager.lua |
| `spawners/rrai_mods` | AIRoundRobinManager.lua **（旧清单漏了这个）** |
| `spawners/skin_mods` | SkinSpawner.lua |
| `spawners/ssm_mods` | StructureSpawnerManager.lua |
| `spawners/vsm_mods` | VehicleSpawnerManager.lua |
| `weather/mods` | weather.lua、weather_canyonlands.lua |

路径大小写在 Windows 不敏感、Linux 敏感：按官方原大小写放（`Scripts/` 与 `scripts/` 官方脚本里两种都出现，跟具体 LoadScriptFolder 字符串走）。

## HolidayManager（1.2.10 新增，1.2.9 官网补丁提过）

文件：`Scripts/Spawners/HolidayManager.lua`、`holiday_config.lua`；`Miscreated.Server:OnInit()` 里调用 `HolidayManager.StartPolling()`。

- **真实入口是 `HolidayManager.GetActiveHoliday()`**（返回 `"christmas"` / `"halloween"` / `"easter"` / nil）。
  它内部：`if not g_HolidayManager then return nil end; return g_HolidayManager.GetCurrentHoliday()`。
  1.2.9 补丁页写 “scripts can call GetActiveHoliday()” 但 1.2.10 的 Lua 里**没有裸全局 `GetActiveHoliday`**；别裸调。
  二进制核对：`CryAction.dll`（client 与 server 都有）含 `GetCurrentHoliday`、`ApplyHolidayTransition`、`HolidayManager` 字符串；
  全 DLL 扫描 **没有 `GetActiveHoliday`** → 它只是 Lua 包装名。
- `HolidayManager.IsHolidayActive(name)`；日期窗口在 `holiday_config.lua`（xmas 12/15–1/5、halloween 10/15–11/2、Easter 用公历算法 + window_before/after）。`holiday_override` 是 TESTING ONLY。
- 轮询：`Script.SetTimerForFunction(300000, "HolidayManager._CheckTransition", HolidayManager._checkEntity)`，每 5 分钟。
  切换时执行 `g_HolidayManager.ApplyHolidayTransition(current or "")`、`Game.ReloadRecipes()`、`ISM.Reload()`、`Script.ReloadScript("Scripts/Spawners/PartSpawnerManager.lua")`。
注意：测试环境曾观察到 Script timer 不是标称精度（见 SKILL），不要假设正好 5 分钟。
- `HolidayManager.BuildClasses(base_items, holiday_defs)`：`classes` 类型（pick-one 权重）把基础上项按比例缩到 `base_total/(base_total+holiday_total)`，再 append 节日项。
  `BuildGroup`：`group` 类型（每项独立 roll）不缩放，直接 append 节日项。
- PartSpawnerManager.lua 已经用它：`classes = HolidayManager.BuildClasses({...base...}, { christmas = { add = { { class="christmas_tree", percent=11 } } } })`；文件尾加载 `scripts/spawners/part_mods`。
- 新 Mod 想兼容节日，要在自己的 spawner 脚本里先 `HolidayManager.GetActiveHoliday()` 再改权重，不要改官方 `HolidayManager.lua`/主刷表。

## 1.2.10 官方 Sample 里新增/容易漏的

- **`Scripts/Spawners/vsm_mods/Sample_NewVehicle.lua`**（整段被块注释，需要取消注释）：
  ```lua
  local newVehicle = { class = "placeholder1", contents = "RandomF100TruckContents" }
  local categoryToAdjust = FindInTable(VehicleSpawnerManager.vehicleCategories, "category", "dune_buggy")
  local oldCount = #categoryToAdjust.classes
  table.insert(categoryToAdjust.classes, newVehicle)
  local newCount = #categoryToAdjust.classes
  categoryToAdjust.initialMinVehicles = math.ceil(categoryToAdjust.initialMinVehicles * (newCount / oldCount))
  ```
  注释说目前 Mod **只能复用/替换已有 vehicle class**（placeholder1-12；**1.17 又加到 13-24**），不能自造全新名字；并要用 `initialMinVehicles` 比例调整避免加项变稀。
- `ism_mods/Sample_NewItem.lua`、`weather/mods/Sample_NewWeather.lua` 不变（新天气要插入后把原 ClearSky 的 probability 减去新项，合计 100）。
- `Sample_httpserver.lua`：http 端口 = startserver 后 +4；**最多 16 个连接，与 XMLRPC 共享**；只应经中转服务给用户用，别直暴露。
- 旧 skill 里列的其他扩展点仍在：`asm_mods` 等（见上表）；本次新增 `rrai_mods`。
- 新文件 `Scripts/GameRules/ChatCommands/examples.lua` 是官方聊天命令样例（须复制到自己 lua 文件再上传，不要直接改官方包）。

## 当前官方补丁里与 Mod 有关的注意项（1.2.10 patchnotes.txt）

- “Player-installed mods remain exempt, since mod paks are not signed”（pak 签名检查不拦 mod）；
- UI Modding 仍 **Planned**（CEF 迁移不等于已开放 UI Mod）；
- `HolidayManager`/`GetActiveHoliday` 见上；
- **还有 API 增量**来自 1.12–1.17 官方更新帖，见 `post-111-api-additions.md`。
- 1.2.10 的 CEF↔Lua 桥 `Scripts/UI/UIBridge.lua` + `Scripts/mods/cef_uibridge_loader.lua`（只有 Demo endpoints、UI Modding 仍 Planned、推流性能警告）见 [cef-ui-bridge-1.2.10.md](cef-ui-bridge-1.2.10.md)。

## 与 1.2.5 快照的差异（Spafbi/mis-information，2026-12-23 对比）

[Spafbi/mis-information](https://github.com/Spafbi/mis-information)（MIT）把每个官方版本的 Lua/XML 抽出来做 git 快照；
最新 commit `2026-06-10 Update v1.2.5`。下载 main 快照（23,127,765 B，SHA-256 `86B44D2ABEC104B6B21B65AEF7917352C35BDD65025630398BC8DB5464EB67C2`），和 1.2.10 `Scripts.pak` 抽取内容做
**逐文件字节比较（去 BOM、统一 LF）**：

- `Scripts/**/*.lua`：旧 365 → 新 367；**新增仅 2 个：`Scripts/UI/UIBridge.lua`、`Scripts/mods/cef_uibridge_loader.lua`**；变更 0，删除 0。
- `Scripts/**/*.lua|*.xml`：旧 3114 → 新 3117；新增仅上述 2 个 + `Scripts/Entities/Items/XML/Consumables/Cooking/Deer Stew.xml`（名字带空格，和已有 `DeerStew.xml` 不同：更轻/较低食物，`mass=1.0`、foodAmount=100、staminaAmount=100；疑似新内容/测试项）。**现有 Lua/XML 内容零变更**。
- HolidayManager / holiday_config 在 1.2.5 快照里已有（1.2.5 中 `HolidayManager.lua` 4871 B）。所以 1.2.5→1.2.10 的 Lua 侧最大新增就是 **UIBridge + loader**（另外 1.2.10 改了二进制，例如 pak signature、CEF 147）。
- 注意：该仓库是社区快照（版本标题 v1.2.5），不是官方发布的 1.2.10 列表；1.2.10 包是实际对比基线。仓库 README 的提取脚本是 `python3 ./mis-info-extractor.py -d <Miscreated路径>`，用于自己重做 diff。

## 旧 1.11 索引没列、但官方 1.2.10 Lua 自己在调用的（可确认存在）

- `Game.ReloadRecipes()` — `Scripts/Spawners/HolidayManager.lua` L34/L56。
- `player.player:RequestTeleportToBase(20)` — `Scripts/Entities/Physics/NPCTeleportToBase.lua` L675（NPC 回基地，20 AmCoin）。
- `Game.ReloadRecipes()`、`ServerHit(...)`、`ServerExplosion(...)` 也见于官方 1.2.10 Lua：
  `Scripts/GameRules/SinglePlayer.lua` L231/L460 调 `g_gameRules.game:ServerExplosion(shooterId, weaponId, damage, pos, dir, radius, angle, pressure, holesize, effect, effectScale, explosionType, minRadius, minPhysRadius, physRadius, soundRadius)`；
  L257 调 `self.game:ServerHit(targetId, shooterId, weaponId, dmg, radius, materialId, partId, typeId, pos, dir, normal)`；
  L382/L460 也有 `ServerExplosion(NULL_ENTITY, ...)`。
- 另外 `HolidayManager.GetActiveHoliday()` / `IsHolidayActive(name)` 是 Lua 工具函数，不是 ScriptBind。
- 二进制候选（未验证）见 [binary-derived-api-candidates-1.2.10.md](binary-derived-api-candidates-1.2.10.md)：高分名字如 SetTurnAnimationParams、CheckBodyDamagePartFlags、GetBodyDamageProfileID、GetNextSearchSpot、GetPartWorldPos 等，**别当已确认 API**。
