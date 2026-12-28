# AI 智能体与自动化

用 JSON 查看已安装 CLI 的功能和项目配置，再审查变更计划。

```sh
spine capabilities --json
spine schema --json
spine context --json
spine inspect --json
```

`capabilities` 提供稳定性和限制，`schema` 描述参数和副作用，`context` 提供智能体上下文，`inspect` 返回项目分析。检查退出码和 `ok` 后读取 `result`。

## 审查变更计划

```sh
spine g domain product --field name:string --dry-run --json
```

检查 `result.changes` 和 `result.diff`。将下方占位符替换为同一计划的 `result.base_hash`。哈希变化时重新审查。

```sh
spine g domain product --field name:string --if-match "<base_hash>" --json
spine contract check --json
spine verify
```

## WebSocket JSON

```sh
spine contract probe --json
```

`WEBSOCKET_RUNTIME_REGISTRATION_UNOBSERVABLE` 表示公开注册 API 无法观察 `r.WS` 回调。即使 `ok=true`，只要 `registration_parity_complete=false`，就要连接 `unobserved_websockets` 中的路径测试收发。

---

[代码生成与路由注册](/zh-Hans/learn/cli/generate) / [项目检查与排错](/zh-Hans/learn/cli/checks)
