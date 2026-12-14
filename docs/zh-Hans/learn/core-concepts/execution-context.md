# 执行上下文

HTTP 每个请求使用 `spinectx.Ctx`，WebSocket 每帧使用 `spinectx.WebSocketCtx`，消费者每次投递使用 `spinectx.EventCtx`。后两者实现了 `context.Context`，可直接传给服务。

```mermaid
flowchart LR
    HTTP --> C[spinectx.Ctx] --> E["ExecutionContext().Context()"]
    WS[WebSocket] --> W[spinectx.WebSocketCtx]
    Event --> D[spinectx.EventCtx]
    E --> S[context.Context]
    W --> S
    D --> S
```

## HTTP {#public-context}

HTTP 处理器需要请求上下文时，可以在任意位置声明 `spine.Ctx` 参数。 拦截器接收 `github.com/NARUBROWN/spine/pkg/spine.Ctx`。与根应用包一起导入时使用 `spinectx` 别名。向服务和仓储传递 `ctx.ExecutionContext().Context()` 返回的标准 Go context。仍兼容直接注入 context.Context 的旧处理器。

```go
import spinectx "github.com/NARUBROWN/spine/pkg/spine"

func readRequest(ctx spinectx.Ctx) {
	execution := ctx.ExecutionContext()
	execution.Set("userID", "alice")
	value, exists := execution.Get("userID")
	goContext := execution.Context()
	request, supported := ctx.HTTPRequestContext()
	if supported {
		_ = request.Header("Authorization")
	}
	_, _, _ = value, exists, goContext
}
```

## spinectx.Ctx {#contract}

```go
type Ctx interface {
	ExecutionContext() ExecutionContextView
	HTTPRequestContext() (HTTPRequestView, bool)
	HTTPResponseContext() (HTTPResponseView, bool)
	Get(key string) (any, bool) // Deprecated
}
type ExecutionContextView interface {
	Context() context.Context
	Get(key string) (any, bool)
	Set(key string, value any)
}
```

## HTTP API {#views}

| getter | 可用操作 |
| --- | --- |
| `ExecutionContext()` | Go context 和每次执行的 Get/Set |
| `HTTPRequestContext()` | Method, Path, Param, Query, Header, MultipartForm |
| `HTTPResponseContext()` | SetHeader, AddHeader, IsCommitted, WriteStatus/JSON/String/Bytes |

## 执行上下文 {#lifetime}

HTTP 通过 `ExecutionContext()` 调用 `Get` 和 `Set`，消息上下文可直接调用。值只在本次执行中共享。帧结束时取消上下文并保留连接。清理投递上下文后，运行时在成功时发送 ACK，出错或发生 panic 时发送 NACK。后台任务应使用独立上下文。

## WebSocket {#websocket-request-context}

使用 `api.WebSocketUpgradeInterceptors(auth)` 注册连接认证，使用 `api.WebSocketInterceptors(limit)` 逐帧检查。

```go
r.WS("/chat", func(ctx spinectx.WebSocketCtx, msg input.Message[ChatMessage]) error {
	return c.service.Handle(ctx, msg.Value)
}, api.WebSocketUpgradeInterceptors(auth), api.WebSocketInterceptors(limit))
```

## publish.Publisher {#event-publishing}

应用注入的 `publish.Publisher` 的 `Event` 会立即发送并等待所有发布端返回结果。请处理返回的错误。后续响应失败也无法撤销已发送的事件。

[Kafka](/zh-Hans/reference/examples/msa) / [WebSocket](/zh-Hans/reference/examples/websocket) / [BeforeUpgrade](/zh-Hans/reference/security-configuration) / [DI](/zh-Hans/learn/tutorial/5-database) / [迁移到 0.7.6](/zh-Hans/learn/migration/v0.7.6)
