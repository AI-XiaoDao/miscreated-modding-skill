# 正确性复核（2026-12-26）

本文件记录对这份 `miscreated-modding` Skill 公开候选做过的事实核对与修正。
结论：核心框架（官方扩展点、回调语义、样本行为、文件结构）与 Miscreated 1.2.10 原版包一致；
其余为社区/测试观察，已按证据强度标注，未声称已重新开服实跑。

## 一手证据（本次重新读取）

- Miscreated 1.2.10 客户端 `GameSDK/Scripts.pak`：3,316,927 B，
  SHA-256 `6604854EE23CE7E2549E85999F8D5A5FB899EB9C606BAB8735CF7F3AED17986C`，3,304 个 ZIP 条目；
  专用服同一文件哈希一致。`patchnotes.txt` 首行 `Update 1.2.10 07/28/26`。
- 从 ZIP 中逐文件扫描 `LoadScriptFolder`，得到 13 个 Mod 扩展入口，和 [SKILL.md](SKILL.md) 的表逐项一致
  （`mods`、`GameRules/ChatCommands`、`weather/mods`、`spawners/{aism,animal,asm,event,ism,part,rrai,skin,ssm,vsm}_mods`）。
- `Scripts/common.lua` 第 309 行定义 `RegisterCallback(obj, funcname, precb, postcb)`，
  第 324 行定义 `RegisterCallbackReturnAware`（postcb 负责 return ret）；
  `Scripts/main.lua` 第 30 行、`Scripts/common.lua` 第 344 行调用 `Script.LoadScriptFolder('scripts/mods', true, true)`。
  同时确认 `main.lua` 的注释写的是小写 `registerCallback`，实际函数定义是大写 —— 技能里的“大小写陷阱”有原始证据。
- `Scripts/Spawners/ism_mods/Sample_NewItem.lua:20` 注释要求调整 chance 后 “total 100% again”；
  `Scripts/Weather/mods/Sample_NewWeather.lua:24,26` 演示新增 Weather pattern 并从 ClearSky 扣减概率。
- 读实际条目确认 `Scripts/UI/UIBridge.lua` 3,405 B、`Scripts/mods/cef_uibridge_loader.lua` 905 B，
  和 [cef-ui-bridge-1.2.10.md](references/cef-ui-bridge-1.2.10.md) 的大小一致。
- 统计 `references/mis-scriptbinds.txt`：1,286 条方法行、45 个命名空间（Entity 293、AI 263、System 118…）。
  它是社区导出的 1.11 索引，不是 1.2.10 官方全量列表；本 skill 已这样标注。
  该文件与上游 `hendrikp/MisScriptBinds` 的 `Listing_ScriptBind.txt` 字节一致（SHA-256 `5DD6944D1815AC884421404CD6640B5DDAA0265FE2A7BF3BF1090CBA49CBB094`）；
  上游为 BSD-2-Clause，已随包附上 `references/mis-scriptbinds.LICENSE.txt`。
- 外部链接复查：52 个 URL（30 个非 YouTube 站点 + 1 个播放列表 + 21 个视频）中，
  30 个非 YouTube 站点全部 HTTP 200，22 个 YouTube 链接经 oEmbed 全部返回 200；
  唯一失效的旧 Google Drive 示例链接返回 404，已改为“原内容未取得”的说明。

## 本次修正

1. 原草稿把天气写成“只能调已有 `Weather.patterns` 权重”，与官方 `Sample_NewWeather.lua` 不符。
   已改为同时说明两种官方样本：调已有 pattern 的 probability；新增 pattern 后从 ClearSky 扣减保持合计 100%。
2. `ent.item` 子表、`scripts/mods` 按文件名字典序、Script timer 约 128s 三点已在正文明确为一次 1.2.x 测试观察，
   不当作引擎契约；timer 与 `ent.item` 的本地测试记录在私有技能的 `issues-learned.md` / `round43` 审计中。
3. 修掉“COOL/名称”误字，并将“上传后如何验证”改成可观察副作用，不依赖可能不上报的 A2S 名称更新。
4. `post-111-api-additions.md` 中失效的 Google Drive 旧 UI 样例链接已移除，不再诱导读者下载未知代码。
5. 增加本文件；相对链接检查 0 死链，文本内无账号/SteamID/内网地址/代理端口。

## 仍未复验的边界

- 本次没有重开游戏服务器或实机执行；`ent.item`、`SetTimer` 约 128s、`System.Log` 不稳定来自项目已有记录。
- 官方包事实以 1.2.10 为准；1.0.1.2043、1.2.5–1.2.9 的差异需另查原包或 `post-111-api-additions.md` 的线索。
- 二进制候选、社区旧指南与工具（2020–2022）只作线索；必须以 `type()` 探测和当前版本实机为准。
