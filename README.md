# 会话聊天桥（Session chat bridge）

DSH Host 工具插件，包名 `@xie/session-chat-bridge`，bundle/ID `dsh-plugin-session-chat-bridge`，无 Web UI。让当前会话通过工具向**同一 DSH 进程/profile 内**的另一个已存在 Session 派发任务；采用请求-响应状态机，不阻塞等待同步回复，目标 `turn/end` 自动向发送方回传完成回执并清除 pending。

## 工具

- `chat_with_target_session`：向目标会话派发任务，立即返回 `{accepted:true, state:'pending', requestId}`，不同步等待回复。目标 turn 结束时自动回传 `[session-chat-bridge receipt]` 并解除 pending。
  - `message`（必填）：完整任务说明（范围/约束/交付物/完成标准）。
  - `sessionId`（可选）：目标 session id，覆盖插件配置。
  - `deliveryMode`（`queue` | `steer`，默认 `queue`）：`queue` 追加 inbox；`steer` 插话到最近一步，仅用于真正紧急的变更。
  - `asUser`（默认 false）：默认以子代理形式 relay（`source.kind='agent-message'`，带 `senderSessionId` 与 `bridgeRequestId`），目标需 live；设为 true 才以普通 USER 消息投递（可唤醒冷会话）且必须先经 DSH `approval.request` 授权。
  - `supersede`（默认 false）：显式用新指令替换在途 pending。
  - `cancelRequest`（可选 requestId）：取消一个在途请求并发送 cancelled 回执。
  - `senderName`（可选）：relay 前缀中的发送方标签。
  - 三层防重：同文本在途返回 `duplicate-pending`；不同文本在途返回 `already-pending`（需 `supersede=true` 或 `cancelRequest`）；目标 `running=true` 时默认拒绝排队返回 `target-busy`（`supersede=true` 或 `deliveryMode='steer'` 可显式覆盖）。
- `probe_session_request(requestId)`：只读查询某个请求的 pending/completed/cancelled/superseded/expired 状态。
- `probe_target_session(sessionId?)`：只读查询目标 running/active/pendingInput/liveAgent/persisted，不发送消息。

委派长任务时请只发一条完整、自足的任务说明，包含范围、约束、交付物与完成标准；目标会话执行期间不要重复发送、轮询或催促，使用 `probe_session_request(requestId)` / `probe_target_session(sessionId)` 做只读状态检查，等待完成回执后再派发后续任务。仅当有改变任务的新信息、取消或用户明确要求时才提前发下一条消息。

`sessionId` 可带或不带 `session-` 前缀，都会解析为同一会话。

## 配置

默认没有目标会话 ID，两种方式提供：

1. 每次工具调用传 `sessionId`；
2. 在 profile 的 `cordis.patch.yml` 中设置该 bundle 行配置：

```yaml
- id: dsh-plugin-session-chat-bridge
  name: '@xie/session-chat-bridge'
  config:
    sessionId: 'session-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
```

两者均未设置时，工具返回说明性错误且不发送消息。

## 局限

- 两个 Session 必须位于**同一 DSH 进程/profile**，不能跨应用实例或机器。
- 目标 session id 与具体安装相关，请自行提供。
- pending 表为进程内存态（TTL 默认 30 分钟），DSH 重启后清空；自动完成回执依赖目标 `session/event` 的 `turn/end`。
- 若目标会话等待用户输入（`input-required`），不会返回回复，状态会写入 `diagnostics`。

## 安装

在 DSH 中打开 **Plugins → Add plugin**，选择本仓库 Release 的 `xie-session-chat-bridge-1.0.0.tgz`，或安装源码目录。

兼容：`engines.dsh: ^0.4.0-rc.1`。依赖 DSH Host 服务：`tools`、`systemPrompt`、`sessionController`、`agents`、`sessionPersistence`、`approval`。通过 `session/event` 监听目标 `turn/end` 自动发送完成回执；pending 表为进程内存态（TTL 默认 30 分钟）；本版本不含更新工具。
