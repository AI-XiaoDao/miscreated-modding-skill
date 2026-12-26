# MisExtender（社区外部命令桥，2026-03 活跃）

仓库：<https://github.com/SvalTek/MisExtender>（不是 Entrada 官方；`license=None`，仓库无 LICENSE 文件 → 再分发前问作者）。
2026-12-23 经本地代理读源码树/文档。最后提交 2026-03-23，0 release / 0 tag，只有 main 分支；**本 skill 没有在游戏服上运行验证过**。

## 干什么

让 Miscreated 服务器 Lua 调用**在游戏外运行的 Deno 命令逻辑**（HTTP API、自动化、npm 包等），结果再回 Lua。
用 Windows 命名管道 IPC（NDJSON）：

- Lua → Deno：`\\.\pipe\MisExtenderServerPipe`
- Deno → Lua：`\\.\pipe\MisExtenderClientPipe`
- Envelope `{ kind, data, meta }`；app correlation id 是 `data.id`。内部 `__poll` / `meta.internal` 不要用于业务。
- `maxFrameBytes` 默认 4096，超过自动分片（multipart）；对业务 handler 透明。

## Lua 侧（文档 `docs/lua-client.md`）

```lua
local MisExtenderLib = require("MisExtender")
_G.MisExtender = MisExtenderLib.IpcClient()   -- 构造后可传 defaultTimeoutSeconds=30 等选项

-- 注册按 kind 的 handler；payload 是 tuple：{ id, data }
_G.MisExtender:On("discord_help", function(payload)
    local id, data = unpack(payload)
end)

local id = _G.MisExtender:SendRequest("ping", { from = "modA" }, { timeoutSeconds = 15 })

function OnUpdate()                          -- 必须泵！否则收发不工作
    _G.MisExtender:Update(os.clock(), {
        maxInboundMessages = 8, maxOutboundMessages = 8, pollInboundWhenIdle = true,
    })
end
```

- 生命周期/传输钩子：`OnConnect` / `OnDisconnect` / `OnError` / `OnMessageSent` / `OnMessageReceived`（raw envelope）；
  业务回调才用 `On(kind, handler)`。
- 错误码：`BAD_ENVELOPE`、`UNKNOWN_COMMAND`、`COMMAND_ERROR`、`INTERNAL_ERROR`、`TIMEOUT_CLIENT_SIDE`。
- 文档中的 Lua E2E 用的是普通 Lua 子进程；未说明和 Miscreated Lua 5.1 的具体集成方式，必须自己接 OnUpdate/定时器并实测。

## Deno 服务侧（文档 `docs/deno-server.md`、源码 `src/`）

- 命令类导出 default class：`name = "ping"`（=`kind`），必须 `execute(ctx)`；可选 `init/beforeExecute/onSuccess/onError/afterExecute/dispose`。
  `ctx` 有 `requestId`、`kind`、`data`、`emit(kind, data, requestId?)`。
- 示例命令 `commands/ping.command.ts`：`emit("server_notice", {...})` 并返回 `{ message: "pong", requestId, payload }`。
- 运行（repo `deno.json`）：`deno task dev` / `deno test -A` / `deno task build`；`build` = `deno compile -A --output MisExtender.exe main.ts`。
- README 明说 Deno 命令可用 web imports / npm packages；`-A` = 全权限。**执行不可信命令 = 把服务器权限交出去**；只在自写/信任的命令上用。
- 没有 release 二进制，需要本机装 Deno 才能 build；是否与 1.2.10 / Windows Server 兼容未验。
- 对 Lua 端其它潜在限制：命名管道安全性、超时/重试、流量限速、错误时回退，都需 Mod 自己处理（文档没提供）。

## 何时考虑它

需要外部 HTTP API、持久化到外部服务、Deno/npm 生态的富逻辑，且不想把复杂度塞进游戏 Lua 时，可作为**实验性/社区**方案。
普通物品/规则/聊天 Mod 不需要这层，照常用 `scripts/mods` + Lua + 文件 IO 即可。
