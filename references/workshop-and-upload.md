# Workshop 打包、上传与专用服加载

适用范围：Miscreated 1.0.1.2043 / 1.2.x 的自托管专用服与 Steam Workshop Mod。
本文是**社区工作流摘要**；上传行为与日志字符串来自社区指南/一次 1.2.x 测试，未在每台服务器复验。
原版 API 事实另见 [current-1.2.10-script-facts.md](current-1.2.10-script-facts.md)。

## 1. `.pak` 结构

- Miscreated Mod 用 `.pak`（ZIP）分发；包内根目录必须从 `GameSDK/` 开始。
  例：`GameSDK/Scripts/mods/example.lua`、`GameSDK/Scripts/GameRules/ChatCommands/example.lua`。
- 不要只把单个 Lua 文件平铺在 ZIP 根目录，也不要漏掉大小写或子目录。
- 原版 `Scripts.pak` 的条目不以 `GameSDK/` 开头，不要把它当 Workshop `.pak` 的结构。
- 修改原版 XML 时复制原相对路径覆盖；新增物品要同时检查 XML、模型/贴图与图标引用。
  详细旧版字段示例见 [community-mismodding.md](community-mismodding.md) 和官方示例包。
- 优先小范围扩展（`scripts/mods` 与 `*_mods`）；整文件覆盖 `ItemSpawnerManager.lua` 等大脚本容易在更新后失效。

## 2. 加载与重启顺序（1.2.x 观察）

1. 服务器启动时从 Workshop 下载 `hosting.cfg` 中 `steam_ugc=` 的 UGC。
   日志先出现 `Processing UGC contentId`，随后为 `Installed UGC contentId path: ...\steamapps\workshop\content\299740\<id>`。
2. 首次下载常发生在 `Script System Initialization` 之后；**新下载的 `Scripts/mods` 通常要再重启一次**才可靠加载。
3. 检查 UGC 安装日志中的大小/路径与目标版本一致，不要只看“上传成功”。
4. 以游戏内实际行为或外部可观察的副作用验证；不要只看 `System.Log` 是否出现在 server.log。

如果只改了客户端显示，要重新进服/重启客户端以确认 Steam 下载了新版 UGC。

## 3. `mod.vdf` 示例

```vdf
"workshopitem" {
  "appid" "299740"
  "contentfolder" "C:\\path\\to\\upload"
  "previewfile" "C:\\path\\to\\preview.jpg"
  "visibility" "0"
  "title" "Example Mod"
  "description" "Describe what it does and its requirements."
  "changenote" "Initial release"
  "publishedfileid" ""
}
```

- `contentfolder` 指向包含 `GameSDK/` 等内容的已打包目录（按你使用的工具说明填写）。
- 首次上传 `publishedfileid` 留空；成功后会得到 PublishedFileID。更新时填同一个 ID。
- 保存成功的 ID 到本地状态文件，下一次更新直接复用；不要把 ID 写错造成新物品。
- `visibility` 数值语义以 Steam Workshop 当前页面/文档为准。社区指南提醒目标服务器需能看到物品（Public 或 Unlisted）。
- 不要向公开仓库提交预览图/描述里的私密信息（服务器地址、账号等）。

## 4. SteamCMD 上传

通用形式：

```text
steamcmd.exe +login <account> +workshop_build_item "<absolute path>\mod.vdf" +quit
```

- **凭据不落盘**：本 skill/仓库/脚本文档都不要写 Steam 密码、Steam Guard 验证码或 token。
  使用交互式 SteamCMD 登录、已授权的本地登录态或受保护的输入方式。
- 常见日志：首次创建会含 `Create new workshop item`（带 PublishFileID）；更新有 `Preparing update` / `Success`。
  成功以最终结果和 PublishedFileID 为准。
- 开启手机令牌的账号日志可能同时出现 `Steam Guard mobile authenticator` 字样；若后续仍 `Success` 不算失败。
- 偶发超时可重试一次，不要无限重试或并发上传同一物品。
- 社区工具（未经本包审计）：[4iY/MisModPacker](https://github.com/4iY/MisModPacker) 打包；
  [MisModding/MisModPublisher](https://github.com/MisModding/MisModPublisher) 是社区指南推荐的发布工具。
  先看仓库文档、许可与 release；不要盲信第三方二进制。

## 5. 专用服 `hosting.cfg`

```text
steam_ugc=<id1>,<id2>
```

- 逗号分隔，不写多余空格；服务器需要能访问 Steam Workshop 内容。
- 修改配置后必须重启/重新部署才会生效；改配置后先确认文件确实保存。
- 1.2.10 的原版扩展入口里没有“热重载所有 Mod”的通用承诺；物品 XML、新增物品、地图、端口、玩家上限都应视为启动加载。
- 不要随意覆盖原版 `Scripts.pak` 来当最终方案；保留原版 `Scripts.pak.original` 以便回滚。
- `hosting.cfg` 里与服务器规则有关的 cvar 以当前官方/版本说明为准；未知项不要猜。

## 6. 验收清单

1. 本地包 hash 与服务端日志中下载后的大小/hash（若可读）一致。
2. 日志确实出现该 UGC 的安装；重启后出现预期的脚本副作用或游戏内行为变化。
3. 新指挥/管理命令：未授权玩家无效，授权玩家有效；权限只在服务端判定。
4. 新增/修改物品：游戏内可生成/获得，属性正确，无 missing icon 警告或已修复。
5. 刷怪概率：相关 category 的 `percent` 合计为 100；实战/测试场景能按目的生成。
6. 天气：概率变化只有预期效果，关闭/卸载后恢复。
7. 玩家客户端与专用服都能顺畅进入；没有因依赖缺失被踢。
8. 记录：日期、版本、包 ID、日志摘录、可回放步骤、失败与回退结果。

## 7. 回滚

- 停止/回退前先备份当前 `hosting.cfg`、UGC ID 列表和启用配置。
- 恢复上一个已知可工作的 `steam_ugc` 配置或从列表移除新 ID，重启并确认旧功能恢复。
- 若临时改过原版脚本：用原版备份覆盖并用原版安装校验修复；不要长期保留未验证的手术式修改。
- 回滚后确认 UGC 仍可下载、服务器回到可玩状态，再继续定位问题。
