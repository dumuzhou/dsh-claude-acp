# 变更记录

## 0.1.0 — 初始版本

- 参考 `dsh-agy-acp` / `dsh-grok-acp` 新建 `dsh-claude-acp`，通过 `@agentclientprotocol/claude-agent-acp` 适配器接入 Claude Code 子代理。
- 注册 DSH continuable subagent provider `claude`、`claude` 工具与 `/sub_claude` 指令。
- 支持常驻 Broker、事件持久化、模型回退、模型/思考强度设置、权限策略与重启恢复。
- 自动设置 `CLAUDE_CODE_EXECUTABLE` 指向本机 Claude Code；适配器入口支持插件依赖、PATH 与 npx 缓存回退。
- 适配 Claude Agent ACP：`acceptEdits` / `bypassPermissions` 模式映射、`effort` 配置项、顶层 `usage`、`session/load` 与 `session/close`。
- 包含 DSH 0.3 适配（`continuable: true`、`snapshotEvents()`、assistant/message stream 等）。
