# 官方 Modding 视频课程总表（Entrada Interactive，2019）

YouTube 官方频道 `@EntradaInteractive` 的 **“Miscreated Modding” 播放列表**，共 **21 集**：
<https://www.youtube.com/playlist?list=PLMCbP34P4_GO8fLHePTyWkcuODH4eglEC>
（社区指南 “Videos for reference by Entrada Interactive” 指向的同一列表）。
2026-12-23 经本地代理用 yt-dlp 抓取：全部频道 = Entrada Interactive；已取到英文自动字幕和章节。
这些是 2019-03-01 至 2019-04-08 的视频，**不是 1.2.x 的现行规范**，读法：概念/字段可参考，实机以当前版本核验。

- 视频的字幕和元数据来自公开播放列表；不随本包分发。
- 第一集已单独蒸馏：[official-first-mod-lunchbox.md](official-first-mod-lunchbox.md)
- 注意：自动字幕后有误识（人名、命令符号、`dot` 等）；下文对不确定的符号已标“字幕音译/待画面确认”。

## 全 21 集（时长 / 主题）

| # | 视频（YouTube id） | 时长 | 内容 |
|---|---|---|---|
| 1 | [First Mod - Lunchbox](https://www.youtube.com/watch?v=Ucqr21oA0WY) | 20:59 | 官方新物品全流程，官方 zip（详见单独文档） |
| 2 | [Using A Mod On A Dedicated Server](https://www.youtube.com/watch?v=_dG4FuvWQ1Q) | 3:15 | hosting.cfg `steam_ugc` / mods 文件夹 / 日志验证 |
| 3 | [Editor Download and Installation](https://www.youtube.com/watch?v=HMymZY0wU4o) | 5:54 | 用 CryEngine SDK 3.8.6 build 49 + 官方编辑器 DLL 拼出 Miscreated Editor |
| 4 | [Level Design 01 - Creating a Blank Level](https://www.youtube.com/watch?v=B2mX60yj-Sg) | 5:42 | 工程、打开编辑器、界面概览 |
| 5 | [Level Design 02 - Heightmap and Terrain](https://www.youtube.com/watch?v=v7QdWhdGojU) | 20:00 | 地形雕刻、图层绘制、程序层/遮罩 |
| 6 | [Level Design 03 - Vegetation Tools](https://www.youtube.com/watch?v=EvxTu5yRAqA) | 9:19 | 植被工具、树、交互植被 |
| 7 | [Level Design 04 - Water Volumes and Rivers](https://www.youtube.com/watch?v=1VVO38BnM_c) | 16:16 | 湖泊、河流、水体参数 |
| 8 | [Level Design 05 - Adding Objects and Prefabs](https://www.youtube.com/watch?v=TT98C39KdzM) | 33:31 | prefab、道路/路径、植被、spline、光照、decal |
| 9 | [Level Design 06 - Ambient Sounds](https://www.youtube.com/watch?v=MsGFhO514go) | 11:52 | 环境声区域、音频实体、与 volume 链接 |
| 10 | [Level Design 07 - Layers and Collaboration](https://www.youtube.com/watch?v=Q0qurnjDE4Q) | 14:11 | 图层协作、地形块导出、地形纹理管理 |
| 11 | [Level Design 08 - Generators](https://www.youtube.com/watch?v=spwXqyzQPJQ) | 10:43 | 布置/对齐灯、属性、发电机供电、flowgraph |
| 12 | [Level Design 09 - Hazard Zones - Game Volumes](https://www.youtube.com/watch?v=aiNuUHKuNbs) | 5:37 | Game volumes、危险参数、测试 |
| 13 | [Level Design 10 - Basebuilding Exclusion Zones](https://www.youtube.com/watch?v=BsIr_-_-hps) | 1:56 | 禁建区体积 |
| 14 | [Level Design 11 - Prefabs](https://www.youtube.com/watch?v=BYFSE6hFxig) | 32:29 | 预制体组装：内饰、供电、音频、雨遮罩、打包/分发 |
| 15 | [Level Design 12 - Spawners and AI](https://www.youtube.com/watch?v=XVDTG4vINyY) | 15:34 | 物品/载具刷新器、AI 刷新、导航网格生成 |
| 16 | [Level Design 13 - Player Spawners and Exporting](https://www.youtube.com/watch?v=aqDDLv-94ME) | 14:01 | 玩家出生点、地图边界、导出 |
| 17 | [Level Design 14 - Desert Map Template](https://www.youtube.com/watch?v=ex0XKWL525w) | 27:12 | 沙漠地图模板；官方 DesertBlankLevels.zip |
| 18 | [Level Design 15 - Creating Screenshots Using Trackview](https://www.youtube.com/watch?v=gQ0FrUN_Juc) | 38:35 | 相机、角色摆姿势、动画、光照、渲染导出 |
| 19 | [Simple Texture Editing](https://www.youtube.com/watch?v=HQ_n8qJimdc) | 21:26 | DDS 提取/拆分、Photoshop、材质新建、贴图应用、物品实现 |
| 20 | [Advanced Texture Editing](https://www.youtube.com/watch?v=HnXCW3mM5RE) | 47:48 | 未拆分 DDS、绿色通道、法线/平滑组、材质、物品/武器 CDF |
| 21 | [Using a New Map (As a Mod)](https://www.youtube.com/watch?v=mcE36aItavs) | 6:36 | 导出自定义地图作 Mod、AI 导航、XML、外层 pak、服务器 +map |

时长是元数据秒数四舍五入到分钟；章节来自公开视频的章节元数据。

## 关键集要点（已读字幕）

### #2 Using A Mod On A Dedicated Server（2019-03-05）

- 服务器是 Steam “工具”里的 **Miscreated dedicated server**；在服务器目录建/改 `hosting.cfg`，加一行
  `steam_ugc=<WorkshopItemID>`（视频里 Lunchbox 的 ID 来自 Workshop URL 末尾）。
- 启动服务器后它会在服务器目录生成 `mods/<workshopID>/`，里面出现 Workshop 内容（视频展示 lunchbox `.pak`）。服务器日志会出现 UGC download / install / path 行。
- 连服的客户端会收到 Mod 要求并下载相同 Workshop 内容。
- 后来的测试观察：首次下载 UGC 常发生在脚本初始化之后，**新 `scripts/mods` 可能需要第二次重启**才加载（见 SKILL 验证章）；别只信视频。

### #3 Editor Download and Installation（2019-03-01）

- 需要 3 样：Steam 上的 Miscreated 游戏；**CryEngine SDK 3.8.6 build 49**（官方说不能分发，要自己去网上找）；描述里的官方编辑器附件 `MiscreatedEditorFiles.zip`（自定义 DLL + 示例关卡；2021-03-30 更新过）。
- 新建一个 editor 根目录；从 CryEngine SDK 拷 `bin/`、`editor/`、`tools/` 和两个配置文件；从游戏目录拷 `Engine/`、`GameSDK/`、`Localization/`（数 GB）；
  把 `MiscreatedEditorFiles.zip` 覆盖进 editor 根目录（覆盖 DLL 是预期的）；删除 `bin` 里的 x86(32-bit) 文件夹。
- 运行 `bin/editor.exe`；打开示例关卡 `empty`。视频里有启动报错叫忽略（2019 年环境，不能当 2026 应忽略）；
  `Ctrl+G` 进入游戏模式；天气/夜晚/雪会让画面黑或白，属正常。编辑器用法去读 CryEngine 官方文档。
- `MiscreatedEditorFiles.zip` 已下载（2026-12-23，244,512,697 B，SHA-256 `3BACBA31...A20230`）并只读解包：含 `bin/win_x64/` 编辑器 DLL、`editor.cfg`、三个 sample levels（4x4/8x8/_Empty），**无 editor.exe/README**。编辑器未安装验证兼容 1.2.x。
- `DesertBlankLevels.zip`（181,990,491 B）与 `star-citizen-texture-converter-v1-3.zip`（16,268,929 B）HEAD 200，未下载。

### #21 Using a New Map (As a Mod)（2019-04-08）

- 编辑器里 **Export to Engine** 生成 level pak、terrain texture pack；如要 AI，生成并保存导航瓦片。
- 导航：在关卡里建自定义 shape，名字以 **`KytNavBounds`** 开头（视频口述 kyt nav bounds；1.2.10 的 `Kythera_Integration_CE.dll` 确有 `KytNavBounds`、`KytNavBounds.mesh` 字符串），覆盖允许 AI 行走的区域并设置高度；
  控制台 **`kyt_Generate`** 生成 nav mesh（Orca Island 要 20–25 分钟），然后 **`kyt_SaveTiles`** 保存瓦片。1.2.10 `Kythera_Integration_CE.dll` 的字符串已核实这些命令（控制台帮助：Generate the tile set / Save the tile set），同组还有 `kyt_Regenerate`、`kyt_LoadTiles`（Regenerate/Load the tile set）。
  编辑器外（server/client non-editor）是否允许 `kyt_Generate` 由 cvar `kyt_AllowGenerateInGameMode` 控制；`kyt_DrawNavMesh` 等调试 cvar 也存在。
- 官方说明勘误：视频示例的文件应放进 `GameSDK/Levels/_EmptyReal/`（作者当时放错位置）。结构：`GameSDK/Levels/<LevelName>/`，XML 文件名与关卡/文件夹名一致；
  需要 `<LevelName>.xml`、`filelist.xml`、nav mesh 文件。
- XML 的关键项 game rules 必须是 **`miscreated`**（视频说当时只有这一种可用）；写错会看起来在加载但卡住。
- **CryEngine 不能在 pak 里套 pak**：把 `level.pak`、terrain texture pack 解压，内容（除 `.pak` 容器自身）放进 `source/GameSDK/...`，再按 Lunchbox 教程把整个 `source/GameSDK` 打包成外层 `.pak`。
- 上传 Workshop 后，在服务器启动命令行用 `+map <LevelName>`（原来应为 `+map islands`）加载自定义地图。导航区域/网格让 AI 可在图中寻路。

## Texture 两集（#19/#20）怎么用

- #19 适合“改已有物品贴图”：用 Star Citizen Texture Converter 等把 CryEngine 的 `_dds` 拆回可编辑贴图；Photoshop 改 diffuse；用 CryEngine 的 Material Editor 新建/改材质，再把 diffuse/normal/spec 贴回去，最后用现有 XML/CDF 挂上新材质。
- #20 是更深的法线/平滑组/CDF 流程。大部分工具是第三方（HxD、Noesis、HoloXPLOR、UV2Smooth），官方视频只是演示，不代表这些工具仍可下载/兼容。
- 只做服务端玩法/Lua Mod 时可以跳过这两集；要做新模型外观再看。

## 官方描述里的外部资料

- CryEngine 文档（各集描述里点名）：WaterVolumes、River Tool、Vegetation Creation、Prefabs、Brushes、Road Tool、Ambient Sounds、Layers、Terrain Import/Export、Modifying/Painting Terrain 等；均在 `docs.cryengine.com/display/SDKDOC2/...`。
- **视频早于 1.2.x**：官方后续是否还用这套编辑器工作流未验证；新版的 UI 迁移 CEF、UI Modding 仍 Planned（见 1.2.9 官网补丁页）。
