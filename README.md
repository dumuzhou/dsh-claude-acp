# dsh-claude-acp

通过 **Claude Agent ACP 适配器（`@agentclientprotocol/claude-agent-acp`）**，将本机 Claude Code 集成为 DeepSeek Harness（DSH）的原生可续话子代理。

本项目参考 [dsh-agy-acp](https://github.com/dumuzhou/dsh-agy-acp) / [dsh-grok-acp](https://github.com/dumuzhou/dsh-grok-acp) 实现，把外部 CLI 的 ACP 接入方式改为 Claude Code 的 Agent ACP 适配器。

## 核心特性

1. **原生子代理体验**：基于 DSH 的 continuable subagent provider，接入顶部子代理栏、思考折叠流、Markdown 正文、JSONL 会话持久化、`list_agents` / `send_message` 多轮协作与停止按钮。
2. **常驻 Broker**：`claude-acp-broker` 以 detached 守护进程托管热态 ACP 连接池，运行事件逐条追加落盘在 `events/<runId>.jsonl`，DSH 重启后可补发结果并补齐子会话历史。
3. **防误用双锁**：
   - `listModels()` 恒返回 `[]`，主会话模型选择器看不到 `claude-acp`；
   - `stream()` 只接受 `claude` 子代理会话，主会话不能直接调用。
4. **权限与进程树清理**：支持 `bypass_permissions` / `accept_edits` / `plan` / `read_only`，父会话处于只读沙箱或 Plan 模式时会自动收紧；子进程按平台整树回收。
5. **委派入口**：注册 `claude` 工具与 `/sub_claude` 指令，不改动原生 `subagent` / `subagent_fork`。
6. **模型与思考强度**：设置页可配置默认模型、回退模型链与 `reasoningEffort`；Claude 的配置项为 `model` 与 `effort`（`low` / `medium` / `high` / `xhigh` / `max`）。

## 前置要求

- DeepSeek Harness `>= 0.2.1-rc.2 < 0.4.0`（已在 0.3.0-rc.3 上适配）
- Node.js `^22.19.0 || >= 24.0.0`
- 已安装并登录 Claude Code CLI（测试版本 `2.1.352`，适配器要求 `>= 2.1.327`）：
  - 用 `claude auth status` 确认 `loggedIn: true`，或先运行 `claude auth login`
- 插件依赖 `@agentclientprotocol/claude-agent-acp`（安装时会装到插件自己的 `node_modules`）

> 旧的 `@zed-industries/claude-code-acp` 包已改名并标记 deprecated，请不要再用；本插件使用新包
> `@agentclientprotocol/claude-agent-acp`。

## 安装

```sh
cd dsh-claude-acp
npm install --legacy-peer-deps
npm run build       # 重建设置页（可选；仓库已带 lib/client.js）

dsh plugin --profile web add /绝对路径/dsh-claude-acp
```

> 卸载：
> ```sh
> dsh plugin --profile web remove dsh-claude-acp
> ```

## 使用

- 直接说「用 claude 帮我做 xxx」，主 Agent 会调用 `claude` 工具。
- 或在输入框输入 `/sub_claude <任务描述>`。
- `claude` 不继承父会话上下文，第一次委派请在 prompt 中写全背景和文件路径。
- 同一个子代理可继续 `send_message` 多轮对话；设置页「Claude 子代理」可调模型、思考强度、权限和超时。

## Claude ACP 对接说明

- 启动的是 `@agentclientprotocol/claude-agent-acp` 的 `dist/index.js`（由当前 Node 执行，显式配置也可覆盖）；插件会自动把 `CLAUDE_CODE_EXECUTABLE` 指向本机 `claude`，否则新版适配器的 initialize 会卡住。
- 模型：Claude ACP 的 `session/new` 返回 `configOptions(id="model")`，用 `session/set_config_option` 切换。
- 思考强度：配置项是 `id="effort"`、`category="thought_level"`（不是 `reasoning_effort` 或 `thought_level`）。插件按 category 匹配，因此 `effort` 会生效。
- 权限模式：Claude modes 为 `default` / `acceptEdits` / `plan` / `auto` / `bypassPermissions`。插件把 `bypass_permissions` 映射为 `bypassPermissions`、`accept_edits` → `acceptEdits`、`plan` / `read_only` → `plan`，并保留对 `session/request_permission` 的兜底回复。
- 流式事件：标准 ACP `session/update` 的 `agent_thought_chunk` / `agent_message_chunk` / `tool_call*`；`usage_update` 忽略。
- 用量：Claude ACP 把 usage 放在 `session/prompt` 结果的顶层 `usage` 中（字段为 inputTokens / outputTokens / cachedReadTokens / cachedWriteTokens / totalTokens）。
- 会话恢复：支持 `session/load`（`loadSession: true`），`session/close` 也受支持；`load` 失败会回退新建。
- ACP `authMethods` 为空：直接使用本机已登录的 Claude Code 登录态。

## DSH 0.3 适配

- `ClaudeContinuableProvider` 声明 `continuable: true`（0.2.x 仍走 `prepareContinuable()`）。
- Session 事件读取使用 `snapshotEvents()`（`Session.events` 在 0.3 已移除）。
- 重启补齐的 `assistant/message` 增加 `stream: []`，`aborted` turn 补 `reason`。
- `aborted` FinishReason 补 `failure`；图片请求使用 `maxImageBytes` / `imageTargetBytes`。
- 首次授权前通过 `subagent/descriptor` 判断 claude 子会话，不把委派策略注入子代理自身。

## 开发与测试

```sh
npm run build       # 构建浏览器端设置页 lib/client.js
npm test            # 离线单元/集成测试（无需真实 Claude 账号）
npm run test:live   # 调用真实 Claude Agent ACP 做冒烟测试（会消耗 Claude 额度）
```

## License

MIT（基于原 dsh-agy-acp 的 MIT 许可）。
