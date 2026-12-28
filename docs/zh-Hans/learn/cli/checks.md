# 项目检查与排错

在项目根目录依次检查环境、路由注册和契约。默认 HTTP 应用包含 `/health`。

```sh
spine doctor
spine inspect
spine explain http GET /health
spine contract check
spine verify
```

`inspect` 查看结构，`explain` 定位处理器及注册位置。`contract check` 进行静态分析，`verify` 还执行 gofmt、go vet 和 Go 测试。请另行验证数据库和消息代理的连接。

CLI v0.4.7 可扫描挂载根目录并识别 net/http 的 `WithMiddleware`。`check` 和 `verify` 的格式检查会跳过隐藏目录、嵌套模块和当前构建排除的文件。`update --dry-run` 临时构建不写入 Git 信息。

如果 `Validate` 或 `Prepare` 报告 `INTERCEPTOR_UNREGISTERED`，请注册缺失的类型。出现 `INTERCEPTOR_DEPENDENCIES_INVALID` 时，检查构造方法的依赖项。

## 诊断与处理

遇到 `HTTP_INPUT_CONTRACT_INVALID` 时检查输入包装类型和 DTO 标签。CLI 解析外部别名、嵌入指针和泛型输入，检查 XML 路径冲突及表单字段。Authorization 和 Cookie 应绑定单值。

出现 `HTTP_RETURN_UNSUPPORTED` 时最多返回一个 HTTP 响应，可附加 error。确认 `httpx.Response[T]` 的正文可序列化。

遇到 `EVENT_PUBLISHER_RESERVED` 或 `WEBSOCKET_SENDER_RESERVED` 时移除自定义提供者，注入应用提供的 `publish.Publisher` 和 `ws.Sender`。静态分析识别 `(T, error)` 和类型别名，检测适配器时不执行 `WithShutdownHook` 回调。

## WebSocket / Event

出现 `CONSUMER_PARAMETER_UNSUPPORTED` 时，消费者应使用 `spine.EventCtx`。HTTP 使用 `spine.Ctx`，WebSocket 使用 `spine.WebSocketCtx` 或 `context.Context`。

```sh
spine contract probe
```

看到 `registration parity complete: false` 和 `unobserved WebSocket callbacks` 时，请实测警告中路径的收发。公开注册 API 无法观察 `r.WS` 回调。

---

[代码生成与路由注册](/zh-Hans/learn/cli/generate) / [导出 API 规范](/zh-Hans/learn/cli/export) / [WebSocket](/zh-Hans/reference/examples/websocket) / [AI 智能体与自动化](/zh-Hans/learn/cli/agents)
