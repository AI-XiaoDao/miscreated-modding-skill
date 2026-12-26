# 官方 First Mod 教程（Terry Evans / Entrada）蒸馏

**这是目前找到的最接近“官方 Mod 技能书”的材料**：Entrada Interactive 官方 YouTube
视频 + 官方示例压缩包，不是成文手册。

- 视频：<https://www.youtube.com/watch?v=Ucqr21oA0WY> — “Miscreated: First Mod - Lunchbox”
  - oEmbed 核验：**author_name = Entrada Interactive**（@EntradaInteractive）
  - 页面元数据：uploadDate `2019-03-04T13:15:53-08:00`，时长 1259 秒（~21 分钟）
  - 主讲人（字幕开头）：**Terry Evans from Entrada Interactive**
- 官方附件：<https://miscreatedgame.com/shots/files/lunchbox.zip>（2026-12-23 经本地代理下载成功，8,496,138 字节，31 个条目）
- 视频说明原文要点：
  - **勘误**：视频约 12:00 处把 `LSLunchbox` 加进 spawner 时写成了 `{ category = "LSLunchbox", ... }`，**应该是 `{ class = "LSLunchbox", ... }`**（description 明说：“There is a mistake in the video...”）。
  - 下载：上面的 lunchbox.zip。
- 字幕来自公开视频的自动字幕（清洗版去重、保留时间戳）；不随本包分发。

## 官方 zip 里实际有什么（已解包核对）

```
lunchbox/
  mod.vdf                    # appid 299740; contentfolder -> paks; publishedfileid 空
  mod_create.bat             # 调用 SteamCMD +workshop_build_item 的模板（占位用户名/密码）
  images/                    # Steam Workshop 预览图: 48/512/1280x720
  paks/                      # 空，放打包好的 .pak
  source/GameSDK/
    Libs/UI/Inventory/item_images/LSLunchbox_48.png
    Objects/LordSnave/LSLunchbox/{lunch_box.cgf, lunch_box_grey.mtl, *_diff/_ddna/_spec.dds, branding_diff.dds}
    Scripts/Entities/Items/XML/LordSnave/LSLunchbox.xml
    Scripts/Spawners/          # 空！ItemSpawnerManager.lua 要自己从游戏 Scripts.pak 复制后改
```

- **zip 里没有** `ItemSpawnerManager.lua`、没有生成的 `.pak`（要自己按 `GameSDK\...` 结构打 zip 再改名 `.pak`）。
- 目录里 `LordSnave` 是官方示例作者的个人子目录；视频强调**新物品放自己的目录**（哪怕通常同类型放 `Consumables`），避免和别人的 Mod 撞路径。
- 新增物品要点（官方 XML 实证）：
  - `<item name="LSLunchbox" class="Consumable" category="any">`；物品名/class 必须与 spawner 里 `class` 字符串完全一致（大小写）。
  - `<params>`：`selectable=0`（不能拿在手里）、`mass=1.0`、`display_name`、`description`；
  - `<geometry><thirdperson name="Objects/LordSnave/LSLunchbox/lunch_box.cgf"/></geometry>`：模型路径大小写/相对路径要对；
  - `<consumable>`：`consumePartial=1`、`foodAmount=400`、`drinkAmount=150`、`soundConsumed=Play_food_soft_eat`；
  - `<storage><locations><location category="any"/></locations></storage>`：可放任何库存槽。
  - 官方视频里说：旧的/其它物品 XML 是学习字段的最好例子（`Scripts/Entities/Items/XML/**` 下有很多例子），他没逐项解释所有字段。

## 官方视频的流程（2019 年时点）

1. 装 SteamCMD，建好工作目录；解压 lunchbox.zip 到单独的 Mod 目录。
2. 改 `mod.vdf`：`appid=299740`、`contentfolder` 指向上传目录（zip 中指向 `paks/`，内含打包好的 `.pak`）、`publishedfileid` 先留空；第一次上传后 Steam 会把新 ID 写回。`visibility` 可选。
   - zip 的 `mod.vdf` 没有 `previewfile` 字段；视频是上传后在 Workshop 页面手工补 1280x720 图（现代 VDF 可写 `previewfile`，别混）。
3. 资源全部放在 `source/GameSDK/...`：物品图标在 `Libs/UI/Inventory/item_images/`，模型/材质在 `Objects/`，物品 XML 在 `Scripts/Entities/Items/XML/<作者目录>/`。
4. 加进 spawner：从游戏 `Scripts.pak` 复制 `Scripts/Spawners/ItemSpawnerManager.lua` 到相同 `GameSDK/Scripts/Spawners/` 路径，找 `RandomFood` 的 category，复制一条条目改成 `{ class = "LSLunchbox", percent = 20 }`，并把原条目的 percent 减 20（**同类 percent 合计必须 100**）。视频这里的口述把 `class` 说成 `category`，以 description 勘误为准。
5. 把 `source/GameSDK` 按原结构打 zip（顶层必须是 `GameSDK/`），扩展名改 `.pak`，放进 `paks/`。
6. 运行 `mod_create.bat`（或手动 `steamcmd.exe +login ... +workshop_build_item <vdf> +quit`）上传，Steam Guard 会把验证码发到手机；上传完 `publishedfileid` 被写回，Workshop 页面 URL 里那个数字就是 Content/Workshop ID。
7. `hosting.cfg` 写 `steam_ugc=<ID>`（视频说 1.0.2 加的这行）；服务器启动会下载安装该 Mod，连服的客户端也会自动装。

## 用它的注意事项（2026 复核）

- **这是 2019-03-04 的教程**，做法是“整文件覆盖 `ItemSpawnerManager.lua`”。本 skill 的现行规则是优先走官方增量入口（如 `Scripts/Spawners/ism_mods/<name>.lua` 里改 `ItemSpawnerManager.itemCategories`），**不要无脑整文件覆盖**；旧教程里的方法仅用于理解文件结构/字段基线。
- 视频里说 `contentfolder` 指向 `paks`、里面放 `.pak`：与后来社区指南的 staging 结构可能不同；上传前用 SteamCMD 实际输出核验。
- 旧 `mod_create.bat` 里是明文账号/密码占位模板；不要照抄、不要写进仓库。Steam 密码/令牌也不落盘。
- 旧 `steam_ugc` 写法和 `Scripts.pak` 修改存在版本差异；1.2.x 请按正式流程（signature 检查不会挡玩家 mod pak、但改原版 Scripts.pak 可能被完整性检查挡）。
- 官方视频结尾明说：物品文件怎么改、其他武器/新物品问题，去官方 Discord 问；他们会继续出更多视频。也侧面印证官方文档靠视频 + Discord 置顶 + 社区。
