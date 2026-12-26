# 1.2.10 官方脚本里的 CEF ↔ Lua 桥（只读观察，不是已公开的 UI Mod API）

来源：1.2.10 `Scripts.pak` 内的 `Scripts/UI/UIBridge.lua`（3405 B）与
`Scripts/mods/cef_uibridge_loader.lua`（905 B）；从玩家自有的游戏安装中读取，不随本包分发。

1.2.10 / 1.2.9 官网补丁仍写 **UI Modding (Planned)**。以下代码是官方包内确实存在的东西，
但不代表官方承诺了公开稳定的 UI Mod 开发接口；要试先自己测试、准备回滚。

## 调用链

```
HTML page → window.game.call("Table.Method", payload)
  → C++ CEFScriptBridge
  → UIBridge.Dispatch(browserSlot, method, payload)
  → API 白名单里的 handler
  → handler return ok, resultTable  → C++ 转回 JSON → 页面 Promise
```

- `Scripts/UI/UIBridge.lua` 注释称 payload 是 **native Lua table**（C++ 用 rapidjson 把 JSON↔table 互转），**不需要 JSON 库**。
- `Dispatch` 把 method 的 `.` 换成 `_` 后在**局部 API 表**里查（例 `Demo.GetState` → `API.Demo_GetState`）。
  API 表不外露；官方文件里没看到注册新 endpoint 的函数。
- `Dispatch` 对未知方法回 `{ ok=false, result={ error="unknown method ..." } }`；handler 用 pcall 包，出错回 `ok=false`。
- 保留探针 `__ping`（页面 `game.ready()`）回 `{ok=true,result={ready=true}}`；页面报 "UIBridge not loaded" 即 UIBridge 还没跑。

## 现有 whitelist 端点（全部是演示）

| API key | 行为 |
|---|---|
| `UIBridge.Demo_GetState(browserSlot, p)` | 返回 `true, { message="Hello from Lua (UIBridge)", time=_time, slot=browserSlot, echo=p }` |
| `UIBridge.Demo_SysInfo(browserSlot, p)` | 返回 `true, { multiplayer=System.IsMultiplayer() and true or false }`（有 exists 检查） |
| `UIBridge.Demo_Ping(browserSlot, p)` | `CEF.Emit("demo.ping", { when=_time, note="pong from Lua" })`，返回 `true,{sent=true}` |

## 加载器

`Scripts/mods/cef_uibridge_loader.lua` 在 `scripts/mods`（由 main.lua 的 `LoadScriptFolder` 每局无条件扫描）里执行
`Script.ReloadScript("Scripts/UI/UIBridge.lua")`。注释解释：原引擎只在 UGC “all mods installed” 分支里加载 UIBridge
（Game.cpp:4725），vanilla/无 mod 会话没有 UIBridge → 所有 `game.call` 报 "UIBridge not loaded"；这个 loader 保证 UI 桥在。

## 安全/性能警告（源码注释原话意译）

- "SECURITY: only methods present in the API table below are reachable from HTML. Never expose a \"call any global\" primitive —
  that would hand the page the full ScriptBind surface. Validate/clamp payload fields before calling gameplay."
  → 自己加 handler 时，把参数白名单/夹紧，绝不要把任意全局函数暴露给页面。
- "a sustained high-frequency Game→CEF push (e.g. CEF.Emit every second) wedges the OSR render process in this CEF 147 build
  (known invoke-callback IPC-pump issue) ... Push on-change / on-demand instead, like the engine HUD does."
  → 推送按需/变化时推；持续每秒 `CEF.Emit` 可能卡死该 build 的 CEF OSR。

## 用于 Mod 的边界

- CEF/页面 → 仅客户端展示层：**不可信**，不能拿 UI 的 `game.call` 当服务器授权；能影响玩法的决定放服务端。
- 若要做自己的 UI endpoint：需要覆写 `UIBridge.Dispatch`/维护你的 whitelist 或在 UI 页里加载自己的 CEF 页面（此 build 的页面/资产加载机制未在 UI Modding 文档公开），
  属于未验证的实验路线；升版可能失效。先确认 server/client 是否加载到 UIBridge、以及仅客户端可用的限制。
- 普通 server Mod 不需要碰 CEF；旧 `UIAction` Scaleform 路径与本桥是两套东西，别混。
